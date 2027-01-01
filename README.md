# Telegram 群管机器人 · 入群验证、关键词过滤与防广告

**简体中文** · [English](languages/en.md) · [العربية](languages/ar.md) · [Español](languages/es.md) · [Français](languages/fr.md) · [हिन्दी](languages/hi.md) · [Bahasa Indonesia](languages/id.md) · [日本語](languages/ja.md) · [한국어](languages/ko.md) · [Português](languages/pt.md) · [Русский](languages/ru.md) · [ไทย](languages/th.md) · [Türkçe](languages/tr.md) · [Tiếng Việt](languages/vi.md) · [繁體中文（香港）](languages/zh-HK.md) · [繁體中文（台灣）](languages/zh-TW.md)

为 Telegram 群组设置入群验证、欢迎语、关键词过滤和禁言。将机器人添加为群管理员后，可以在 Telegram 私聊或网页后台配置各群规则，并查看群公告投递结果。

[产品官网](https://krgbot.com/bots/community?utm_source=github&utm_medium=referral&utm_campaign=krg_handbooks&utm_content=community_zh-CN) · [@KRGBOT](https://t.me/KRGBOT?start=ref_github) · [机器人总目录](https://github.com/mbotj/krgbot-telegram-bot-guides/blob/main/README.md)

**如何防广告又不误删？** [在线查看关键词规则检查](https://krgbot.com/bots/community/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_field_guide&utm_content=group-moderation#group-rule-check) · [下载速查手册，见第 3 页](https://github.com/mbotj/krgbot-telegram-bot-guides/releases/download/quickstart-zh-v1.0/KRG-BOT-Telegram-Quickstart-ZH.pdf)

[复制新人验证提示、防广告群规和误删反馈模板](https://github.com/mbotj/krgbot-telegram-group-templates/blob/main/moderation.md)

## 新成员能入群，验证却没有生效

1. 打开 Telegram 群的管理员列表，确认机器人能限制成员。若还要移除广告，另外检查删除消息权限。
2. 私聊机器人发送 `/admin`，在「群组管理」里按群 ID 选择测试群，打开「检查 → 检查群与权限」。确认群管理和验证都已启用。
3. 让一个普通测试账号入群，记录验证前后能否发言。先查权限，再查规则，避免直接在正式群放宽限制。

## 如何验证防广告规则不会误伤正常发言？

1. 在测试群配置一个只用于测试的关键词，例如 KRG\_TEST\_01。先核对删除消息和限制成员权限。
2. 用普通成员账号完成入群验证，先发「明天下午开会」，再单独发送测试词。
3. 检查普通消息仍在，测试词触发了选定的处置。移除测试词后再按真实群规配置。

[查看首次配置和排查步骤](https://github.com/mbotj/krgbot-telegram-bot-guides/blob/main/guides/telegram-group-moderation-bot.md)

## 群管机器人误删还是没拦住广告，怎样区分？

用两条只差一个测试词的消息做对照。两条都被删时，先查是否同时命中了链接或媒体规则。两条都留下时，核对测试账号是否为管理员、规则作用的群以及机器人删帖权限。

[按群检查规则](https://krgbot.com/bots/community/guide#group-rule-check) · [检查反刷屏与媒体限制](https://krgbot.com/bots/community/guide#moderation) · [下载群管规则测试集](https://github.com/mbotj/krg-bot-moderation-test-cases)

## 功能介绍

- 群组接入与权限检查。
- 进群验证、欢迎和退群消息。
- 关键词过滤、警告、删除、禁言和封禁。
- 群公告预览、定时发布与投递记录。

## 操作指南

### 1. 怎样接入群组？

将机器人加入目标群，授予操作所需的管理员权限，再到机器人私聊发送 /admin 或登录网页后台。

### 2. 入群验证和禁言需要什么权限？

在 Telegram 群设置的管理员列表中选择该机器人，开启「限制成员」。然后在机器人管理菜单选择目标群，开启验证或执行禁言。

## 常见问题

### 可以用其他机器人的密钥登录吗？

请使用本实例密钥。每台机器人的数据和权限独立，所有者按团队分工授权。

### 保存设置会立即发送消息吗？

保存更新配置；核对启用状态、目标、预览和所需的发送确认后，再检查实际投递记录。
