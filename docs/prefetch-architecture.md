# 排程預抓時刻表進 KV — 架構設計

> 狀態：**已完整上線並驗證（2026-10-01）**
> 撰寫日期：2026-09-30

現行架構每次查詢都即時代打 TDX API，會撞上 TDX 的限流（429）。這份文件說明改成「排程預抓進 KV」的做法、實測資料量、以及會卡住的地方。

---

## 1. 為什麼要改

TDX 的限制是**每來源 IP 每秒 50 次**，但 Cloudflare Worker 走的是共用 egress IP，配額跟其他人一起算。實測（2026-09-30，全新車次、必定 cache miss）：

| 測試 | 結果 |
|------|------|
| 15 次請求，間隔 2 秒 | 成功 10 / 失敗 5 |
| 失敗分布 | `·····AAAAA·····` — **整波連續出現**，不是隨機散落 |

失敗是一波一波來的，那波大約持續 10 秒。現行的退避重試總共只等 3.1 秒（300 / 800 / 2000 ms），撐不過去；要撐過得等 10 秒，但點一下轉十秒圈圈更難用。

**這不是重試能解決的問題**，根因是共用 IP。唯一的解法是不要在使用者查詢的當下打 TDX。

> 註：OAuth token 端點的 429 已經解決了 —— access token 存進 KV 跨 isolate 共用後，失敗率從 2/10 降到 0/15。詳見 `cloudflare-worker/worker.js` 的 `getToken()`。

---

## 2. 核心想法

現在是「客人點餐才去市場買菜」，改成「每天凌晨進貨」：

```
現行：使用者查詢 ──► Worker ──► TDX API        ← 每次都打，會被限流
改後：排程       ──► TDX API ──► KV
      使用者查詢 ──► Worker  ──► KV            ← 完全不碰 TDX
```

---

## 3. 資料量（實測值）

全部為實測值（2026-10-01 的時刻表，量測日 2026-09-30）：

| 項目 | 台鐵 | 高鐵 |
|------|------|------|
| 全日原始 JSON | **3,722,911 bytes（3.72 MB）** | **267,942 bytes（268 KB）** |
| 全日班次數 | 906–909 | 151–169 |
| 平均每班次 | 約 4.1 KB | 約 1.7 KB |
| 推估總停靠站數 | 約 21,900（平均 24 站/班次）| 約 1,580 |

（台鐵站牌總數 245，來自 `/stations/tra`。）

3.72 MB 遠在 KV 單值上限（25 MiB）之內，而**重新編碼還能再砍掉九成**，這是整個設計可行的關鍵。

TDX 原始 JSON 每個停靠站都塞了四種語言的站名，而 Worker 已經有站牌 ID → 站名對照表（`/stations/tra`），完全不需要重複存：

```jsonc
// 原始（約 170 bytes/停靠站）
{"StopSequence":2,"StationID":"1000",
 "StationName":{"Zh_tw":"台北","En":"Taipei","Ja":"台北","Ko":"타이페이"},
 "ArrivalTime":"07:28","DepartureTime":"07:31"}

// 精簡（14 bytes/停靠站）
"1000,0728,0731"
```

編碼器已實作並驗證 → [`cloudflare-worker/timetable-codec.js`](../cloudflare-worker/timetable-codec.js)

實測壓縮比（27 個真實班次，697 個停靠站；`timetable-codec.test.mjs`）：

| | 台鐵 | 高鐵 |
|---|---|---|
| 原始 | 170 bytes/停靠站 | 203 bytes/停靠站 |
| 精簡 | **12 bytes/停靠站** | **13 bytes/停靠站** |
| 壓縮比 | **13.8x** | **15.5x** |
| 精簡 + gzip | 33.5x | 36.3x |

換算到整日：

| | 原始 | 精簡後 | 精簡 + gzip |
|---|---|---|---|
| 台鐵全日 | 3.72 MB | **約 263 KB** | 約 109 KB |
| 高鐵全日 | 268 KB | **約 17 KB** | 約 7 KB |

> 交叉驗算：用「壓縮比」與「停靠站數 × 12 bytes」兩種算法分別得到 263 KB 與 257 KB，相差 2%，互相吻合。

**gzip 可以不用。** 分桶後單桶只有十幾 KB，再壓縮省下的量不值得多一層 `DecompressionStream` 的複雜度與 CPU。

