# 桌面端后端 API

桌面端由 React/TypeScript 前端、`desktop/src/services/backend.ts` 适配层和 Tauri/Rust 后端组成。前端通过 Tauri 的 `invoke` 调用 Rust command；分析与合并进程的状态通过事件总线回传。新增 command 时，通常需要同时更新 Rust 注册、TypeScript 类型和调用适配器。

## 调用约定

```ts
import { invoke } from '@tauri-apps/api/core'

const paths = await invoke<ReportPathsPayload>('run_batch_compare', {
  config,
})
const task = await invoke<AnalysisTaskRecord>('get_analysis_task', {
  request: { taskId, cacheDir, projectRoot },
})
```

命令参数使用 Rust/serde 的 camelCase 字段，前端 service 负责把界面状态转换为后端配置。路径必须先经过选择器或后端路径校验；不要在前端直接拼接并假设用户路径有效。失败时 command 返回带上下文的错误字符串，界面应显示错误并允许用户重新检查环境或路径。

## Command 清单

### 应用、更新与资源

| command | 作用 |
|---|---|
| `get_app_info` | 读取应用版本和运行时信息 |
| `check_for_updates` | 检查应用更新 |
| `download_and_install_update` / `cancel_update_download` / `get_update_download_status` | 应用更新下载、取消和查询 |
| `open_release_page` / `open_project_page` | 打开发布页或项目页 |
| `get_clip_model_status` / `check_clip_model_update` / `install_clip_model` / `cancel_clip_model_install` / `get_clip_model_download_status` | 离线 CLIP 模型状态、更新和安装 |
| `runtime_manager::get_runtime_status` / `check_runtime_update` / `install_runtime` / `migrate_legacy_runtime` / `remove_legacy_runtime` / `cancel_runtime_install` / `get_runtime_download_status` | AI Python/CUDA 运行环境管理 |
| `get_merge_runtime_status` / `check_merge_runtime_update` / `install_merge_runtime` / `cancel_merge_runtime_install` | 独立 FFmpeg/FFprobe 环境管理 |

### 文件选择、环境和模板

`select_video_directory`、`select_video_files`、`select_audio_files`、`select_subtitle_files`、`select_output_directory` 和 `select_python_executable` 调用系统选择器。`validate_video_export` 校验导出位置；`scan_videos`、`probe_video_metadata` 读取视频；`check_python_env` 和 `check_environment` 检查 Python、CUDA、GPU、CLIP 与 FFmpeg 状态。

配置模板由 `list_config_templates`、`save_config_template`、`delete_config_template` 管理。模板属于用户配置，不应被当作任务快照；可复现任务应保存任务中的 `config` 与 `matchKey`。

### 分析任务与识别

| command | 作用 |
|---|---|
| `list_analysis_tasks` / `get_analysis_task` | 读取任务列表或单个任务 manifest |
| `create_analysis_task` / `update_analysis_task` / `delete_analysis_task` | 创建、更新、删除任务 |
| `scan_analysis_task_cache` | 扫描任务缓存并返回可复用信息 |
| `run_batch_compare` | 启动 Python 批量识别，参数为 `{ config }` |
| `run_duplicate_file_check` | 执行文件级重复检查，不调用 CLIP 识别 |
| `cancel_current_task` | 请求当前分析任务取消 |
| `wait_for_analysis_task_shutdown` | 等待分析子进程完成退出 |

`run_batch_compare` 返回 `AnalysisFinishedPayload` 对应的报告路径：`reportJson`、`reportCsv`、`reportHtml`。分析进度不是 command 返回值，而是由下文事件逐步通知。分析没有独立的暂停 command；界面暂停时应取消并等待进程退出，之后用相同任务配置和检查点继续运行。

### 报告、媒体与文件

`list_reports`、`read_report`、`read_report_overview` 和 `read_text_file` 负责报告读取；`delete_report` 与 `update_report_entries` 修改报告记录。媒体读取使用 `path_status`、`authorize_media_path`、`capture_video_frame` 和 `capture_comparison_frame`。文件操作包括 `delete_files`、`rename_file`、`move_files`、`cancel_move_files`、`get_file_move_status`、`clear_cache`、`scan_cache` 和 `clear_cache_items`。`open_file`、`reveal_in_folder`、`open_path` 只负责交给操作系统打开或定位路径。

### 视频合并与窗口

视频合并 command 为 `run_video_merge`、`render_video_merge_preview`、`cancel_video_merge`、`pause_video_merge` 和 `resume_video_merge`。合并暂停/继续由 Rust 合并任务直接支持，与分析任务的取消后恢复机制不同。

窗口控制 command 为 `minimize_window`、`maximize_window`、`toggle_maximize_window`、`set_close_to_tray`、`set_close_behavior`、`close_window` 和 `is_window_maximized`。

## 分析事件协议

前端 `listenAnalysisEvents` 订阅以下事件：

| 事件 | Rust payload | 语义 |
|---|---|---|
| `analysis-log` | `{ stream, line, timestamp }` | Python stdout/stderr 的一行日志 |
| `analysis-progress` | `{ stage, progress, subStage?, subProgress? }` | 当前阶段和 0–100 进度 |
| `analysis-video-quarantined` | 视频隔离信息 | 单个视频预检失败，任务可按容错策略继续 |
| `analysis-stage-finished` | 阶段完成信息 | 某个阶段完成，可更新任务 manifest |
| `analysis-finished` | `{ reportJson, reportCsv, reportHtml }` | 三种报告已写出 |
| `analysis-error` | 分析错误信息 | 任务失败或需要用户处理 |

Python 进程输出的标准进度协议是：

```text
PROGRESS|phase|current|total|message|sub_current|sub_total|sub_label
```

消息中的 `|` 会被替换，避免破坏协议解析。阶段 ID 固定为 `scan`、`cache`、`features`、`candidate`、`compare`、`report`；不要使用展示文本作为持久化阶段值。

## 生命周期与并发

分析调用顺序通常是：创建或读取任务 → 扫描/检查缓存 → `run_batch_compare` → 订阅事件 → 收到 `analysis-finished` 或 `analysis-error` → `wait_for_analysis_task_shutdown` → 读取报告。取消后必须等待子进程退出，不能立即复用同一个任务目录启动第二个进程。

报告和任务读取发生在 Rust 侧，路径访问应遵守应用授权目录。新增文件读取入口时，应复用 `authorize_media_path`/`path_status` 的安全边界，并避免把任意用户输入直接传给 shell。
