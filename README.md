# AI Steward Home Assistant Add-on 发布仓

- 当前发布版本：`Beta 0.15.3`
- 仓库地址：https://github.com/fgwjs00/ai-steward-addons
- 运行架构：`amd64`（x86_64 主机） / `aarch64`（ARM64 轻主机）
- 分发形态：Rust + Python 混合加密预构建镜像（本仓库仅含 Home Assistant 商店元数据，不含业务源码）

## 安装方式

1. 打开 Home Assistant -> **设置** -> **加载项 (Add-ons)** -> **加载项商店**；
2. 右上角菜单选择 **仓库 (Repositories)**，添加 `https://github.com/fgwjs00/ai-steward-addons`；
3. 在列表中找到 **AI Steward**，点击安装并按需配置配对与语音选项。

## 版本说明

新增中控屏私网只读历史对话与实时轮次审计日志接口（/v1/local/control-screen/conversations 与 /v1/local/control-screen/audit-logs，支持语音/拍照看图/提醒/设备委托回执/TTS播报状态聚合、关键词检索与增量实时游标，严格隔离个人隐私会话），并补齐带 .git 后缀仓库地址的 Supervisor 自动发现主机名兼容。