---

## 4. KV key 設計：分桶

直覺會想「一個班次一筆 key」，但那是約 1,100 writes/day，**超過免費方案的 1,000 writes/day**。

改成用車次號分桶：

```
tn:tra:2026-10-01:0     ← 車次號 % 16 == 0 的所有班次
tn:tra:2026-10-01:1
  ⋮
tn:tra:2026-10-01:15
tn:thsr:2026-10-01:0
  ⋮
```

| 指標 | 值 |
|------|-----|
| 寫入量 | 16 桶 × 2 鐵路 = **32 writes/day** |
| 單桶大小 | 台鐵約 **16.5 KB**、高鐵約 **1.1 KB**（實測換算）|
| 查詢成本 | 讀 1 桶 + 掃描約 16.5 KB 純文字 — CPU 壓得住 |
| 儲存量 | 預抓 8 天 × 2 鐵路 ≈ 2.2 MB，相對 KV 免費額度 1 GB 微不足道 |

### 預抓幾天

TDX 大約提供未來 60 天。全抓會變成 1,920 writes/day，太多。

建議抓 **今天 + 未來 7 天 = 256 writes/day**，其餘日期走即時查詢。

---

## 5. 排程實作

### 方案 A：Cloudflare Cron Trigger

`wrangler.toml`：

```toml
[triggers]
crons = ["30 18 * * *"]   # UTC 18:30 = 台北 02:30
```

`worker.js` 增加 `scheduled` handler：

```js
export default {
  async scheduled(event, env, ctx) {
    for (const rail of ['tra', 'thsr']) {
      for (const date of nextDays(8)) {
        const raw     = await fetchWholeDay(rail, date, env);  // 1 次 TDX 呼叫
        const buckets = compact(raw);                          // 重新編碼 + 分桶
        for (const [i, data] of buckets.entries()) {
          await env.TOKEN_KV.put(`tn:${rail}:${date}:${i}`, data,
            { expirationTtl: 10 * 86400 });
        }
      }
    }
  },
  async fetch(request, env, ctx) { /* 現有的 */ },
};
```

**⚠️ 這個方案需要 Workers 付費方案（$5/月）。** 免費方案的 Cron Trigger 只有 **10 ms CPU**，抓 6 MB JSON、parse、重新編碼一定遠遠超過。付費方案的 cron 有 30 秒，綽綽有餘。

### 方案 B：GitHub Actions 當排程器 — ✅ 已採用並實作

本 repo 是公開的，GitHub Actions 對公開 repo 免費無上限。讓 Action 去抓 TDX、做完編碼，再用 Cloudflare REST API 寫進 KV，Worker 只負責讀。

| | 方案 A（CF Cron） | 方案 B（GitHub Actions） |
|---|---|---|
| 費用 | $5/月 | 免費 |
| 重活在哪 | Worker | GitHub Runner |
| Worker 每次請求 | 讀 1 個約 16.5 KB 的桶 | 同左 |
| 排程邏輯維護 | 混在 Worker 裡 | 獨立在 repo 裡 |

方案 B 把重活移出 Cloudflare，Worker 的請求路徑只剩「讀一個約 16.5 KB 的桶」，穩穩在免費方案的 10 ms CPU 內。

#### 實作

| 檔案 | 作用 |
|------|------|
| [`scripts/prefetch-timetable.mjs`](../scripts/prefetch-timetable.mjs) | 抓 TDX 整日時刻表 → 精簡編碼 → 產出 bulk JSON |
| [`.github/workflows/prefetch-timetable.yml`](../.github/workflows/prefetch-timetable.yml) | 台北週一／週五 00:00 排程，`workflow_dispatch` 可手動觸發 |

寫入用 `wrangler kv bulk put` 而不是直接打 REST API —— CLI 的行為可以在本機
當場驗證，不必賭 API 的欄位格式。

#### 需要的 GitHub Secrets

在 repo 的 **Settings → Secrets and variables → Actions** 加這四個：

| Secret | 說明 |
|--------|------|
| `TDX_CLIENT_ID` | TDX 會員憑證，與 `wrangler secret` 裡那組相同 |
| `TDX_CLIENT_SECRET` | 同上 |
| `CLOUDFLARE_API_TOKEN` | 需要 **Workers KV Storage: Edit** 權限（Account 層級）|
| `CLOUDFLARE_ACCOUNT_ID` | Cloudflare 儀表板右側可找到 |

