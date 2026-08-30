# 小红书复制链接净化

点小红书网页的「复制链接」后，剪贴板只保留笔记标题和干净的 explore 链接。

[![GitHub](https://img.shields.io/badge/GitHub-xiaohongshu--clean--share--link-181717?logo=github)](https://github.com/LeonYew-Ley/xiaohongshu-clean-share-link)
[![Greasy Fork](https://img.shields.io/greasyfork/v/593479?label=Greasy%20Fork)](https://greasyfork.org/zh-CN/scripts/593479)
[![ScriptCat](https://img.shields.io/badge/ScriptCat-7726-f4a261)](https://scriptcat.org/zh-CN/script-show-page/7726)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## 效果

官方复制结果通常带推广文案和追踪参数。安装本脚本后会变成一行：

```text
【70 天体态变化也太大了吧】https://www.xiaohongshu.com/explore/64xxxxxxxxxxxxxxxxxxxxxx
```

## 功能

- 拦截网页分享弹窗里的「复制链接」
- 标题写成 `【笔记标题】`
- 链接统一为 `https://www.xiaohongshu.com/explore/{笔记ID}`
- 默认去掉 `xsec_token`、`xhsshare`、`appuid`、`apptime`、`xsec_source` 等查询参数
- 可在油猴/脚本猫菜单打开「保留 xsec_token」：复制结果仍去掉追踪参数，但会带上 `xsec_token`，方便把链接交给 AI 临时打开笔记（否则可能 404）
- 不额外弹气泡，沿用小红书自己的复制提示

## 安装

先安装任一用户脚本管理器：

- [Tampermonkey](https://www.tampermonkey.net/)
- [Violentmonkey](https://violentmonkey.github.io/)
- [脚本猫 ScriptCat](https://docs.scriptcat.org/)

然后任选一个商店页安装：

- [Greasy Fork](https://greasyfork.org/zh-CN/scripts/593479)
- [脚本猫](https://scriptcat.org/zh-CN/script-show-page/7726)

备选：用 GitHub raw 安装——**[xiaohongshu-clean-copy-link.user.js](https://raw.githubusercontent.com/LeonYew-Ley/xiaohongshu-clean-share-link/main/xiaohongshu-clean-copy-link.user.js)**

也可以打开管理器 → 添加新脚本 → 粘贴仓库中的 `xiaohongshu-clean-copy-link.user.js` 后保存。

## 使用

1. 打开 [小红书网页](https://www.xiaohongshu.com/) 中的任意笔记
2. 打开分享菜单，点击「复制链接」
3. 粘贴即可得到 `【标题】干净链接`

默认仍清除 `xsec_token`。若要把链接交给 AI 访问笔记，点浏览器里的油猴 / Violentmonkey / 脚本猫图标，选择本脚本的「保留 xsec_token：关」将其切换为开。开启后复制结果类似：

```text
【70 天体态变化也太大了吧】https://www.xiaohongshu.com/explore/64xxxxxxxxxxxxxxxxxxxxxx?xsec_token=...
```

设置会记住，刷新页面后仍然有效。

## 兼容性

- 作用范围：`www.xiaohongshu.com`、`xiaohongshu.com`
- 在笔记详情页、分享弹窗可用
- 需要浏览器允许脚本写入剪贴板

## License

[MIT](LICENSE)
