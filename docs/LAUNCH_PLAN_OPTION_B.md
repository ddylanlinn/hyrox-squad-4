# Option B 執行規劃書：一次性曝光，然後放著

> 策略定義：**花 2 個週末做好，發出去，不主動追蹤。有反應再繼續，沒反應就等。**
> 總時間投入：2 個週末（約 12-16 小時）
> 後續維護：每月 < 1 小時

---

## 目標

| 指標 | 目標值 | 說明 |
|------|--------|------|
| 外部試用隊伍 | 5-10 組 | 不認識你的人 |
| 主動詢問的人 | 3+ 人 | 留言、私訊、問更多 |
| 願意付費的隊伍 | 1-2 組 | 哪怕 $0，只要「我願意付」就算 |
| 你的時間投入上限 | 2 個週末 | 超過這個就放棄商業化 |

---

## 整體時間線

```
週末 1（技術準備）
  └── 最小改動，讓陌生人能用

週末 2（內容準備 + 發文）
  └── 截圖、文案、一次性發文

發文後 4 週
  └── 不主動做任何事，讓它自己跑

第 4 週週末（30 分鐘評估）
  └── 看數據，決定要不要繼續
```

---

## 週末 1：技術準備（約 6-8 小時）

> **原則**：不重構架構，只做「讓陌生人能進來」的最小改動。

### 方案：Google Form 申請 + 手動開隊

**不動一行核心 code，改用流程代替自動化。**

```
陌生用戶的流程：
1. 看到你的 IG/PTT 文 → 連結到申請表單（Google Form）
2. 填寫：隊伍名稱、4 個成員姓名、Email
3. 你收到通知 → 花 20 分鐘在 Firebase Console 手動建資料
4. 寄給他們一個專屬 URL（含 squadId）
5. 他們 Google 登入 → 選擇自己是誰 → 開始用

每組設定時間：20-30 分鐘
可服務上限：10-15 組（你的時間邊界）
```

### 技術改動清單（只做這 3 件事）

**改動 1：squadId 改為 URL 參數讀取（約 2-3 小時）**

讓不同隊伍用不同 URL，彼此資料隔離。

```typescript
// src/constants/index.ts
// 原本：
export const CURRENT_SQUAD_ID = "squad-001";

// 改成：從 URL query param 讀取，fallback 到預設值
export const getSquadId = (): string => {
  const params = new URLSearchParams(window.location.search);
  return params.get("squad") ?? "squad-001";
};
```

對應修改所有引用 `CURRENT_SQUAD_ID` 的地方，改成 `getSquadId()`。

各隊伍的 URL 範例：
```
你們自己：  https://yourapp.web.app/?squad=squad-001
外部隊伍A： https://yourapp.web.app/?squad=squad-abc123
外部隊伍B： https://yourapp.web.app/?squad=squad-xyz456
```

---

**改動 2：UserSelection 顯示從 Firestore 動態讀取（約 2-3 小時）**

讓每個 squad 的成員名字從 Firestore 讀出來，而不是硬編碼 Dylan/Crystal/Sylvi/Andrew。

Firestore 資料結構不需要改，名字本來就存在 `users/{userId}.name`。
只需要確認 UserSelection.vue 是讀 Firestore，不是讀 hardcoded 陣列。

---

**改動 3：建立一個 Firebase 手動建隊的腳本（約 1-2 小時）**

不用手動在 Firebase Console 點選，寫一個 CLI 腳本，輸入隊伍資訊就自動建資料。

```bash
# 使用方式
yarn create-squad --name "Alpha Squad" --members "Jason,Amy,Kevin,Lisa" --id "squad-abc123"
```

這個腳本幫你在 Firestore 建立：
- `squads/squad-abc123`
- `squads/squad-abc123/members/u1~u4`
- `users/u1~u4`（以該 squadId 為前綴隔離）

> ⚠️ 注意：u1-u4 的命名在多隊情境下會衝突，建議改成 `{squadId}-u1` 這種格式。

---

**不做的事（重要）**

```
❌ 不做自動建隊 UI（太花時間）
❌ 不做付費串接
❌ 不做推播通知
❌ 不做完整的多租戶架構
❌ 不做 Landing Page（用 Notion 代替）
```

---

### Firestore 安全規則檢查（1 小時）

開放給陌生人前，確認這幾條規則是否正確：

