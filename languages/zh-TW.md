# Telegram 群管機器人 · 操作指南

[简体中文](../README.md) · [English](en.md) · [العربية](ar.md) · [Español](es.md) · [Français](fr.md) · [हिन्दी](hi.md) · [Bahasa Indonesia](id.md) · [日本語](ja.md) · [한국어](ko.md) · [Português](pt.md) · [Русский](ru.md) · [ไทย](th.md) · [Türkçe](tr.md) · [Tiếng Việt](vi.md) · [繁體中文（香港）](zh-HK.md) · **繁體中文（台灣）**

為 Telegram 群組設定入群驗證、歡迎語、關鍵詞過濾和禁言。將機器人新增為群管理員後，可以在 Telegram 私聊或網頁後台設定各群規則，並檢視群公告投遞結果。

[產品網頁](https://krgbot.com/intl/zh-TW/bots/community?utm_source=github&utm_medium=referral&utm_campaign=krg_handbooks&utm_content=community_zh-TW) · [@KRGBOT](https://t.me/KRGBOT?start=ref_github) · [機器人總覽](https://github.com/mbotj/krgbot-telegram-bot-guides/blob/main/languages/zh-TW.md)

## 功能介紹

- 群組接入與權限檢查。
- 進群驗證、歡迎和退群訊息。
- 關鍵詞過濾、警告、刪除、禁言和封禁。
- 群公告預覽、定時釋出與投遞記錄。

## 操作指南

### 1. 怎樣接入群組？

將機器人加入目標群，授予操作所需的管理員權限，再到機器人私聊傳送 /admin 或登入網頁後台。

### 2. 入群驗證和禁言需要什麼權限？

在 Telegram 群設定的管理員列表中選擇該機器人，開啟「限制成員」。然後在機器人管理選單選擇目標群，開啟驗證或執行禁言。

## 常見問題

### 可用其他機器人的金鑰登入嗎？

請使用本實例金鑰。每台機器人的資料與權限獨立，擁有者按團隊分工授權。

### 儲存設定會立即傳送訊息嗎？

儲存會更新設定；核對啟用狀態、目標、預覽及所需的傳送確認後，再查看實際投遞紀錄。
