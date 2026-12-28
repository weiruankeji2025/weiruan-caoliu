# 草榴自动下载助手

一款用于草榴社区的油猴脚本，支持自动检测BT磁力链接和种子文件，一键添加到qBittorrent进行高速下载。

## 功能特性

- **自动检测BT链接**: 自动识别页面中的磁力链接(magnet)和种子文件(.torrent)
- **一键下载**: 点击按钮即可将种子添加到qBittorrent客户端
- **批量下载**: 支持一键批量下载页面所有种子
- **自定义保存路径**: 可设置默认下载目录
- **高速下载**: 自动启用首尾块优先下载，加速文件预览
- **自动打开客户端**: 添加种子后自动打开qBittorrent Web界面
- **链接高亮**: 醒目标记页面中的下载链接
- **桌面通知**: 下载状态实时通知

## 安装方法

### 1. 安装油猴扩展

首先需要在浏览器中安装油猴(Tampermonkey)扩展:

- [Chrome 浏览器](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo)
- [Firefox 浏览器](https://addons.mozilla.org/firefox/addon/tampermonkey/)
- [Edge 浏览器](https://microsoftedge.microsoft.com/addons/detail/tampermonkey/iikmkjmpaadaobahmlepeloendndfphd)

### 2. 安装脚本

点击油猴扩展图标 → 添加新脚本 → 将 `caoliu-auto-download.user.js` 的内容复制粘贴进去 → 保存

### 3. 配置qBittorrent

确保qBittorrent已开启Web UI功能:

1. 打开qBittorrent → 工具 → 选项 → Web UI
2. 勾选「启用Web用户界面(远程控制)」
3. 设置端口(默认8080)
4. 设置用户名和密码
5. 建议勾选「对本地主机上的客户端跳过身份验证」

## 使用方法

### 基本使用

1. 访问草榴社区的帖子页面
2. 脚本会自动检测页面中的磁力链接和种子文件
3. 点击链接旁边的「📥 下载」按钮即可添加到qBittorrent

### 批量下载

1. 点击页面右下角的下载按钮
2. 在弹出的面板中选择要下载的链接
3. 点击「全部下载」

### 设置

点击右下角的齿轮按钮或使用油猴菜单打开设置面板:

| 设置项 | 说明 |
|--------|------|
| qBittorrent地址 | Web UI的访问地址，默认 http://localhost:8080 |
| 用户名 | qBittorrent的登录用户名 |
| 密码 | qBittorrent的登录密码 |
| 默认保存路径 | 种子下载保存目录，留空使用qBittorrent默认设置 |
| 自动下载 | 开启后自动下载检测到的链接 |
| 显示通知 | 下载状态桌面通知 |
| 高亮链接 | 高亮显示页面中的下载链接 |

## 常见问题

### Q: 点击下载提示「无法连接到qBittorrent」?

A: 请检查:
1. qBittorrent是否正在运行
2. Web UI是否已启用
3. 端口和地址是否正确
4. 防火墙是否放行了对应端口

### Q: 提示「登录失败」?

A: 请检查用户名和密码是否正确，可以使用设置面板中的「测试连接」按钮验证。

### Q: 如何在远程服务器上使用?

A: 将qBittorrent地址改为服务器IP，例如 `http://192.168.1.100:8080`

## 技术说明

- 使用qBittorrent Web API v2进行通信
- 支持GM_xmlhttpRequest跨域请求
- 使用MutationObserver监听动态加载内容

## 更新日志

### v1.0.1 (2026-01-25)
- 初始版本发布
- 支持磁力链接和种子文件检测
- 支持批量下载
- 集成qBittorrent Web API
- 美观的用户界面

## 许可证

MIT License

## 署名

**草榴自动下载助手** - 让下载更简单
