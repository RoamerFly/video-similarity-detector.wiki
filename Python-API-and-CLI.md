# Python API 与 CLI

本页描述仓库根目录的 Python 实现。桌面版通过 Tauri 启动 `scripts/batch_compare.py`；直接调用 Python 模块时，调用方必须自己准备依赖、模型缓存和路径。Python 版本契约当前为 `video_sim.__version__ = "1.3.1"`，但报告和特征缓存还会独立记录各自的 schema 版本。

## 依赖与导入边界

```powershell
python -m pip install -r requirements.txt
```

核心模块按职责拆分：

| 模块 | 入口 |
| --- | --- |
| `video_sim.scanner` | `scan_videos(input_dir, recursive=True)` |
| `video_sim.preprocess` | `PreprocessConfig`、`preprocess_frame_for_hash`、`preprocess_frame_for_clip` |
| `video_sim.frame_sampler` | `DynamicFrameSampler`、`RetainedFrame`、`sample_frames` |
| `video_sim.embedder` | `VideoEmbedder`、`FrameEmbeddingCache`、`embed_frames_with_cache` |
| `video_sim.indexer` | `build_frame_index`、`FrameIndexResult` |
| `video_sim.candidate_selector` | `build_candidate_summary`、`select_candidate_pairs` |
| `video_sim.matcher` | `FrameMatch`、`ContainmentResult`、`compare_frame_indexes_bidirectional` |
| `video_sim.temporal_alignment` | `align_matches`、`TemporalAlignment` |
| `video_sim.segmenter` | `fixed_window_similarity`、`aggregate_bidirectional_segments` |
| `video_sim.reporter` | `BatchReportData`、`write_json_report`、`write_csv_report`、`write_html_report` |
| `video_sim.recognition_contract` | 报告/缓存/视频对身份和版本常量；保持轻量，不导入 Torch、FAISS 或解码器 |

## 生产批量 CLI

最小调用：

```powershell
python scripts/batch_compare.py `
  --input D:\videos `
  --cache-dir D:\video-data `
  --output D:\video-data\reports\batch.json