設定完後到 Actions 頁手動跑一次 **預抓時刻表進 KV** 驗證。

#### 排程端的退避比 Worker 更有耐心

Worker 那邊是使用者在等，退避總共 3.1 秒。排程沒人等，所以拉長成
1 / 3 / 8 / 20 秒 —— GitHub runner 的對外 IP 一樣是共用的，照樣會中 429。

部分日期失敗不會讓整個 job 失敗（既有 KV 資料與即時查詢頂著），
只有**全部**失敗才回非零離開碼。

#### Key 的過期

每個 key 設 `expiration_ttl`，在服務日期過完的兩天後自然過期，
不需要另外寫清理邏輯。

#### 保活：避免排程被 GitHub 自動停用

GitHub 會把「60 天沒有 repo 活動」的排程工作流程自動停用。這個 repo 平常只有
排程在跑、不會有人 commit，放著就會自己死掉 —— 2026-12-11 檢查時距離上次推送
（10-16）已經 56 天，再 4 天就會被停。

作法與 `morning-digest` 一致，workflow 裡加兩段，都帶 `if: always()`，
抓取失敗時保活仍要執行：

```yaml
permissions:
  contents: write   # 推空 commit
  actions:  write   # 重新啟用排程

- name: 保活：重新啟用排程
  if: always()
  env:
    GH_TOKEN: ${{ github.token }}
  run: gh workflow enable prefetch-timetable.yml -R "$GITHUB_REPOSITORY" || true

- name: 保活：超過 50 天沒 commit 就推空 commit
  if: always()
  run: |
    last=$(git log -1 --format=%ct)
    if [ $(( $(date +%s) - last )) -gt $(( 50 * 86400 )) ]; then
      git config user.name  "github-actions[bot]"
      git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
      git commit --allow-empty -m "keepalive"
      git push
    fi
```

兩段互補：`workflow enable` 處理「已經被停用」的情況（重新打開），空 commit
處理「快要被停用」的情況（製造 repo 活動把 60 天計時歸零）。50 天的門檻留了
10 天緩衝，而排程一週跑兩次，一定會在期限內觸發到。

#### 執行頻率：為什麼是週一／週五，抓 7 天

原本每天 02:30 跑一次，一天寫 242 筆 KV —— 佔免費額度（1,000 writes/day）的
24%，而且其中 7 天的資料跟前一晚**完全相同**（實測連 byte 數都一樣），
等於每天白寫約 210 筆。

改成一週兩次後：

| | 每天 | 週一＋週五 | 每週一次 |
|---|---:|---:|---:|
| KV 寫入／天（平均）| 242 | **~65** | ~32 |
| TDX 請求／天（平均）| ~30 | **~7** | ~3.6 |
| 資料新鮮度 | ≤1 天 | ≤4 天 | ≤7 天 |
| 單次執行失敗 | 隔天補上 | **有重疊，不留洞** | 整週缺 |

**抓 7 天但最長只隔 4 天是刻意的**：兩次執行的涵蓋範圍重疊，就算其中一次
整個失敗，到下一次執行前都還有資料。每週一次的方案沒有這層保護 —— 每次
執行本來就會有 1~2 個「日期×鐵路」組合因 429 失敗。

重疊也吸收掉 GitHub 排程的誤點（實測遲到 4 小時 17 分）。

cron 用星期而非 `*/4`：`*/4` 是「每月第 1,5,9… 日」，跨月時間隔會縮成 1~3 天。

即使全日只有 3.72 MB，`JSON.parse()` 一份 3.72 MB 的 JSON 仍遠超過 10 ms，所以**排程端無論如何都不能跑在免費方案的 Cron Trigger 上**。

---

## 6. 讀取路徑改動 — ✅ 已實作上線

`/tra-stops` 與 `/thsr-stops` 的讀取順序現在是：

```
Cloudflare Cache  →  KV 預抓資料  →  即時 TDX 查詢
```

KV 沒有資料就往下走即時查詢，所以排程漏跑、尚未寫入、臨時加開的班次都不會壞掉。
這個 fallback **不是防呆，是必要的**（原因見下一節的負向快取）。

