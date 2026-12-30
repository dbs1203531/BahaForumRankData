# 巴哈姆特論壇排行榜自動更新

每日自動爬取巴哈姆特論壇三大分類的專版排行，前20名顯示於此，完整120名存入 `data/` 資料夾。

> 資料來源：[巴哈姆特電玩資訊站](https://forum.gamer.com.tw/)
> 更新時間：每日台灣時間 09:00（UTC 01:00）

---

## 手機遊戲哈啦區 Top 20

<!-- MOBILE_TABLE_START -->
_更新時間: 2026-12-30_

| 排名 | 專版名稱 | 人氣 | 昨日文章 |
|------|----------|------|----------|
| 1 | 白銀之城 | 126834 | 80 |
| 2 | 鳴潮 | 126182 | 148 |
| 3 | 明日方舟：終末地 | 126030 | 93 |
| 4 | SD 鋼彈 G 世代 永恆 | 123468 | 46 |
| 5 | 藍色星原：旅謠 | 110198 | 96 |
| 6 | 神魔之塔 | 96845 | 186 |
| 7 | 棕色塵埃 2 | 92726 | 29 |
| 8 | 瑪奇 Mobile | 82192 | 28 |
| 9 | 勝利女神：妮姬 | 64344 | 42 |
| 10 | 天堂 Mobile | 58451 | 50 |
| 11 | 怪物彈珠 | 52958 | 29 |
| 12 | 原神 | 45616 | 58 |
| 13 | 崩壞：星穹鐵道 | 38918 | 32 |
| 14 | 貓咪大戰爭（にゃんこ大戦争） | 37376 | 8 |
| 15 | 魔物獵人：旅人 | 32278 | 18 |
| 16 | 絕區零 | 31850 | 21 |
| 17 | Fate/Grand Order | 29324 | 16 |
| 18 | 異環 | 22396 | 40 |
| 19 | 天堂 W | 20381 | 8 |
| 20 | 塔塔冒險隊 | 20364 | 7 |
<!-- MOBILE_TABLE_END -->

---

## PC遊戲哈啦區 Top 20

<!-- PC_TABLE_START -->
_更新時間: 2026-12-30_

| 排名 | 專版名稱 | 人氣 | 昨日文章 |
|------|----------|------|----------|
| 1 | 流亡黯道 PoE 2 | 218018 | 144 |
| 2 | 新楓之谷 | 159533 | 41 |
| 3 | MapleStory Worlds | 132698 | 46 |
| 4 | WOW 魔獸世界 | 63634 | 41 |
| 5 | RO 仙境傳說 Online | 37127 | 3 |
| 6 | 燕雲十六聲 | 35658 | 44 |
| 7 | Final Fantasy XIV | 29867 | 17 |
| 8 | 黑色沙漠 BLACK DESERT | 25264 | 14 |
| 9 | 新楓之谷：經典版 | 25211 | 4 |
| 10 | 暗黑破壞神 | 22217 | 66 |
| 11 | 流亡黯道 Path of Exile | 21021 | 0 |
| 12 | 英雄聯盟 League of Legends | 17759 | 10 |
| 13 | 天堂：經典版 | 17697 | 1 |
| 14 | 活俠傳 | 12455 | 4 |
| 15 | 希望戀曲 Online | 11249 | 3 |
| 16 | 暗黑破壞神 4 | 9976 | 6 |
| 17 | AION2 | 9690 | 6 |
| 18 | Minecraft 我的世界（當個創世神） | 9276 | 54 |
| 19 | 魔力寶貝 | 8499 | 5 |
| 20 | 童話 Online | 6034 | 3 |
<!-- PC_TABLE_END -->

---

## 宅生活哈拉區 Top 20

<!-- LIFESTYLE_TABLE_START -->
_更新時間: 2026-12-30_

| 排名 | 專版名稱 | 人氣 | 昨日文章 |
|------|----------|------|----------|
| 1 | 電腦應用綜合討論 | 93317 | 43 |
| 2 | Steam 綜合討論板 | 43086 | 26 |
| 3 | 綜合公仔玩具討論區 | 27040 | 12 |
| 4 | 影音視聽討論區 | 12095 | 5 |
| 5 | 職場甘苦談 | 11400 | 14 |
| 6 | ACG二手交易板 | 9987 | 74 |
| 7 | 智慧型手機 | 8741 | 10 |
| 8 | 布袋戲文化綜合討論區 | 8392 | 8 |
| 9 | 動漫相關綜合 | 7096 | 23 |
| 10 | 電影娛樂新視界 | 5475 | 11 |
| 11 | AI 應用討論 | 4710 | 23 |
| 12 | 野戰 (生存) 遊戲 | 3575 | 2 |
| 13 | 歡樂惡搞 KUSO | 3435 | 9 |
| 14 | 模型技術與資訊 | 3042 | 0 |
| 15 | 講談說論 | 2651 | 11 |
| 16 | 獨立遊戲 Indie Game | 2601 | 38 |
| 17 | 恐怖驚悚 | 2549 | 0 |
| 18 | 汽機車討論 | 2543 | 1 |
| 19 | 電視遊樂器綜合討論區 | 2369 | 3 |
| 20 | 軍事策略 | 2136 | 5 |
<!-- LIFESTYLE_TABLE_END -->

---

## 完整排行 CSV

每日完整 120 名排行存放於 [`data/`](./data/) 資料夾，檔名格式：`YYYY-MM-DD_{slug}.csv`

| slug | 分類 |
|------|------|
| `mobile` | 手機遊戲哈啦區 |
| `pc` | PC遊戲哈啦區 |
| `lifestyle` | 宅生活哈拉區 |

欄位：`rank`、`title`（專版名稱）、`popularity`（人氣）、`article`（昨日文章數）、`bsn`（板號）

---

## GitHub Pages 展示站

專案另外提供 GitHub Pages 展示站，包含：

- 三種嵌入版型的即時預覽
- 可直接複製的 `iframe` 嵌入語法
- 實際可嵌入網站的榜單頁面

啟用後可從這裡查看：

- 展示首頁：<https://dbs1203531.github.io/BahaForumRankData/>
- 嵌入頁範例：<https://dbs1203531.github.io/BahaForumRankData/embed/ranking.html?layout=sidebar&category=mobile&limit=8>

---

## JSON 資料輸出

除了每日 CSV，專案也會輸出給嵌入頁使用的 JSON：

- [`data/latest.json`](./data/latest.json)：三個分類的合併資料
- [`data/latest/`](./data/latest/)：各分類獨立資料

每筆榜單資料包含：

- `rank`
- `title`
- `popularity`
- `article`
- `bsn`
- `board_url`
- `category_slug`
- `category_label`

---

## 嵌入語法

官方建議使用 `iframe`，因為最通用，也最不容易和使用者網站樣式衝突。

```html
<iframe
  src="https://dbs1203531.github.io/BahaForumRankData/embed/ranking.html?layout=sidebar&category=mobile&limit=8"
  width="340"
  height="560"
  style="border:0;"
  loading="lazy">
</iframe>
```

可用參數：

- `layout=sidebar|banner|inline`
- `category=mobile|pc|lifestyle`
- `limit=數量`
- `theme=light`

如果你是 fork 這個專案，請把網址改成你自己的 GitHub Pages 網址。

---

## 本地執行

```bash
pip install -r requirements.txt
python main.py
```

## GitHub Actions

專案透過 GitHub Actions 排程自動執行，會：

- 抓取最新排行
- 更新 `README.md`
- 產生 `CSV` 與 `JSON`
- 部署 `docs/` 到 GitHub Pages

詳見 [`.github/workflows/update_rankings.yml`](.github/workflows/update_rankings.yml)。