```

脚本会把 `--output` 的扩展名替换为 `.json`、`.csv`、`.html` 三个同名报告。未指定输出时，默认写到 `<cache-dir>/reports/batch_report_<YYYYMMDD_HHMMSS>.*`。

### 参数分组

下表来自 `scripts/batch_compare.py` 当前 `argparse` 定义。桌面端会把界面配置转换为同名 CLI 参数。

| 参数 | 默认值/取值 | 作用 |
| --- | --- | --- |
| `--input` | 必填 | 递归扫描视频的目录 |
| `--cache-dir` | `data` | 特征、候选摘要、任务和断点目录 |
| `--output` | 自动生成 | 报告 JSON 基路径 |
| `--skip-threshold` | `0.90` | pHash 相似度达到此值时跳过当前帧 |
| `--max-gap-sec` | `5.0` | 即使画面变化不大也强制保留帧的最大间隔 |
| `--frame-step` | `1` | 动态抽帧检查步长；1 表示逐帧 |
| `--match-threshold` | `0.65` | CLIP 帧匹配最低余弦相似度 |
| `--window-size` | `30.0` | 时间窗口统计秒数 |
| `--top-k` | `10` | 每个源帧从目标索引取的候选数 |
| `--candidate-limit` | `20` | 每个视频保留的粗筛目标数；0 表示所有视频对 |
| `--compare-workers` | `1` | 精确比较并发数，实际限制为 1–8 |
| `--disable-early-stop` | 关闭 | 禁止保守早停，强制完成双向查询 |
| `--min-segment-duration` | `5.0` | 报告片段最短秒数 |
| `--min-segment-matches` | `3` | 片段最少匹配点 |
| `--offset-tolerance` | `3.0` | 同一时间轨迹允许的偏移波动秒数 |
| `--device` | `auto` | `cpu`、`cuda` 或 `auto` |
| `--force` | 关闭 | 忽略有效特征缓存并重建 |
| `--error-tolerance` | `balanced` | `strict`、`balanced`、`lenient`、`failure_only` 或 `custom` |
| `--error-severe-limit` | `-1` | 自定义严重码流错误阈值；0 禁用该阈值 |
| `--error-missing-limit` | `-1` | 自定义缺失画面阈值；0 禁用该阈值 |
| `--skip-stream-validation` | 关闭 | 跳过 FFmpeg 预检 |
| `--cancel-file` | 空 | 桌面端创建的取消标志路径 |
| `--task-id` | 自动生成 | 持久任务目录的安全 ID |
| `--task-match-key` | 空 | 桌面端用来匹配目录与配置的键 |
| `--task-config-json` / `--task-config-file` | 空 | 写入任务清单的桌面配置；优先使用文件以容纳大视频列表 |
| `--video-list` | 空 | JSON 字符串数组；指定时只分析其中的视频 |
| `--target-stage` | 空 | `scan`、`cache`、`features`、`candidate`、`compare`、`report` 之一，完成该阶段后退出 |
| `--redo-stage` | 关闭 | 重置目标阶段及后续阶段 |

预处理参数由 `video_sim.preprocess.add_preprocess_args` 追加：`--crop-black-borders`、`--resize-mode {center_crop,letterbox}`、`--input-size`（默认 224）、`--portrait-rotation {left_90,right_90}`。批量脚本另支持 `--segment-refinement-mode {off,copy,copy-mirror}` 及其采样步长、padding、搜索半径、帧预算、时间预算、像素阈值和支持帧阈值参数；默认关闭局部精修。

### 阶段和退出行为

批量流程的任务阶段及权重固定在脚本中：

```text
scan      扫描与码流校验       12
cache     检查可复用缓存        8
features  动态抽帧与特征提取   35
candidate 候选视频粗筛          8
compare   视频两两比较          30
report    生成分析报告          7
```

阶段完成后可用 `--target-stage` 返回，下一次运行会检查前置阶段；`--redo-stage` 会清除目标阶段下游状态。检测到取消标志时抛出内部 `AnalysisCancelled`，关闭 SQLite 写入器并结束进程，退出码通常为 130。

## 两视频 CLI

`compare_two.py` 适合复现单个视频对，参数和生产脚本的抽帧、匹配、预处理、局部精修参数一致，但只接受 `--video-a`、`--video-b`，不做候选粗筛和任务清单：

```powershell
python scripts/compare_two.py `
  --video-a D:\videos\a.mp4 `
  --video-b D:\videos\b.mp4 `
  --cache-dir D:\video-data `
  --match-threshold 0.72 `
  --top-k 24 `
  --offset-tolerance 1 `
  --output D:\video-data\reports\pair.json
```

`--output` 省略时报告打印到 stdout；指定后输出单个 JSON。`--segment-refinement-mode copy` 或 `copy-mirror` 才会启用局部原始帧验证。

`index_video.py` 是旧的单视频缓存入口，最小调用如下；新业务优先使用 `embed_frames_with_cache` 或批量脚本：

```powershell
python scripts/index_video.py --video D:\videos\a.mp4 --cache-dir D:\video-data --device auto
```

`extract_frames.py` 和 `embed_video.py` 是向后兼容包装器，分别重新导出抽帧和嵌入 API。`app.py` 也是旧的 Flask 兼容服务，不是 Tauri 桌面后端。

## 核心 Python API

### 抽帧与预处理

```python
from video_sim.frame_sampler import DynamicFrameSampler
from video_sim.preprocess import PreprocessConfig, ResizeMode

sampler = DynamicFrameSampler(
    skip_threshold=0.90,
    max_gap_sec=5.0,
    frame_step=1,
    preprocess_config=PreprocessConfig(
        crop_black_borders=True,
        resize_mode=ResizeMode.CENTER_CROP,
        input_size=224,
    ),
)
frames = sampler.sample("input.mp4")
# RetainedFrame: frame_index, timestamp, phash, clip_frame (RGB uint8)
```

