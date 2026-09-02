# 识别逻辑

当前批量识别的主链路是：

```text
扫描与码流校验
  → 检查可复用缓存
  → 动态抽帧与 CLIP 特征提取
  → 候选视频粗筛
  → 每对视频双向帧检索
  → 时间一致性验证与覆盖率
  → 片段聚合和关系判断
  → JSON / CSV / HTML 报告
```

一组视频只提取一次视频级特征，多个配对复用缓存。`duplicate_file` 模式是独立的文件级重复检查，不经过 CLIP、候选粗筛和语义匹配，不能把它的结果与完美匹配模式的分数直接比较。

## 预检与动态抽帧

预检读取视频流信息，检查解码和码流异常。遇到不可恢复的视频时，任务根据容错设置决定隔离、跳过或终止。参与 pHash 和 CLIP 的帧会按配置执行黑边裁剪、竖屏旋转和统一缩放，`resizeMode`、`inputSize` 等预处理参数会进入缓存身份。

`video_sim.frame_sampler.DynamicFrameSampler` 以 pHash 的画面变化为主要信号：第一帧保留，变化明显时保留，长时间静止时按 `max_gap_sec` 强制保留，`frame_step` 控制扫描步长。它既提供返回列表的 `sample`，也提供逐帧回调的 `sample_stream`；生产批处理通过流式管线和有界队列控制峰值内存。

主要参数默认值为：`skip_threshold=0.90`、`max_gap_sec=5.0`、`frame_step=1`。抽帧更密会提高短片段发现机会，同时增加解码、embedding 和索引成本；阈值不代表最终包含关系分数。

## 特征和缓存

`video_sim.embedder.VideoEmbedder` 读取 `CLIPVisionModel.pooler_output`，当前 ViT-B/32 模型实际生成 768 维、L2 归一化的视觉向量；向量内积等价于余弦相似度。当前特征抽取器标识为 `clip_vision_pooler_v1`。

视频缓存默认位于：

```text
<cacheDir>/video_cache/<safe-stem>_<sha1(path)[:12]>/<profile>/frame_features.npz
```

缓存 schema 当前为 5，记录视频路径、大小和修改时间、帧索引/时间戳/pHash/缩略图路径、预处理配置、模型指纹和 embedding runtime。抽帧参数、模型、源文件或运行时发生关键变化时，缓存必须失效。批处理的配对检查点另见 [[任务与报告 Schema|Task-and-Report-Schema]]。

## 候选粗筛

`candidate_selector.select_candidate_pairs` 先建立多尺度实际帧 sketch，再结合 pHash/simhash 辅助索引。默认每视频最多使用 64 个 representatives 和 2048 个索引帧，最多 96 个时间窗口，窗口长度为 30 秒。粗筛阈值为 `match_threshold - 0.16`，并限制在 0.35–0.90。

全局索引使用内积度量的 FAISS：向量数小于 4096 时使用 `IndexFlatIP`，更大时使用 32 邻居的 HNSW。`candidate_limit=0` 或不小于视频数减一时保留全部组合；否则每个视频取不超过 `candidate_limit` 个候选，最后对称合并，避免 A 选中 B 而 B 未选中 A 时丢失配对。

粗筛只负责减少昂贵的两两比较，不能作为最终判断。提升 `candidate_limit` 可以减少漏检风险，但会按候选对数量增加比较时间。

## 双向帧匹配

`matcher.compare_frame_indexes_bidirectional` 对 A→B 和 B→A 分别查询 top-K 帧候选，默认 `match_threshold=0.65`、`top_k=10`。保留的 `FrameMatch` 记录来源/目标视频、帧号、时间戳、相似度以及缩略图路径。

方向性结果通过时间一致性筛选。`temporal_alignment.align_matches` 使用有界轨迹，最多跟踪 64 条轨迹；要求至少 3 个匹配点，默认 offset 容忍度 3 秒；时间斜率限制在 0.65–1.5，残差容忍度 2 秒、目标时间抖动 1 秒。实现保持 O(T) 的活动轨迹状态，排序和轨迹处理的主要复杂度为 O(M log M + M·T)。

覆盖率来自验证后的时间证据，而不是把所有语义相似帧直接计数。方向分别聚合有效帧、匹配片段和窗口，再融合为 `a_in_b`、`b_in_a` 和 `symmetric_similarity`；原始检索结果保留在 `raw_matches`，通过时间对齐的结果保留在 `verified_matches`。

## 关系判断

当前实现使用以下边界（方向性覆盖记为 directional，双向近似分数记为 clip）：

| 关系 | 当前判定要点 |
|---|---|
| `contained` | 时长比例达到 1.35 倍时，包含方向覆盖至少 0.65 |
| `different` 的方向性补充条件 | directional clip 至少 0.85 且差异至少 0.18 时仍视为不同方向证据 |
| `near_duplicate` | 双向覆盖/相似度都至少 0.80 |
| `partial_overlap` | 任一方向达到至少 0.50 |
| `different` | 未满足以上条件 |

实现还使用方向差距 0.18、`match_threshold` 和时长/帧比例等辅助量。上表是当前代码的判定边界；修改阈值时必须同步更新 `CONTAINMENT_SCORING_VERSION` 和兼容性检查。

## 精度、时长和内存边界

- 提高抽帧密度、候选上限或比较 worker 数会增加精度机会，也会增加解码、索引和 CPU/RAM/VRAM 使用。
- 视频级缓存、配对 SQLite 检查点和候选筛选避免重复计算；取消后等待子进程退出，再用同一任务签名恢复。
- 流式抽帧、embedding 批大小和有界队列限制峰值内存；不要把所有视频的原始帧或未压缩图像长期保存在 Python 列表中。
- GPU 主要减少 embedding 时间，候选和时间对齐仍有 CPU 成本；`device=auto` 会按可用环境选择。

典型困难样本包括极短插入、强裁剪/镜像/变速、画中画、重度遮挡、静态片头和同模板内容。长视频只重叠很短片段时，局部证据可能不足以让整体覆盖率越过关系边界；最终报告仍需要结合缩略图和原视频人工复核。
