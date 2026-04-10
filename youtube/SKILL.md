---
name: youtube
description: Ingest YouTube video into wiki. Downloads metadata and Chinese subtitles via yt-dlp with Chrome cookies, cleans VTT transcript, then runs standard wiki ingest. Use when encountering YouTube URLs.
allowed-tools: Bash Read Write Edit Grep Glob
argument-hint: "<youtube-url>"
---

# YouTube 视频 Ingest

将 YouTube 视频的元数据和字幕转写 ingest 到 wiki。

**输入**: $ARGUMENTS (YouTube URL)

## 工具链

- yt-dlp 路径：`/Users/yangqi/Library/Python/3.9/bin/yt-dlp`
- **必须使用 Chrome cookies**：Safari 会被 macOS 权限拒绝
- VTT 清洗脚本：`scripts/clean_vtt.py`

## 获取流程

```bash
YT_DLP=/Users/yangqi/Library/Python/3.9/bin/yt-dlp
URL="$ARGUMENTS"

# 1. 元数据（可与字幕下载并行）
$YT_DLP --cookies-from-browser chrome \
  --print title --print description --print upload_date \
  --print channel --print duration_string "$URL"

# 2. 下载中文字幕（优先手动字幕，回退自动字幕）
#    --write-sub 尝试手动上传的字幕（质量最高）
#    --write-auto-sub 回退到自动生成字幕
#    --sub-lang 优先级：zh-Hans > zh > zh-Hant > en
$YT_DLP --cookies-from-browser chrome \
  --write-sub --write-auto-sub \
  --sub-lang "zh-Hans,zh,zh-Hant,en" \
  --skip-download --sub-format vtt \
  -o "/tmp/yt_sub_%(id)s" "$URL"

# 3. 清洗 VTT -> 纯文本
python3 scripts/clean_vtt.py /tmp/yt_sub_*.vtt /tmp/yt_transcript.txt
```

## 注意事项（踩坑经验）

- **不要用 WebFetch** 抓 YouTube 页面（动态渲染，只拿到 JS 配置）
- **不要用 Safari cookies**（macOS 权限拒绝）
- **不要先跑无 cookie 的 yt-dlp**（会被 bot 检测拦截）
- **不要尝试 json3 格式**获取中文原始字幕（只有 vtt 可用；json3 只在翻译字幕上可用）
- 中文原声视频的原始字幕（`zh`）通常只有 vtt 格式
- `--write-sub` 优先取创作者上传的字幕（更准确），`--write-auto-sub` 取自动生成的
- 两个参数同时写，yt-dlp 会自动优先手动字幕
- `-o` 模板中用 `%(id)s` 避免文件名冲突

## 后续步骤

获取到元数据和转写文本后，按 CLAUDE.md 中的 **Ingest 操作规范** 执行：
1. 分析内容，识别实体、概念、事件
2. 更新或新建 wiki 页面
3. 清洗后的纯文本存入 `raw/` 作为原始文档归档
4. 更新 index.md 和 log.md
