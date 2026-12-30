# FileBrowser Quantum 说明与配置

记录日期：2026-12-30

## 定位

FileBrowser Quantum 是自托管的网页文件管理器：把 Windows 电脑上的指定文件夹变成带登录的网页窗口，手机或另一台电脑登录后可浏览、上传、下载、重命名、移动、删除、预览和编辑文件。文件始终留在自己的电脑硬盘里，不上传到第三方服务器。

在本方案中的角色：**私人文件的入口**。手机把文件上传到知识库文件夹，同步脚本再把新文件送进 RAGFlow 解析入库，DeepSeek 基于文件回答并给出引用。

## 为什么用 Quantum，不用原版

- 原版 `filebrowser/filebrowser` 约 35,789 Stars，但已于 2026 年 9 月归档，不再提供功能和安全更新。
- FileBrowser Quantum（`gtsteffaniak/filebrowser`）是原版的大幅重构分支，持续维护，免费开源，Apache-2.0 许可证。
- Quantum 彻底移除了原版的 Shell 命令执行功能，远程使用风险更低。
- Quantum 增加：多目录源、索引实时搜索、Office/视频预览、用户组与目录级权限、密码加两步验证、OIDC/LDAP、WebDAV、API Token、分享链接过期与密码。
- 代价：最低内存需求约 512MB（原版约 128MB），仍远轻于完整 Nextcloud。
- 缺点：没有自动同步客户端，没有完整办公协作套件；电脑关机或休眠后远程不可用。

## Windows 安装（Win10 22H2 / Win11）

1. 打开 `gtsteffaniak/filebrowser` 的 Releases 页面，下载最新 **stable** 版 Windows 资产 `filebrowser.exe`。不要下载 beta/test 版，不要下载已归档的原版。
2. 建目录 `D:\PrivateAI\FileBrowser\`，把 `filebrowser.exe` 放进去。程序二进制不提交进本仓库。
3. 复制本目录的 `config.example.yaml` 为 `D:\PrivateAI\FileBrowser\config.yaml`，按实际盘符修改文件源路径。
4. PowerShell 启动：

```powershell
cd D:\PrivateAI\FileBrowser
.\filebrowser.exe -c config.yaml
```

5. 第一次启动时控制台会打印一次性管理员密码。浏览器打开 `http://localhost:8088` 登录，立刻改强密码并开启两步验证。
6. Windows 防火墙弹窗时只允许专用网络。不要在路由器转发 8088 端口；远程只走 Tailscale，用电脑的 `100.x.x.x` 地址访问。

开机自启：用 Windows 任务计划程序建登录时启动任务，程序填 `D:\PrivateAI\FileBrowser\filebrowser.exe`，参数填 `-c D:\PrivateAI\FileBrowser\config.yaml`，起始位置填 `D:\PrivateAI\FileBrowser`。

## 安全配置清单

- 只开放 `D:\PrivateAI\Files`，不要开放整个 C 盘或用户主目录。
- 强密码 + 两步验证，关闭公开注册。
- 分享链接默认关闭；必须分享时设密码和过期时间。
- 只通过 Tailscale 远程访问，不裸奔公网，不做端口转发。
- 只用最新 stable 版；出现安全公告先升级再远程使用。
- 升级前备份整个 `D:\PrivateAI\FileBrowser\` 文件夹（含 config.yaml 和数据库）。
- 密码、API Key 不进本仓库、不进聊天、不进截图。

## 与 RAGFlow 的衔接

- 知识库文件统一放 `D:\PrivateAI\Files\KnowledgeBase\`，分类见《文件分类管理规范》。
- 第一阶段手动上传到 RAGFlow 验证解析和引用。
- 第二阶段加同步脚本：监听 KnowledgeBase，按文件哈希去重，通过 RAGFlow API 上传新文件或改过的文件，记录文档 ID；删除先标记待确认，不自动删知识库。
