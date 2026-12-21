<div align="center">

# Bot Comment Assist

**文章發布時，由標明身分的站內 bot 留下一則留言**

One labeled, rule-based bot comment when a post is published.

<p>
  <img src="https://img.shields.io/badge/version-1.0.0-21759B" alt="版本 1.0.0">
  <img src="https://img.shields.io/badge/WordPress-6.8%2B-21759B" alt="WordPress 6.8 以上">
  <img src="https://img.shields.io/badge/PHP-8.0%2B-21759B" alt="PHP 8.0 以上">
  <img src="https://img.shields.io/badge/license-GPL--2.0--or--later-21759B" alt="授權 GPL-2.0-or-later">
</p>

</div>

## 特色

| | |
| --- | --- |
| **規則比對** | 依分類、標籤或標題正則由上而下比對，採用第一條符合的規則。 |
| **一篇一則** | 預設每篇文章只留言一次，爬蟲造訪不會觸發。 |
| **模板或 AI** | 每條規則可用固定模板，或交給 OpenAI 相容 API 產生。 |
| **AI 工具** | 透過 WordPress Abilities 提供列出文章、預覽與留言。 |

## 安裝

1. 從本頁 **Code → Download ZIP** 下載，解壓縮後將資料夾改名為 `bot-comment-assist`。
2. 上傳到 `wp-content/plugins/`。
3. 在 WordPress 後台啟用 **Bot Comment Assist**。

## 開始使用

1. 啟用後到「設定 → Bot Comments」。
2. 設定 bot 名稱，讓讀者看得出是自動留言。
3. 把預設規則改成自己網站的分類與文案。

> [!NOTE]
> 啟用後預設會在發布時自動留言，且預設規則以作者網站的分類撰寫，請先調整再發布文章。使用 AI 時，文章內容會送到你設定的 API。API 金鑰存在 WordPress 資料庫，請限制後台管理員帳號。

## 授權

[GPL-2.0-or-later](LICENSE)。作者 Roy，原為 [wordpress.yuchenglung.com](https://wordpress.yuchenglung.com) 開發。
