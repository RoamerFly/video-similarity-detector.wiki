# 安装与运行环境

## 下载哪个文件

| 平台 | 推荐文件 |
| --- | --- |
| Windows 普通电脑 | `Video_Similarity-vX.Y.Z-windows-x64-cpu-installer.exe` |
| Windows NVIDIA GPU | `Video_Similarity-vX.Y.Z-windows-x64-gpu-installer.exe` |
| macOS Apple Silicon | `Video_Similarity-vX.Y.Z-macos-arm64-installer.dmg` |
| macOS Intel | `Video_Similarity-vX.Y.Z-macos-x64-installer.dmg` |
| Debian / Ubuntu | `Video_Similarity-vX.Y.Z-linux-x64-installer.deb` |
| Fedora / openSUSE / RHEL | `Video_Similarity-vX.Y.Z-linux-x64-installer.rpm` |

文件名含 `portable` 的包可解压直接运行。`runtime`、`ffmpeg-runtime`、`.sig`、`.sha256` 和 `latest.json` 是应用自动更新或环境安装使用的资源，普通用户无需手动下载。

## 三类资源相互独立

| 资源 | 用途 | 默认位置 |
| --- | --- | --- |
| 应用本体 | 桌面界面、Rust 后端和业务逻辑 | 安装目录 |
| AI 运行环境 | Python、PyTorch、FAISS、CPU/CUDA 依赖 | 程序同级 `env` |
| CLIP 模型 | 视频帧视觉特征 | 程序同级 `models/clip-vit-base-patch32` |
| 视频合并环境 | FFmpeg、FFprobe 与许可证 | 程序同级 `merge-env` |

只更新界面或业务逻辑时，通常只更新应用本体，不需要重新下载 AI 环境、模型或 FFmpeg。程序会根据资源清单和实际文件哈希判断是否需要更新，不以应用版本号代替环境版本判断。

## Windows CPU 与 GPU

- CPU 版兼容性更好，适合没有受支持 NVIDIA 显卡的电脑。
- GPU 版要求 NVIDIA Turing 或更新架构、计算能力 7.5+，并建议使用 R580 或更新驱动。
- GPU 主要加速 CLIP 特征提取。候选调度、报告生成和部分解码仍会使用 CPU、内存与磁盘。
- GPU 环境接近 2 GiB，CPU 环境通常为数百 MB，请预留下载和解压空间。

## 离线安装 CLIP

模型名称：`openai/clip-vit-base-patch32`。可从 Release 下载 `clip-vit-base-patch32.zip`，解压后结构应为：

```text
程序目录/
└─ models/
   └─ clip-vit-base-patch32/
      ├─ config.json
      ├─ preprocessor_config.json
      └─ pytorch_model.bin
```

程序依次查找程序同级模型目录、个人 Hugging Face 缓存和联网下载。应用覆盖升级不会删除模型目录。

## 视频合并环境

合并功能使用独立 FFmpeg/FFprobe。设置页“视频合并环境”只下载小型 FFmpeg 环境包，不会连带下载 Python、PyTorch 或 CUDA。也可通过环境变量指定已有工具：

```text
VIDEO_SIM_FFMPEG=<ffmpeg 可执行文件路径>
VIDEO_SIM_FFPROBE=<ffprobe 可执行文件路径>
```

## 更新与重装

点击“重装/更新环境”后：

1. 获取 GitHub 最新资源清单。
2. 比较平台、环境类型、版本和 SHA-256。
3. 需要更新时提供更新操作。
4. 已是最新版时询问是否强制重装。
5. 下载到临时目录，校验后再替换旧环境；失败时尽量保留原环境。

升级前仍建议备份重要报告和自定义设置。环境问题请参阅 [[故障排查|Troubleshooting]]。