實作在 `worker.js` 的 `stopsFromKv()`，解碼後組回與 TDX 相同的回應形狀，
**前端完全不用改**。

### 連帶改動：站牌表也進 KV

解碼時要把 StationID 還原成站名。站牌表原本只存在 module 變數裡，冷啟動就得
再打一次 TDX（Station API 一樣會被限流），那等於白做預抓。所以台鐵站牌表也
放進 KV，變成三層：

```
module 變數（6h） → KV（7 天） → TDX
```

高鐵站牌固定 12 站，抽成模組常數 `THSR_STATIONS`。

### 實測驗證（2026-10-01）

把 27 個真實班次編碼後寫進 KV 測試，三條路徑都驗過：

| 情境 | 結果 | 耗時 |
|------|------|------|
| KV 命中 | 32 站，與原始 TDX 資料**完全一致（含站名還原）** | 0.45s |
| 桶存在但班次不在裡面 | 正確退回即時查詢 | 1.22s |
| 整個桶不存在 | 正確退回即時查詢 | 0.71s |

0.45s 與 Worker 的基準延遲相同（不碰 TDX），fallback 多出來的就是 TDX 往返。

前端也端到端驗過：KV 來源的 1242 新竹→湖口 正確切出 `新竹·北新竹·竹北·新豐·湖口`。

---

## 7. KV 運作方式與注意事項

KV 是「中央儲存 + 全球邊緣快取」的架構：寫入只寫進少數幾個中央機房，讀取則就近從邊緣快取拿。為「寫很少、讀很多」最佳化 —— 正好符合這個用途（一天寫 32 筆，讀無數次）。

```
put()  ──► 中央儲存                    ← 寫入「不會」自動推到各節點

get()  ──► 邊緣節點 [ miss ] ──► 區域層 ──► 中央儲存    ← 冷讀，慢
       ──► 邊緣節點 [ hit ]                             ← 熱讀，個位數 ms
```

### 三個會咬人的點

1. **寫入後最多 60 秒才在其他節點看得到。** 寫入的那個節點通常立刻可見，但官方明說不保證，不要依賴。

2. **「查不到」也會被快取。** 如果某節點在寫入之前查過該 key，它會把「不存在」這個結論也快取 60 秒。

   > 套到這個設計：cron 在 02:30 寫入 `tn:tra:2026-10-01:5`，若有人 02:29 剛好查過，那個節點會有一分鐘繼續回「沒有」。**這就是為什麼第 6 節的即時查詢 fallback 是必要的。**

3. **同一個 key 每秒只能寫 1 次。** 所以要把寫入打散到多個 key —— 這也是分桶設計的另一個理由。

預設 `cacheTtl` 是 60 秒，可調高。時刻表一天才更新一次，可以設得很長。

### 開發時的坑

`wrangler kv key list --binding TOKEN_KV` 預設查的是**本地模擬狀態**（給 `wrangler dev` 用），會回 `[]`。要看線上 namespace 必須加 `--remote`。這跟最終一致性無關。

---

## 8. 驗證結果

### ✅ 分頁上限：沒有，一次抓得完（2026-09-30 實測）

用臨時探測路由量不同 `$top` / `$skip` 組合的回應大小：

| 查詢 | 台鐵回應 | 判讀 |
|------|---------|------|
| `$top=100` | 490,833 bytes | — |
| `$top=1000` | 3,722,911 bytes | — |
| `$top=10000` | 3,722,911 bytes | 與 `$top=1000` 相同 |
| **不帶 `$top`** | **3,722,911 bytes** | **預設就回全部，無預設上限** |
| `$skip=905` | 9,057 bytes | 還有資料 |
| `$skip=910` | 178 bytes（空外層）| 已無資料 |

關鍵在 `$skip` 那兩筆：如果 1000 是上限，`$skip=1000` 應該還能撈到東西，但實測回空。**所以 3.72 MB 就是完整的一日資料，不需要分頁。**

高鐵同樣：不帶 `$top` 回 267,942 bytes，與 `$top=10000` 一致，`$skip=170` 回空。

> 回應空值的形狀兩邊不同：台鐵是包在物件裡（空 = 178 bytes），高鐵直接回陣列（空 = `[]` = 2 bytes）。

### ✅ 精簡編碼：實作並驗證（2026-09-30）

編碼器與測試已進 repo：