```
✅ 用戶只能讀寫自己所屬的 squad 資料
✅ 用戶只能上傳照片到自己的目錄
✅ Storage 有檔案大小限制（10MB）
✅ 無法讀取其他 squad 的資料
```

---

### 建立 Google Form（30 分鐘）

欄位設計：
```
1. 你們的隊伍名稱是？（短文字）
2. 4 位成員的名字（短文字，逗號分隔）
3. 聯絡 Email（Email）
4. 你們的比賽日期？（日期）
5. 你從哪裡看到這個工具的？（下拉：Instagram / PTT / 朋友介紹 / 其他）
```

Form 送出後：自動寄一封「我們會在 48 小時內寄給你專屬連結」的確認信。

---

### 建立 Notion 簡單說明頁（30 分鐘）

不需要做完整 Landing Page，一個 Notion 頁面就夠，包含：

```
標題：Hyrox Squad Tracker — 給備賽小隊的訓練問責工具

截圖 x 3（Heatmap、打卡畫面、進度圓環）

核心功能（3 條就夠）：
• 每日照片打卡，讓隊友看見你有練
• Squad Streak：小隊連續打卡天數，斷了大家都知道
• 賽事倒數計時，讓備賽壓力時刻存在

[申請試用] → Google Form 連結

目前狀態：Beta 測試中，免費
```

---

## 週末 2：內容準備 + 發文（約 4-6 小時）

### 截圖準備（1 小時）

需要的素材：
```
截圖 1：Heatmap（展示訓練歷史可視化）
截圖 2：打卡完成畫面（展示隊友都完成後的進度圓環）
截圖 3：Timeline（展示雙欄訓練時間軸）
截圖 4：Race Guide（展示 Hyrox 項目規格）

建議：用真實的你們 4 個人的數據截圖，真實感最重要
用手機截，不要用模擬器，畫面更真實
```

---

### Instagram 發文文案（2 個版本）

**版本 A：說故事型（建議用這個）**

```
為了備戰 HYROX 2026，我自己做了一個小隊訓練工具。

我們 4 個人每天要打卡，上傳訓練照片，
誰沒練誰頭像就是灰色的——
這個羞恥感比任何動力都有效。

80 天的訓練熱力圖、Squad Streak、賽事倒數，
讓備賽的緊迫感時刻都在。

如果你也有 Hyrox 備賽小隊，我有開放少量 Beta 試用。
免費，填表申請 👇

Bio 連結 → Notion 說明頁

#hyrox #hyroxtraining #備賽 #hyrox2026
#fitness #crossfit #functionalfitness
```

**版本 B：直接型**

```
自己做了一個 Hyrox 備賽 App。

核心功能只有一個：讓你的隊友看見你今天有沒有練。

開放 Beta，免費試用，連結在 Bio。

#hyrox #hyroxtraining #hyrox2026
```

> **建議**：發版本 A，附 3 張截圖輪播。真實故事比產品介紹更容易傳播。

---

### PTT 健身板發文

**標題**：`[心得] 備戰 Hyrox 自己寫了個小隊打卡 App`

```
大家好，

我今年報名 Hyrox 2026，跟朋友組了 4 人 Relay 隊，
一開始用 Line 群組互相回報今天有練，
但後來發現沒有人理了，很容易懈怠。

所以我自己用 Firebase + Vue 寫了一個小工具：

功能很簡單：
- 每天打卡上傳訓練照，隊友可以看到你有沒有完成
- Squad Streak：整隊連續打卡天數，有人沒練就斷掉
- 80 天訓練 Heatmap 可視化
- 賽事倒數計時
- Hyrox 各組別項目規格查詢

目前我們 4 個人用了兩個月，效果比 Line 群組好很多，
主要是「看到隊友照片是綠色的，自己還沒練」那個羞恥感很有效 lol

如果有人也在備戰 Hyrox，我有開放少量 Beta 試用，
目前免費，填個表單我幫你們開一組。

表單連結：[Google Form 連結]
說明頁：[Notion 連結]

有任何問題歡迎推文或私訊。

--
目前測試中的功能，沒有推播通知，之後可能會加
有技術問題或建議也歡迎
```

---

### Facebook 社團發文（一鍵複製上述 PTT 版）

目標社團：
- 「台灣 Hyrox 同好會」
- 「Hyrox Taiwan」
- 「台灣健身」