批量路径应优先使用 `sample_stream(video_path, retained_callback, progress_callback=None)`，逐个回调保留帧，避免把所有预处理图像同时堆在内存中。`clip_frame` 已完成几何处理和 RGB 转换，嵌入调用方不要重复预处理。

### 缓存、嵌入和索引

```python
from video_sim.embedder import (
    FrameEmbeddingCache,
    VideoEmbedder,
    embed_frames_with_cache,
)
from video_sim.indexer import build_frame_index

cache = embed_frames_with_cache(
    "input.mp4",
    sampler=sampler,
    cache_dir="data",
    device="cuda",       # cpu / cuda / auto
    force=False,
    preprocess_config=sampler.preprocess_config,
    skip_threshold=0.90,
    max_gap_sec=5.0,
    frame_step=1,
)
frame_index = build_frame_index(cache)
```

`FrameEmbeddingCache` 保存为 NPZ，包含 `video_path`、`frame_indices`、`timestamps`、`phashes`、`thumbnail_paths`、`embeddings`、`preprocess_config` 和 JSON `metadata`。`embeddings` 是 `float32` 的 L2 归一化向量；当前实现读取 `CLIPVisionModel.pooler_output`，ViT-B/32 的实际视觉隐藏向量维度为 768。`load_valid` 会同时比较源文件大小/mtime、抽帧和预处理参数、模型指纹、运行精度和 `FRAME_CACHE_SCHEMA_VERSION`。

生产缓存默认走有界 streaming pipeline：CPU 直接边抽边批量嵌入，CUDA 使用有界队列。可通过 `VIDEO_SIM_STREAMING_PIPELINE=0` 为兼容性调试关闭；`VIDEO_SIM_EMBED_BATCH_SIZE` 可覆盖批大小，`VIDEO_SIM_STREAMING_QUEUE_SIZE` 控制 GPU 队列批数。调试时应以 metrics 和进程 RSS 验证效果，环境变量不是内存绝对上限。

### 匹配和报告

```python
from video_sim.matcher import compare_frame_indexes_bidirectional
from video_sim.segmenter import (
    aggregate_bidirectional_segments,
    fixed_window_similarity,
)

result = compare_frame_indexes_bidirectional(
    cache_a, cache_b, index_a, index_b,
    match_threshold=0.65,
    top_k=10,
    early_stop=True,
    offset_tolerance_sec=3.0,
)
```

`result` 是 `ContainmentResult`，包含双向 coverage、平均/原始相似度统计、关系标签、原始匹配和时间验证后的 `verified_matches_a_to_b` / `verified_matches_b_to_a`。报告层应使用 `BatchReportData.add_pair_result`，不要自行把 raw matches 当作最终片段证据。

## Flask 兼容 API

运行：

```powershell
python app.py
```

服务监听 `0.0.0.0:5000`，当前接口如下：

| 方法 | 路径 | 请求 | 成功返回 |
| --- | --- | --- | --- |
| GET | `/health` | 无 | `{ "status": "ok" }` |
| POST | `/index` | `{ "video_path": "...", "video_id": "..." }` | 处理消息和 `embedding_shape` |
| POST | `/query` | `{ "video_path": "...", "top_k": 5 }` | `{ "query_video", "results": [{"video", "similarity"}] }` |

该服务会延迟初始化 `get_embedder()` 和旧 `VideoMatcher(use_legacy_paths=True)`，依赖项目根目录的 `faiss_video_index.bin` / `video_meta.txt`。它保留给旧集成使用，不支持桌面任务、当前 batch 报告契约或 Tauri 事件协议。

## 兼容性提醒

- 生产批量分析的 cache/report identity 来自 `recognition_contract.py`；不要只按文件名复用 NPZ。
- 任何改动抽帧、预处理、模型、精度或匹配参数的代码都必须让缓存失效或更新身份字段。
- `CONTAINMENT_SCORING_VERSION` 当前为 5；历史说明中的评分版本不代表当前结果含义。
- 只读取报告中 `alignment_computed=true` 时的 verified matches 生成窗口和片段；空 verified 列表是有效的拒绝结果。
