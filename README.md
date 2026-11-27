# AI Steward Home Assistant Add-on 发布仓

- 当前发布版本：`Beta 0.15.2`
- 仓库地址：https://github.com/fgwjs00/ai-steward-addons
- 运行架构：`amd64`（x86_64 主机） / `aarch64`（ARM64 轻主机）
- 分发形态：Rust + Python 混合加密预构建镜像（本仓库仅含 Home Assistant 商店元数据，不含业务源码）

## 安装方式

1. 打开 Home Assistant -> **设置** -> **加载项 (Add-ons)** -> **加载项商店**；
2. 右上角菜单选择 **仓库 (Repositories)**，添加 `https://github.com/fgwjs00/ai-steward-addons`；
3. 在列表中找到 **AI Steward**，点击安装并按需配置配对与语音选项。

## 版本说明

新增 Home Assistant Supervisor 多源（Gitee/GitHub/Local）私网自动寻址、首次启动免填初始密码自举以及 SmartAgent 管理界面一键配对握手接口（/v1/local/smartagent-pairing/*），支持热加载持久化与一键解绑。
