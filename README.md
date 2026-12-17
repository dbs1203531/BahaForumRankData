# 巴哈姆特論壇排行榜自動更新

每日自動爬取巴哈姆特論壇三大分類的專版排行，前20名顯示於此，完整120名存入 `data/` 資料夾。

> 資料來源：[巴哈姆特電玩資訊站](https://forum.gamer.com.tw/)
> 更新時間：每日台灣時間 09:00（UTC 01:00）

---

## 手機遊戲哈啦區 Top 20

<!-- MOBILE_TABLE_START -->
_更新時間: 2026-12-17_

| 排名 | 專版名稱 | 人氣 | 昨日文章 |
|------|----------|------|----------|
| 1 | 白銀之城 | 424368 | 401 |
| 2 | 藍色星原：旅謠 | 195552 | 160 |
| 3 | 瑪奇 Mobile | 162405 | 108 |
| 4 | 原神 | 127361 | 364 |
| 5 | 神魔之塔 | 115689 | 48 |
| 6 | 棕色塵埃 2 | 98619 | 13 |
| 7 | 鳴潮 | 79244 | 160 |
| 8 | SD 鋼彈 G 世代 永恆 | 58773 | 24 |
| 9 | 天堂 Mobile | 55576 | 19 |
| 10 | 貓咪大戰爭（にゃんこ大戦争） | 50326 | 18 |
| 11 | 勝利女神：妮姬 | 46443 | 32 |
| 12 | 星布谷地 | 40702 | 46 |
| 13 | 明日方舟：終末地 | 39906 | 40 |
| 14 | 崩壞：星穹鐵道 | 34336 | 18 |
| 15 | 魔物獵人：旅人 | 26915 | 14 |
| 16 | 絕區零 | 26682 | 15 |
| 17 | Fate/Grand Order | 26666 | 9 |
| 18 | 異環 | 25836 | 55 |
| 19 | 塔塔冒險隊 | 25126 | 21 |
| 20 | 怪物彈珠 | 22226 | 6 |
<!-- MOBILE_TABLE_END -->

---

## PC遊戲哈啦區 Top 20

<!-- PC_TABLE_START -->
_更新時間: 2026-12-17_

| 排名 | 專版名稱 | 人氣 | 昨日文章 |
|------|----------|------|----------|
| 1 | 流亡黯道 PoE 2 | 324338 | 337 |
| 2 | 新楓之谷 | 243299 | 70 |
| 3 | MapleStory Worlds | 137249 | 37 |
| 4 | WOW 魔獸世界 | 94961 | 91 |
| 5 | RO 仙境傳說 Online | 41604 | 9 |
| 6 | 新楓之谷：經典版 | 37955 | 6 |
| 7 | 燕雲十六聲 | 35387 | 36 |
| 8 | 流亡黯道 Path of Exile | 33585 | 5 |
| 9 | 黑色沙漠 BLACK DESERT | 30765 | 13 |
| 10 | Final Fantasy XIV | 28959 | 17 |
| 11 | 暗黑破壞神 4 | 26040 | 7 |
| 12 | 暗黑破壞神 | 22589 | 54 |
| 13 | 天堂：經典版 | 20626 | 22 |
| 14 | 英雄聯盟 League of Legends | 19552 | 19 |
| 15 | 希望戀曲 Online | 17297 | 3 |
| 16 | AION2 | 11604 | 7 |
| 17 | 活俠傳 | 10834 | 3 |
| 18 | 空洞騎士  系列 | 10324 | 5 |
| 19 | Warframe | 8976 | 12 |
| 20 | 魔力寶貝 | 8564 | 7 |
<!-- PC_TABLE_END -->

---

## 宅生活哈拉區 Top 20

<!-- LIFESTYLE_TABLE_START -->
_更新時間: 2026-12-17_

| 排名 | 專版名稱 | 人氣 | 昨日文章 |
|------|----------|------|----------|
| 1 | 電腦應用綜合討論 | 90408 | 27 |
| 2 | Steam 綜合討論板 | 40455 | 38 |
| 3 | 電影娛樂新視界 | 29036 | 82 |
| 4 | 綜合公仔玩具討論區 | 25052 | 9 |
| 5 | ACG二手交易板 | 11682 | 77 |
| 6 | 影音視聽討論區 | 11499 | 4 |
| 7 | 職場甘苦談 | 9202 | 1 |
| 8 | 動漫相關綜合 | 8640 | 63 |
| 9 | 智慧型手機 | 7949 | 8 |
| 10 | 布袋戲文化綜合討論區 | 4913 | 6 |
| 11 | 歡樂惡搞 KUSO | 4534 | 10 |
| 12 | 汽機車討論 | 3692 | 3 |
| 13 | 野戰 (生存) 遊戲 | 3534 | 3 |
| 14 | 模型技術與資訊 | 2909 | 0 |
| 15 | AI 應用討論 | 2759 | 9 |
| 16 | 虛擬 Youtuber（Vtuber） | 2147 | 16 |
| 17 | 電視遊樂器綜合討論區 | 1900 | 0 |
| 18 | 軍事策略 | 1613 | 4 |
| 19 | 獨立遊戲 Indie Game | 1457 | 17 |
| 20 | 酸甜苦辣留言板 | 1264 | 2 |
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
