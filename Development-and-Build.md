# 开发与构建

## 技术栈和目录

- 桌面端：Tauri、Rust、React、TypeScript、Vite、Zustand
- 识别：Python、PyTorch、Transformers、CLIP、FAISS、OpenCV、Decord
- 合并：FFmpeg、FFprobe
- 测试：Vitest、Pytest、Cargo test、ESLint

```text
video-containment-detector/
├─ desktop/           # Tauri + React 桌面端
├─ desktop/src-tauri/ # Rust command、进程和资源管理
├─ scripts/           # 批量识别、合并和构建入口
├─ video_sim/         # 抽帧、预处理、嵌入、候选、匹配和报告
├─ tests/             # Python 测试
├─ docs/              # 设计和优化记录
└─ .github/workflows/ # 质量检查和 Release
```

## 开发环境

发布工作流使用 Node 22、Python 3.10；本地 Python 使用 3.10 或更高版本时应优先复用项目依赖约束。还需要 Rust stable/Cargo、Windows 对应的 WebView2/编译工具，以及可用的 FFmpeg/FFprobe 和 CLIP 模型资源。

```powershell
git clone https://github.com/RoamerFly/video-similarity-detector.git
cd video-similarity-detector
python -m pip install -r requirements.txt
cd desktop
npm install
npm run tauri:dev
```

## 检查与测试

```powershell
cd desktop
npm run lint
npm run lint:css
npm test -- --run
npm run build

cargo fmt --manifest-path src-tauri/Cargo.toml -- --check
cargo clippy --manifest-path src-tauri/Cargo.toml --all-targets --all-features -- -D warnings
cargo test --manifest-path src-tauri/Cargo.toml
```

Python 侧：

```powershell
cd ..
python -m pytest
python -m compileall video_sim scripts
```

涉及识别算法的改动应同时覆盖缓存身份、取消/恢复和异常视频路径；只测单个 happy path 容易掩盖报告兼容或任务恢复问题。

## Windows 构建

`desktop/package.json` 提供 `build:windows` 和 `build:windows:gpu` 脚本；也可以直接使用脚本：

```powershell
cd desktop
.\build-windows.bat
.\build-windows-gpu.bat
.\build-windows-gpu-fast.bat
```

快速脚本 `build-windows-gpu-fast.ps1` 支持 `-Launch`、`-SkipFrontendBuild`、`-SkipNpmInstall`、`-ForceNpmInstall`、`-SkipRuntimeCheck`、`-NoStopRunningApp`、`-OutputDir`、`-GpuEnvDir` 和 `-MergeEnvDir`。快速构建适合本地验证，发布前仍应执行完整前端、Rust 和资源检查。Linux/macOS 使用仓库对应的 `build-linux.sh`、`build-macos.sh` 或 Release workflow，不要把 Windows 目录直接当作跨平台产物。

## 构建注意事项

前端必须先生成，再由 Tauri 打包；如果只改 Rust command，仍要确认 TypeScript service 的 invoke 名称、参数和返回类型一致。环境目录、模型归档和 `dist_*` 输出可能很大，开发时不要提交到 Git；检查状态时保留其他协作者的未提交文件。

识别性能改动至少记录：视频数量和时长、候选对数量、报告版本、CPU/GPU、峰值 RAM/VRAM 和总耗时。算法改变覆盖率或关系边界时，应递增 scoring 版本，避免旧报告被误读为新结果。
