# 文档总索引

本仓库记录 AG 的私人 AI 与本地文件管理方案。仓库只放文档、配置模板和分类规范，不放程序二进制文件，不放私人文件，不放密码和 API Key。

## 目录结构

```text
docs/
  README.md                         ← 本索引
  filebrowser-quantum/
    README.md                       ← FileBrowser Quantum 介绍、安装、安全配置
    config.example.yaml             ← Windows 配置模板（无密码）
    文件分类管理规范.md              ← 本地文件目录、命名、生命周期规范
  plans/
    2026-12-30-免费私人文件与AI知识库方案.md
```

## 当前方案（2026-12-30）

- 文件管理：FileBrowser Quantum（Windows 原生运行）
- 远程访问：Tailscale 私人网络，不做路由器端口转发
- 私人知识库：RAGFlow（Docker Desktop + WSL2）
- 对话模型：DeepSeek（云端 API 或本机 Ollama 二选一）
- Embedding：单独配置，DeepSeek 本身不提供

## 安全规则

- 不把 `filebrowser.exe` 等二进制程序提交进仓库；从上游 Releases 下载最新 stable 版。
- 不把密码、API Key、Tailscale 密钥、RAGFlow 数据卷提交进仓库。
- 原版 `filebrowser/filebrowser` 已归档停更，不再使用；使用持续维护的 `gtsteffaniak/filebrowser`（FileBrowser Quantum）。
