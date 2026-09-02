# 任务与报告 Schema

本文档描述当前代码使用的任务 manifest、缓存检查点和分析报告格式。任务 schema 与报告 schema 是两个版本系统；升级其中一个不代表另一个自动升级。

## 任务 manifest

任务文件位于：

```text
<cacheDir>/cache/tasks/<safeTaskId>/task.json
```

Rust 创建的任务记录当前 `version` 为 `1`。`AnalysisTaskRecord` 的字段如下：

| 字段 | 含义 |
|---|---|
| `version` | 任务 manifest 版本，当前为 1 |
| `id` / `name` | 任务标识和显示名称 |
| `status` | `created`、`preparing`、`running`、`paused`、`failed` 或 `completed` 等生命周期状态 |
| `createdAt` / `updatedAt` | ISO 时间戳 |
| `videoDir` / `videoCount` | 输入目录和视频数量 |
| `totalPairs` / `completedPairs` / `failedPairs` | 总候选对、已完成对、失败对统计 |
| `progress` / `stage` | 总进度和当前阶段 ID |
| `matchKey` | 输入视频与有效识别参数的任务匹配键 |
| `videos` | 视频清单及 `{ path, size, mtimeMs }` 指纹 |
| `config` | 本次运行的完整识别配置快照 |
| `reportJson` / `reportCsv` / `reportHtml` | 生成后的报告路径 |
| `activeStage` / `stages` | 阶段状态、进度及时间信息 |
| `cacheArtifacts` | 缓存产物描述和相对路径 |
| `reusedVideoCaches` / `generatedVideoCaches` | 本次运行复用和生成的视频缓存 |

阶段 ID 固定为 `scan`、`cache`、`features`、`candidate`、`compare`、`report`。默认权重分别为 12、8、35、8、30、7，总和为 100；权重只用于总体 UI 进度，不改变识别分数。

## 任务匹配与恢复

桌面端生成的匹配键带有 `v2:cyrb53` 前缀，包含输入视频路径、文件信息、分析参数和 `videoPaths`。Python 侧还会计算配对检查点的 SHA-256 签名。任务目录中的 SQLite 文件名为：

```text
resume.state.pairs-<sha256(signature)[:16]>.sqlite3
```

表结构是：

```sql
CREATE TABLE completed_pairs (
  pair_key TEXT PRIMARY KEY,
  pair_json TEXT NOT NULL
);
```

数据库启用 WAL，配对结果通过主键 upsert。加载恢复数据时会同时验证当前任务签名、报告 schema 和识别 scoring 版本；过期或不匹配的配对记录会被忽略并重新计算。取消分析后继续任务依赖这些检查点，不能把“暂停”当成正在运行的 Python 进程仍然保留。

## 报告顶层格式

批量报告由 `video_sim.reporter.BatchReportData` 写出 JSON、CSV 和 HTML 三种形式。JSON 顶层字段为：

`timestamp`、`video_pairs`、`warnings`、`total_possible_pairs`、`candidate_pairs`、`skipped_by_candidate_screening`、`metrics`、`report_schema_version`、`containment_scoring_version`、`feature_extractor_id`。

当前兼容标识是：

```text
report_schema_version = 2
containment_scoring_version = 5
feature_extractor_id = clip_vision_pooler_v1
```

## 配对记录

每个 `video_pairs` 项包含视频名称/路径、`completed_at`、`a_in_b`、`b_in_a`、`symmetric_similarity`、双向平均相似度、`relation`、帧数和时长、原始相似度统计、`matched_segment_count`、`segments`、`windows`、方向窗口集合、`raw_matches`、`verified_matches`、`alignment_computed` 和 `temporal_evidence`。

`raw_matches` 保留检索得到的原始证据，`verified_matches` 是通过时间对齐、间隔和残差检查后的证据。展示层可以使用原始统计，但包含关系和片段覆盖应以验证后的证据为依据。

CSV 的固定列为：

```text
report_schema_version
containment_scoring_version
feature_extractor_id
completed_at
video_a
video_b
a_in_b
b_in_a
symmetric_similarity
avg_similarity_a_to_b
avg_similarity_b_to_a
relation
total_frames_a
total_frames_b
duration_a
duration_b
raw_similarity_max
raw_similarity_p95
matched_segment_count
verified_matches_a_to_b_total
verified_matches_b_to_a_total
```

## 兼容性规则

报告读取应检查三个兼容标识。`is_current_report_pair` 只接受报告 schema 2 和 scoring 5 的配对；旧版本配对不能静默当作当前算法结果。视频特征缓存另有 schema 5，并绑定源文件大小/修改时间、抽帧参数、预处理配置、模型指纹和 embedding runtime；任一关键身份变化都应重新生成缓存。

向 schema 增加字段时，优先保持旧字段语义不变并提供默认值；改变分数含义时必须递增 scoring 版本，使旧结果进入重算路径。
