# Video Similarity Detector 开发者 Wiki

这里是 Video Similarity Detector 的开发者入口。项目是本地优先的 Tauri 桌面应用：React/TypeScript 负责界面，Rust 负责桌面生命周期、路径校验、进程和资源管理，Python 负责视频识别、缓存、匹配和报告生成。

当前代码基线：**v1.3.1**。Wiki 页面以 `main` 分支代码为准；版本化数据契约以 `video_sim/recognition_contract.py` 和桌面端类型定义为准。历史 README 可能描述过旧的评分实现，阅读报告或开发适配器时请先核对当前契约版本。

## 开发者入口

- [[系统架构|Architecture]]：进程边界、数据流、缓存和事件协议。
- [[Python API 与 CLI|Python-API-and-CLI]]：Python 模块入口、批量 CLI 和 Flask 兼容 API。
- [[桌面端后端 API|Desktop-Backend-API]]：Tauri command、事件和前端调用约定。
- [[任务与报告 Schema|Task-and-Report-Schema]]：任务清单、断点续跑、报告字段和版本规则。
- [[识别逻辑|Recognition-Logic]]：从扫描、动态抽帧到时间一致性验证的当前实现。
- [[开发与构建|Development-and-Build]]：开发环境、检查、测试和本地打包。
- [[发布流程|Release-Process]]：版本同步、标签触发和资源清单。

## 面向普通用户

图形界面操作手册应放在 GitHub Pages，方便没有编程背景的用户按界面操作：

[打开普通用户操作手册](https://roamerfly.github.io/video-similarity-detector/)

Wiki 保留少量用户背景页，便于开发者复现用户场景：[[安装与运行环境|Installation-and-Environments]]、[[分析参数与预设|Analysis-Presets-and-Parameters]]、[[故障排查|Troubleshooting]]。

## 项目定位

- 支持视频相似、片段包含、部分重叠和近似重复识别。
- `duplicate_file` 模式只做文件级重复检查，不加载 CLIP。
- 视频相似模式会复用每个视频的昧特征缓存，再执行候选粗筛和双向精确比较。
- 报告由 Python 写出 JSON、CSV、HTML；桌面端读取 JSON 并提供筛选、复核和文件管理。
- AI 运行环境、离线 CLIP 模型和独立 FFmpeg 环境与应用本体分开管理。

## 重要边界

识别结果是相似性证据，不是逐像素证明。CLIP 视觉语义相似度可能把相同场景、人物或构图判为相似；报告消费方必须保留人工复核入口，不应把单个分数作为版权或法律判断的唯一依据。

[源代码](https://github.com/RoamerFly/video-similarity-detector) · [问题反馈](https://github.com/RoamerFly/video-similarity-detector/issues) · [最新 Release](https://github.com/RoamerFly/video-similarity-detector/releases/latest)
