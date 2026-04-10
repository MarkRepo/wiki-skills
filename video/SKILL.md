---
name: video
description: Ingest local video into wiki. Extracts embedded subtitles (preferred) or transcribes via whisper + Claude correction. Use when encountering local video files (.mp4, .mkv, .mov, etc.).
allowed-tools: Bash Read Write Edit Grep Glob
argument-hint: "<path-to-video>"
---

# 本地视频 Ingest

将本地视频文件的内容 ingest 到 wiki。优先提取内嵌字幕（准确率~100%），无字幕时走 whisper + Claude 纠错管线。

**输入**: $ARGUMENTS (本地视频文件路径)

## 依赖检查

首次使用前检查依赖，缺少时提示用户安装：

```bash
# 必须安装（字幕提取 + 音频提取）
which ffmpeg && which ffprobe || echo "需安装: brew install ffmpeg"

# 仅无字幕时需要
which whisper || echo "whisper 未安装（仅无内嵌字幕时需要）: pip install openai-whisper"
```

## 处理流程

### Step 1: 检测内嵌字幕

```bash
VIDEO_PATH="$ARGUMENTS"

# 检测是否有字幕轨道
ffprobe -v error -select_streams s \
  -show_entries stream=index,codec_name:stream_tags=language,title \
  -of csv=p=0 "$VIDEO_PATH"
```

如果输出非空，视频有内嵌字幕 → 走**路径A**；否则 → 走**路径B**。

### 路径 A: 提取内嵌字幕（优先）

```bash
# 提取第一条字幕轨为 SRT
ffmpeg -y -i "$VIDEO_PATH" -map 0:s:0 -c:s srt /tmp/video_sub.srt
```

如果有多条字幕轨，优先选择中文（`language=chi/zho/zh`），其次英文。

**SRT 清洗**：SRT 格式简单，直接用文本处理：

```bash
# 去掉序号行、时间戳行、空行，保留纯文本
sed '/^[0-9]*$/d; /-->/d; /^$/d' /tmp/video_sub.srt > /tmp/video_transcript.txt
```

→ 输出 `/tmp/video_transcript.txt`，进入 Step 2。

### 路径 B: Whisper 转录 + Claude 纠错（无字幕时）

```bash
# 1. 提取音频（16kHz 单声道 WAV，whisper 最佳输入格式）
ffmpeg -y -i "$VIDEO_PATH" -vn -acodec pcm_s16le -ar 16000 -ac 1 /tmp/video_audio.wav

# 2. whisper 转录（medium 模型，中文推荐）
whisper /tmp/video_audio.wav --model medium --language zh \
  --output_dir /tmp --output_format txt
```

→ whisper 输出 `/tmp/video_audio.txt`

**3. Claude 纠错**（读取 whisper 粗转录后，由你自行执行以下纠错）：

读取 `/tmp/video_audio.txt`，对内容进行以下清洗：

1. **修复数字**：结合上下文判断正确数值（"31万亿" → "3.1万亿"）
2. **修复专有名词**：公司名、人名、股票代码、产品名（"寒武级" → "寒武纪"、"in video" → "NVIDIA"）
3. **修复中英混杂**：投研术语还原（"ebitda" → "EBITDA"、"pe" → "PE"）
4. **断句分段**：按话题/段落合理分段
5. **去重**：whisper 偶尔会重复输出同一句话

将纠错后的文本写入 `/tmp/video_transcript.txt`，进入 Step 2。

**注意**：不要改变原意，不要添加原文没有的内容。只做修正，不做改写。

### Step 2: 获取视频元数据

```bash
# 提取视频基本信息
ffprobe -v error -show_entries format=duration:format_tags=title,artist,creation_time \
  -of default=noprint_wrappers=1 "$VIDEO_PATH"
```

同时从文件名推断标题（如果 metadata 中没有 title）。

### Step 3: 标准 wiki ingest

拿到 `/tmp/video_transcript.txt` 后，按 CLAUDE.md 中的 **Ingest 操作规范** 执行：

1. 将转录文本存入 `raw/`（对应子目录），frontmatter 包含：
   - source、date、type（视频转录）
   - transcription_method: `embedded_subtitle` 或 `whisper_medium+claude`
   - quality 评分（参照下方评分指南）
2. 分析内容，识别实体
3. 更新或新建 wiki 页面
4. 更新 Level 3 页面（tracker/calendar/contradictions）
5. 更新 index.md 和 log.md

## 数据源质量评分指南

### 路径 A（内嵌字幕）

字幕准确率接近 100%，评分主要取决于视频内容来源：

| 视频来源 | 独立性 | 专业性 | 可验证性 | 时效性 | 典型等级 |
|---|---|---|---|---|---|
| 官方财报电话会录播 | 4 | 5 | 4 | 3 | A |
| 机构投研直播/路演 | 2 | 4 | 3 | 4 | B |
| 财经自媒体 | 2 | 2-3 | 2 | 4 | B-/C |

### 路径 B（whisper + Claude 纠错）

可验证性相比路径 A 降一档（转录非原文，可能有残余错误）：

| 视频来源 | 独立性 | 专业性 | 可验证性 | 时效性 | 典型等级 |
|---|---|---|---|---|---|
| 官方财报电话会 | 4 | 5 | 3 | 3 | B+ |
| 机构投研直播 | 2 | 4 | 2 | 4 | B |
| 财经自媒体 | 2 | 2-3 | 1 | 4 | C |

## 注意事项

- **优先字幕**：即使 whisper 已安装，有内嵌字幕也应优先提取字幕（更快更准）
- **大文件音频提取**：1小时视频的 WAV 音频约 100-200MB，确保 /tmp 有足够空间
- **whisper 首次运行**：会自动下载模型（medium ~1.5GB），首次需等待
- **长视频**：超过 1 小时的视频，whisper 处理时间可能很长（>30min），考虑提示用户
- **SRT 字幕可能有多语言**：优先中文轨，其次英文轨