---

### 發文策略（重要）

```
時間點：
• IG：週日上午 9-11 點（健身社群最活躍）
• PTT：週日晚上 8-10 點

發文順序：
1. 先發 PTT（測試文案反應）
2. 同一天發 IG
3. 隔天發 Facebook 社團

頻率：
• 以上每個管道只發一次
• 不重複發、不催讚、不刷存在感
• 如果有人留言，正常回答就好
```

---

## 發文後的作業（每週 < 15 分鐘）

### 你只需要做這些

```
有人填表單 → 花 20-30 分鐘手動建隊 → 寄 URL 給他們
有人留言/私訊 → 正常回覆
有人回報 Bug → 記錄下來，累積到夠多再一次修

不要做的事：
❌ 不要主動去追問「你覺得好不好用？」
❌ 不要主動催人填表
❌ 不要因為沒有反應就焦慮
```

---

## 第 4 週：30 分鐘評估

### 看這 3 個數字

| 數字 | 冷（繼續放著）| 熱（值得繼續投入）|
|------|-------------|----------------|
| 申請試用隊伍數 | 0-2 組 | 5+ 組 |
| 主動詢問人數 | 0-1 人 | 3+ 人 |
| 有人說「願意付費」 | 無 | 至少 1 人 |

### 決策樹

```
全部冷 → 停在這裡，App 繼續當私人工具，等下一個機會點

部分熱（有申請但沒付費意願）→
  繼續提供免費試用，3 個月後問他們「如果收費你願意付嗎？」

全部熱（有申請 + 有人說願意付）→
  進入 Phase 2：
  - 加推播通知（1 週工程）
  - 設定 $200 台幣/月付費方案（Line Pay / 轉帳先收）
  - 目標：3 個月內 10 組付費隊伍
```

---

## 成本總結

| 項目 | 成本 |
|------|------|
| 工程時間 | 2 個週末 |
| Google Form | $0 |
| Notion 說明頁 | $0 |
| Firebase 費用（10組以內）| $0（Spark 免費額度）|
| Apple / Google 上架費 | $0（這個階段不上架）|
| 行銷費用 | $0 |
| **總計** | **$0 + 2 個週末** |

---

## 附錄：手動建隊的 Firebase 操作步驟

每收到一組申請，執行以下步驟（約 20-30 分鐘）：

### Step 1：生成 squadId
```
格式：squad-{6位隨機英數字}
範例：squad-a3f9k2
工具：https://www.random.org/strings/
```

### Step 2：Firebase Console → Firestore → 建立資料

```
建立文件：squads/squad-a3f9k2
{
  id: "squad-a3f9k2",
  name: "Alpha Hyrox Squad",          // 申請者填的隊名
  competitionDate: "2026-06-01",       // 申請者填的比賽日期
  memberIds: ["squad-a3f9k2-u1", "squad-a3f9k2-u2", "squad-a3f9k2-u3", "squad-a3f9k2-u4"],
  memberCount: 4,
  averageStreak: 0,
  totalWorkouts: 0,
  createdAt: [current timestamp]
}
```

```
建立文件：users/squad-a3f9k2-u1（u2, u3, u4 同理）
{
  id: "squad-a3f9k2-u1",
  name: "Jason",                       // 申請者填的成員名字
  initials: "JA",
  currentSquadId: "squad-a3f9k2",
  totalWorkouts: 0,
  createdAt: [current timestamp]
}
```

### Step 3：寄 Email 給申請者

```
主旨：你的 Hyrox Squad Tracker 已開通！

Hi [隊長姓名]，

你們的隊伍已經建好了，以下是登入資訊：

隊伍連結：https://[你的網址]/?squad=squad-a3f9k2

登入步驟：
1. 點開連結，用 Google 帳號登入
2. 第一次登入會問你是哪一位成員，依序選擇：
   - 第 1 位：Jason
   - 第 2 位：Amy
   - 第 3 位：Kevin
   - 第 4 位：Lisa
3. 每人用自己的 Google 帳號登入後，選擇對應的名字

注意事項：
• 目前是 Beta 版，如果遇到問題請直接回覆這封信
• 推播通知功能還在開發中，目前需要主動打開 App 查看

加油備賽！
```

---

*規劃書版本：1.0*
*建立日期：2026-03-08*
*預計執行：最近兩個可用的週末*
