# 发布流程

本项目的 Release 同时涉及桌面应用、Python 识别代码、运行环境、FFmpeg 和离线 CLIP 模型。应用版本变化与模型/算法变化可以独立发生，不能只根据 UI 版本判断模型是否需要更新。

## 发布前检查

在仓库根目录检查版本文件是否同步：

```powershell
python scripts/set_release_version.py v1.3.1 --check
```

该检查覆盖 `desktop/package.json`、`desktop/package-lock.json`、Tauri 配置、`Cargo.toml`/`Cargo.lock` 和 `video_sim/__init__.py`。发布提交前还应运行前端 lint/build、Rust fmt/clippy/test、Python 测试，并确认 `git status` 中没有误加入的本地运行环境和构建产物。

## Git 标签触发

`.github/workflows/release.yml` 在推送匹配 `v*` 的标签时触发，也支持手动 `workflow_dispatch`。质量检查通过后，workflow 并行构建 Linux、macOS、Windows CPU/GPU 产物，并打包独立 FFmpeg 运行环境、AI 运行时与离线 CLIP 模型。

典型发布顺序：

```powershell
git checkout main
git pull --ff-only
python scripts/set_release_version.py v1.3.1
git diff --check
git commit -am "release: v1.3.1"
git tag v1.3.1
git push origin main --follow-tags
```

版本号和标签应使用同一版本。若只更新文档或前端，仍需根据实际变更决定是否重新构建模型与运行时资源。

## 构建与资源

工作流固定使用 Node 22、Python 3.10，并锁定发布所用 CLIP revision。构建前会生成资源 manifest 和 SHA-256 校验信息；Release 页面由 `softprops/action-gh-release` 发布。安装器、免安装目录、CPU/GPU 包、FFmpeg 包和模型归档应分别保留清晰的目标平台/运行时标识，避免用户把 GPU 包当作 CPU 包覆盖安装。

应用启动时的环境更新检查应比较对应资源的版本/哈希，而不是简单把 GitHub Release 版本当成模型或运行时版本。资源更新失败必须保留原有可用环境，下载临时文件完成校验后再替换。

## 发布后验证

发布完成后检查：

- GitHub Actions 的质量、构建和发布 job 均成功。
- Release 页面包含各目标平台预期资产及校验文件。
- Windows CPU 与 GPU 包都能启动，设置页能检测 Python/CUDA/CLIP/FFmpeg。
- 使用小型视频集完成一次批量分析和一次视频合并，报告 JSON/CSV/HTML 均可读。
- 更新检查、取消下载、模型/运行时重装失败回滚路径可用。

Wiki 与面向普通用户的 GitHub Pages 是两套内容：本 Wiki 解释接口、数据结构和构建过程；用户操作手册应链接到 `https://roamerfly.github.io/video-similarity-detector/`。
