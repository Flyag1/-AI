# DeepSeek + RAGFlow 本地部署记录

## 目标

在自己的 Windows 电脑上本地部署 DeepSeek + RAGFlow，构建个人知识库。

参考教程：[【喂饭教程】30分钟教会你用DeepSeek+RAGFlow构建个人知识库](https://b23.tv/CNEuzTS)

官方文档：[RAGFlow Docs](https://ragflow.io/docs)

## 当前状态（2026-12-29）

- 状态：暂停，后续再安装
- 安装位置：自己的 Windows 电脑
- 部署路线：Docker Desktop + WSL2
- 当前进度：第 1 步，电脑环境检查尚未完成
- 尚未确认：内存、C 盘剩余空间、虚拟化状态、WSL/Docker 安装状态

## 架构说明

- RAGFlow：负责文档解析、切块、向量索引、检索和引用溯源
- DeepSeek：负责理解问题并生成回答
- Embedding 模型：必须单独配置，DeepSeek 本身不提供 Embedding 模型
  - 云端可选：硅基流动 `bge-m3`
  - 本地可选：Ollama `qwen3-embedding`

## 官方推荐配置

- CPU：4 核或以上
- 内存：16 GB 或以上
- 磁盘：50 GB 或以上可用空间
- Docker：24.0.0 或以上
- Docker Compose：v2.26.1 或以上

内存为 8–15.9 GB 时走轻量路线：DeepSeek 和 Embedding 都使用云端 API，减轻本地负担。

## 第 1 步：电脑环境检查

在 Windows 上按 `Win + R`，输入 `powershell` 并回车，然后复制下面整行命令，粘贴后回车：

```powershell
$ram=[math]::Round((Get-CimInstance Win32_ComputerSystem).TotalPhysicalMemory/1GB,1); $disk=[math]::Round((Get-CimInstance Win32_LogicalDisk -Filter "DeviceID='C:'").FreeSpace/1GB,1); $virt=(Get-CimInstance Win32_Processor).VirtualizationFirmwareEnabled; "RAM_GB=$ram"; "C_FREE_GB=$disk"; "VIRTUALIZATION=$virt"; wsl --status; docker --version
```

判断标准：

- `RAM_GB` ≥ 16：标准路线
- `RAM_GB` 为 8–15.9：轻量路线
- `C_FREE_GB` ≥ 50：磁盘够用；低于 30 先清理或换盘
- `VIRTUALIZATION=True`：可以安装 WSL2 和 Docker Desktop
- `VIRTUALIZATION=False`：先在 BIOS 中开启虚拟化
- `wsl --status` 或 `docker --version` 报错：通常表示对应软件尚未安装

这条命令只读取系统信息，不安装或修改任何东西。

## 后续步骤

1. 完成电脑环境检查，确认标准路线或轻量路线
2. 启用 WSL2，安装 Docker Desktop
3. 下载 RAGFlow，使用 Docker Compose 启动
4. 注册并登录本地 RAGFlow
5. 配置 DeepSeek 对话模型
6. 配置 Embedding 模型，并设为默认模型
7. 创建知识库，上传测试文档并等待解析完成
8. 创建聊天助手，绑定知识库，验证回答和引用是否准确
9. 记录日常维护方法：启动、停止、备份、升级

## 安全注意事项

- 不要把 DeepSeek、硅基流动或其他服务的 API Key 写进本仓库
- 不要把账号密码写进本仓库
- 不要把 RAGFlow 后台直接暴露到公网
- 执行 `docker compose down` 时不要随意加 `-v`，该参数会删除数据卷

## 仓库目录索引

- [文档总索引](docs/README.md)
- [FileBrowser Quantum 说明与配置](docs/filebrowser-quantum/README.md)
- [文件分类管理规范](docs/filebrowser-quantum/文件分类管理规范.md)
- [2026-12-30 免费私人文件与 AI 知识库方案](docs/plans/2026-12-30-免费私人文件与AI知识库方案.md)
