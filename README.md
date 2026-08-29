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
- 去掉 `xsec_token`、`xhsshare`、`appuid`、`apptime` 等查询参数
- 复制成功后页面中间短暂提示「已复制标题和干净链接」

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

## 兼容性

- 作用范围：`www.xiaohongshu.com`、`xiaohongshu.com`
- 在笔记详情页、分享弹窗可用
- 需要浏览器允许脚本写入剪贴板

## License

[MIT](LICENSE)
