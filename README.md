# wiki-skills

Claude Code Skills for personal wiki ingestion workflows.

## Skills

| Skill | Trigger | Description |
|-------|---------|-------------|
| `/youtube <url>` | YouTube URL | Download metadata + Chinese subtitles via yt-dlp, clean VTT, ingest to wiki |
| `/epub <path>` | .epub file | Convert EPUB to Markdown via pandoc with image extraction, ingest to wiki |
| `/video <path>` | Local video file | Extract embedded subtitles or transcribe via whisper + Claude correction, ingest to wiki |

## Setup

Symlink this repo to `~/.claude/skills/` so Claude Code can discover the skills:

```bash
# If ~/.claude/skills/ already exists, back it up first
mv ~/.claude/skills ~/.claude/skills.bak

ln -s ~/Documents/wiki-skills ~/.claude/skills
```

## Dependencies

- **youtube**: `yt-dlp`, Chrome browser (for cookies)
- **epub**: `pandoc`
- **video**: `ffmpeg`, `ffprobe`, optionally `whisper` (for videos without embedded subtitles)
