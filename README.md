# TMDB 助手（续更维护版）

基于原作者 **weige146** 在 [123Cloud](https://github.com/weige146/123Cloud) / [GreasyFork #594907](https://greasyfork.org/zh-CN/scripts/594907-tmdb-%E5%8A%A9%E6%89%8B) 发布的 **「TMDB 助手 v1.0.2」**（MIT 协议）分叉并继续维护。

> 由于原仓库已移除油猴脚本并转向 AI skill，本分支保留并继续修复、维护浏览器油猴版本，适合直接在 `themoviedb.org` 网页端使用。

## 核心功能

- **多数据源搜索浮层**：支持豆瓣、百度百科、IMDb、粘贴文本，一键复制片名 / 原名 / 简介 / 全套信息，并支持一键按 TMDB 规范上传海报。
- **季编辑器「批量单集」**：
  - 灵活排期生成器（每周固定更新日 / 固定间隔天数 / 单日多集）；
  - 过滤词剔除与自动重编号（跳过预告、花絮、PV 等）；
  - 国内平台链接抓分集（B站、爱奇艺、腾讯视频、芒果TV、优酷、红果短剧）；
  - 从 TMDB 拉取官方分集回填；
  - 分集缩略图批量抓取、自动去黑边、按 16:9 规范裁切转码为 JPG 并直传。
- **图片上传页直传**：电影/剧集/季海报、背景图、标志、单集剧照自动规范化直传。
- **剧集组管理**：在剧集组页通过官方内部接口批量管理剧集组与子组。

## 更新日志

### v1.0.3（续更首版）
- **修复 `image/avif` 报错**：下载封面/缩略图请求头不再主动声明 `Accept: image/avif`（避免腾讯 `puui.qpic.cn` 等图床优先返回 AVIF），同时在本地预处理白名单中补充支持 `image/avif` 兜底解码，自动经 Canvas 转为符合 TMDB 规范的 JPG / PNG 后上传。
- **修复排期模式切换无响应**：在「每周固定更新日」与「固定间隔天数」之间切换时，自动同步状态并刷新界面，立即切换「更新日（每周）」与「间隔(天)」输入框。

### v1.0.0 ～ v1.0.2
- 原作者 `weige146` 历史版本功能。

## 安装说明

1. 安装浏览器扩展 [Tampermonkey（篡改猴）](https://www.tampermonkey.net/) 或 [ScriptCat（脚本猫）](https://scriptcat.org/)。
2. 从 GreasyFork 发布页或直接打开 [tmdb-helper.user.js（Raw 直链）](https://raw.githubusercontent.com/gi29734401/tmdb-helper/main/tmdb-helper.user.js) 安装。
3. 如曾安装过原版「TMDB 助手」，请先停用或卸载原版，避免页面出现两个悬浮球。

## 开源协议与致谢

本项目沿用原脚本的 [MIT License](LICENSE)。感谢原作者 `weige146` 的开源贡献。