- [`cloudflare-worker/timetable-codec.js`](../cloudflare-worker/timetable-codec.js) — `encodeDay()` / `encodeDayBuckets()` / `decodeTrain()` / `bucketOf()`
- [`cloudflare-worker/timetable-codec.test.mjs`](../cloudflare-worker/timetable-codec.test.mjs) — 往返驗證 + 壓縮比量測

```bash
node timetable-codec.test.mjs <樣本目錄>
```

樣本目錄放 `/tra-stops/:no/:date`、`/thsr-stops/:no/:date` 的原始回應。

**往返驗證：27 個真實班次、697 個停靠站，還原後的 StationID 與到發時刻與原始資料全數一致。** 壓縮比 13.8x（台鐵）／15.5x（高鐵），優於原本 12x 的估算。

### ✅ KV bulk put 的格式（2026-10-01 實測）

`wrangler kv bulk put` 吃的是 `[{key, value, expiration_ttl}, …]`。用合成資料
實際寫入驗證過：TTL 300 秒 → key 的過期時間正好是五分鐘後，格式無誤（測完已清除）。

日期與 TTL 運算也驗過：台北時區換算正確，跨月（10-31 → 11-01）與跨年
（12-31 → 2027-01-01）都對。

### ✅ 排程實跑（2026-10-01）

```
預抓 8 天：2026-10-01 ~ 2026-10-08（台北時間）
  ✓ 2026-10-01 tra：909 班次，16 桶，3509.7 KB → 253.8 KB（13.8x）
  ✓ 2026-10-01 thsr：158 班次，16 桶，242.9 KB → 16.9 KB（14.4x）
  ...
  站名表 tra：240 站 / thsr：12 站
寫出 kv-bulk.json：242 筆 key，共 1935.7 KB
```

KV 最終狀態 260 筆：時刻表 256（8 天 × 2 鐵路 × 16 桶）+ `names:tra`、
`names:thsr`、`tdx_access_token`、`tra_station_map`。

正式資料的壓縮比是 **13.8x（台鐵）／14.4x（高鐵）**。高鐵比先前用 7 筆樣本
估的 15.5x 略低 —— 樣本偏小的擔憂是對的。

查詢耗時：KV 命中約 **0.45s**，退回即時查詢約 **1.2s**。

單次執行有一兩天的高鐵會因持續 429 失敗（退避 1/3/8/20 秒仍不夠），
那幾天退回即時查詢，下次排程會補上。

### ⚠️ 踩到的坑：有車站連 TDX 都沒給站名

編碼時丟掉站名、解碼再還原的設計，在 2026-10-03 起的時刻表上炸了：
站牌 `1105`（埔心與中壢之間的新站）在時刻表裡有停靠時刻，但

- `TRA/Station` API 查不到（只列現役車站）
- **時刻表回應裡該站連 `StationName` 欄位都沒有**，旁邊的埔心、中壢都有

所以這不是 KV 解碼的問題 —— 即時查詢路徑同樣會顯示空白站名，只是這站
先前不在時刻表裡，沒踩到。

掃過 KV 裡八天的全部資料，`1105` 的出現次數：

| 日期 | 次數 | | 日期 | 次數 |
|------|-----:|---|------|-----:|
| 2026-10-01 | 0 | | 2026-10-05 | 126 |
| 2026-10-02 | 0 | | 2026-10-06 | 126 |
| 2026-10-03 | 123 | | 2026-10-07 | 126 |
| 2026-10-04 | 123 | | 2026-10-08 | 126 |

分界點是 **10-03**。查 10-02 以前的日期不會看到 `#1105`，那是正確的 —— 該站當時還沒營運。

處置：

1. `collectStationNames()` 從時刻表抽站名寫成 `names:{rail}`，解碼時優先使用。
   這解決「Station API 落後時刻表」這類狀況（雖然不是 1105 這一種）。
