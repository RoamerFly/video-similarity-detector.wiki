# 系统架构

## 分层与职责

```text
React + TypeScript + Zustand
        │  @tauri-apps/api/core invoke / event listen
        ▼
Tauri Rust 桌面后端（desktop/src-tauri/src/main.rs）
        │  参数校验、路径解析、资源检测、子进程和文件操作
        ├──────────────► Python batch_compare.py
        │                         │
        │                         └─ video_sim/*
        │                            抽帧 → 预处理 → CLIP → FAISS → 匹配 → 报告
        └──────────────► Python merge_videos.py / 文件级检查
```

界面层不直接导入 Python。`desktop/src/services/backend.ts` 是前端的后端适配层，负责把 TypeScript 对象转换为 Tauri command 的 `request` 或 `config` 参数。Rust 负责选择应用目录、检查路径边界、选择 Python/FFmpeg、启动子进程并将进度转成 Tauri 事件。Python 只负责领域计算和报告文件，不负责桌面窗口或 UI 状态。

代码入口：

| 层 | 目录/文件 | 主要职责 |
| --- | --- | --- |
| UI | `desktop/src/pages/`, `desktop/src/components/` | 分析、结果、对比、合并和设置页面 |
| 前端适配 | `desktop/src/services/backend.ts` | command 调用、事件监听、类型契约 |
| 前端状态 | `desktop/src/stores/` | 分析、报告、环境、合并和设置状态 |
| Tauri 后端 | `desktop/src-tauri/src/main.rs` | 路径、进程、报告、文件和窗口 command |
| 资源管理 | `desktop/src-tauri/src/runtime_manager.rs` | AI/FFmpeg 环境下载、哈希校验和替换 |
| Python 编排 | `scripts/batch_compare.py` | 扫描、缓存审计、候选和两两比较编排 |
| Python 核心 | `video_sim/` | 抽帧、嵌入、索引、匹配、时间对齐和报告 |

## 一次视频相似分析的时序

1. `run_batch_compare` 校验视频目录、缓存目录和输出目录，生成任务 ID、取消标志、任务配置 JSON 和可选的视频列表 JSON。
2. Rust 通过 `Command` 启动 `python -u scripts/batch_compare.py`，传入 `--input`、`--cache-dir`、`--output`、分析参数、`--task-id`、`--task-config-file` 等参数。
3. Python 扫描视频并执行 FFmpeg 码流预检；损坏视频可移入 `data/error_videos`，并通过 `ANALYSIS_VIDEO_QUARANTINED|<json>` 通知桌面端。
4. Python 审计每个视频的 `frame_features.npz` 和候选摘要。有效缓存复用，失效或 `--force` 时重新抽帧和提取 CLIP 特征。
5. 候选阶段用有界的全局 FAISS 草图和辅助签名筛出视频对；`candidate_limit=0` 或候选上限覆盖全部视频时直接保留所有组合。
6. 精确阶段通过 `ExactResourcePool` 按活动视频对加载缓存，使用预建 FAISS 帧索引执行 A→B、B→A 双向查询和时间一致性验证。已完成视频对逐条写入 SQLite 检查点。
7. Python 按候选顺序生成 JSON、CSV、HTML 三个报告，同时更新 `task.json`。
8. Rust 读取 stdout/stderr，把 `PROGRESS|...` 转为 `analysis-progress`，把普通输出转为 `analysis-log`，成功时发出 `analysis-finished`。

## 事件协议

Python 进度行的基础格式为：

```text
PROGRESS|<phase>|<current>|<total>|<message>|<sub_current>|<sub_total>|<sub_label>
```

当前阶段映射：`scan`、`model`、`index`、`candidate`、`compare`、`report`。附加子进度字段可省略。消息中的 `|` 会被替换成全角斜线，消费方不要用未经处理的竖线切分用户文本。

Rust 向前端发出的主要事件为：

| 事件 | payload |
| --- | --- |
| `analysis-log` | `{ stream: "stdout" | "stderr", line, timestamp }` |
| `analysis-progress` | `{ stage, progress, subStage?, subProgress? }`，`progress` 为 0–100 |
| `analysis-video-quarantined` | 原路径、隔离路径、剩余视频数和 `moved` |
| `analysis-stage-finished` | `{ taskId, stageId }` |
| `analysis-finished` | `{ reportJson, reportCsv, reportHtml }` |
| `analysis-error` | `{ message, runId? }` |
| `merge-log` / `merge-progress` / `merge-finished` / `merge-error` | 视频合并对应的日志、进度、输出路径和错误 |

任务取消通过 `cancel_current_task` 创建取消信号文件并请求子进程退出；恢复前调用 `wait_for_analysis_task_shutdown`，避免旧 Python 进程的尾部事件污染新运行。前端还以 `runId` 丢弃旧运行的错误事件。

## 数据目录

默认项目根目录下的 `data/` 是运行数据目录。缓存目录可以在设置中改为任意用户路径，因此下面的 `data` 表示配置的 `cacheDir`：

```text
<cacheDir>/
├─ video_cache/<safe-stem>_<sha1-12>/
│  └─ <profile>/frame_features.npz
├─ cache/tasks/<task-id>/
│  ├─ task.json
│  ├─ resume.state.json
│  └─ resume.state.pairs-<signature-16>.sqlite3
├─ cache/candidates/<...>          # 候选摘要及其元数据
├─ reports/                        # 若未指定 output，批量报告默认写入这里
└─ error_videos/                   # 码流校验失败视频的隔离目录（项目根 data）
```

报告输出目录是 `outputDir`，不必与缓存目录相同。任务清单中的相对缓存产物包含 `pathBase`，可为 `cacheDir`、`projectRoot` 或 `absolute`，后端解析时会限制在允许的目录链内。

## 运行时与资源边界

应用本体、Python AI 运行环境、CLIP 模型和独立 FFmpeg 合并环境分开安装。`runtime_manager.rs` 从 GitHub Release 的 `resource-manifest.json` 选择当前平台资源，并对压缩包或模型文件做 SHA-256 校验后再替换目标目录。应用更新不等于模型或运行环境更新。

分析子进程设置 `OMP_NUM_THREADS=1`、`TORCH_NUM_THREADS=1`；GPU 分析默认设置 `VIDEO_SIM_EMBED_BATCH_SIZE=8`。精确阶段的 `compare_workers` 在 1–8 之间限制，并由 `ExactResourcePool` 控制同时常驻的视频缓存数量。候选阶段和精确阶段分别设置 FAISS 线程预算，不能把候选阶段的全局线程设置当作精确阶段预算。

## 修改边界

- 改识别语义、缓存身份或报告字段时，同时更新 `recognition_contract.py`、测试和本 Wiki 的版本说明。
- 改 command 参数时，同时修改 Rust request struct、`generate_handler!`、`backend.ts` 类型和调用处。
- 改事件字段或进度协议时，同时修改 Python 发射点、Rust 解析器、前端 listener 和测试。
- 改资源资产命名或版本时，需要同步运行时清单生成逻辑和 Release workflow。
- 不要让 `video_sim` 导入桌面依赖；轻量契约模块应保持不导入 Torch、FAISS 或解码器。