2. 前端對無站名的車站顯示 `#站號`，兩條路徑行為一致，不留白。
3. 站名查證後確認是 **平鎮臨時站**，2026-10-03 啟用，位於埔心與中壢之間
   （[聯合報](https://udn.com/news/story/7324/9784491)）。新聞內容與實測資料
   吻合：報導寫「每日停靠區間車上下行共一百廿六列次」，KV 資料是平日 126 次、
   週末（10-03、10-04）123 次。

**後續（2026-10-14）**：TDX 已自行補上站名，時刻表的 `StationName`、
`TRA/Station` API、KV 的 `names:tra`（241 站）三處都有「平鎮」。當時前端加的
`STATION_NAME_PATCH` 硬編碼補值因此失效並已移除 —— 通用的 `#站號` fallback
才是真正的保護網，下次有新站照樣能優雅處理，不需人工維護。

**時間軸**：10-03 車站啟用、時刻表有停靠時刻但無站名 → 約 10-14 TDX 補上站名。
新站啟用後 TDX 的站名大約落後十天，這是設計時要預留的。

教訓：把資料正規化（丟掉可還原的欄位）時，要確認「還原來源」真的涵蓋
所有情況。這裡還原來源是另一支 API，而它的更新步調跟時刻表不同步。

### ⬜ 仍未驗證

- [ ] 各鐵路每日班次數是否隨日期大幅變動（只量了 2026-10-01 單日）。
- [ ] 高鐵的壓縮比只取樣 7 個班次（台鐵 20 個），樣本偏小。
- [ ] 編碼器目前只保留 `StopTimes` 所需的欄位（站牌 ID、到站、發車）加上車種碼與方向。若日後要讓 OD 搜尋也改讀 KV，需要再確認還缺哪些欄位。

---

## 已知取捨：沒有處理 SuspendedFlag（停駛標記）

**狀態：刻意不修，2026-10-16 評估。**

TDX 的台鐵回應裡，`TrainInfo` 與每一個 `StopTimes` 項目都帶 `SuspendedFlag`。
目前 `index.html`、`worker.js`、`timetable-codec.js` 三個檔案都沒有處理它 ——
編碼時丟掉，前端也不看。

意思是：**如果台鐵停駛某班車或某一站，app 會照常把它顯示成正常班次。**

### 為什麼先不修

1. 抽查 54 個班次、108 個停靠站（2026-10-16 湖口→臺北），`SuspendedFlag`
   **全部是 0**，目前沒有任何可見影響。
2. `DailyTrainTimetable` 是*計畫*時刻表。颱風停駛那類臨時異動，TDX 通常放在
   另一支即時動態 API，這個旗標可能只用於事先公告的停駛，實際很少觸發
   —— 但這點**未經證實**，沒有找到官方說明。
3. 只有台鐵適用。高鐵的 `DailyTrainInfo` 只有 8 個欄位，根本沒有這個旗標。

### 真要修的話

分兩段，難度差很多：

| 層級 | 來源 | 改動 | 風險 |
|------|------|------|------|
| 班次 | `TrainInfo.SuspendedFlag` | 只改前端 `fetchTra()`，過濾或標記 | 零 —— OD 搜尋一律走即時查詢，兩條路徑都涵蓋 |
| 停靠站 | `StopTimes[].SuspendedFlag` | 要動 KV 的編碼格式 | 需要處理既有資料 |

停靠站那段若要做，**不要改定寬 12 字元**（舊資料會整個錯位）。改成在行尾新增
一個欄位：

```
<車次>|<車種碼>|<方向>|<停靠站>|<停駛站索引,逗號分隔>
```

舊資料只有 4 欄，`split('|')` 取第 5 欄得到 `undefined`，自動視為「無停駛」，
不需要清空 KV 或等排程覆蓋。絕大多數班次這欄是空的，成本接近零。

---

## 9. 現況建議

**如果只是自己用，目前這樣就夠了。** 快取有效（實測重複請求 0.43s ≈ 硬編碼基準 0.41s，全新請求 0.56–0.97s，差的就是 TDX 往返），429 只在查全新班次時偶爾出現，而且會誠實顯示「TDX 流量限制，請稍後再試」，不會拿估算值魚目混珠。

真要做的話建議走**方案 B（GitHub Actions 排程 + Worker 只讀 KV）**：不用付 Cloudflare 的錢，排程邏輯放在 repo 裡也比塞在 Worker 裡好維護。

---

## 相關檔案

- [`cloudflare-worker/worker.js`](../cloudflare-worker/worker.js) — 現行 Worker，含 `retry429()` 與 KV token 快取
- [`cloudflare-worker/wrangler.toml`](../cloudflare-worker/wrangler.toml) — KV binding 設定
- [`README.md`](../README.md) — 專案總覽與現行架構
