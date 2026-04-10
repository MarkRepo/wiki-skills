---
name: epub
description: Ingest EPUB books into wiki. Converts EPUB to Markdown via pandoc, then runs standard wiki ingest. Use when encountering .epub files.
allowed-tools: Bash Read Write Edit Grep Glob
argument-hint: "<path-to-epub>"
---

# EPUB 书籍 Ingest

将 EPUB 格式的电子书转换并 ingest 到 wiki。

**输入**: $ARGUMENTS (EPUB 文件路径)

## 转换流程

```bash
# 1. 从文件名提取书名（去掉路径、扩展名和出版信息）
BOOK_NAME="..."  # 例: 投资最重要的事

# 2. 使用 pandoc 转换，同时提取图片
pandoc "$ARGUMENTS" \
  --extract-media=raw/assets/"$BOOK_NAME" \
  -t markdown \
  -o raw/"${BOOK_NAME}_converted.md"

# 3. 修正图片路径：pandoc 输出的路径相对于项目根，需改为相对于 raw/
sed -i '' "s|raw/assets/${BOOK_NAME}/|assets/${BOOK_NAME}/|g" raw/"${BOOK_NAME}_converted.md"
```

**注意**：
- 不要尝试直接读取 `.epub` 文件，必须先用 pandoc 转换
- `--extract-media` 必须指定，否则图片引用会变成断链
- 图片统一落在 `raw/assets/书名/` 下，markdown 中以 `assets/书名/xxx.jpg` 引用
- sed 修正是必要的：pandoc 的 `--extract-media` 路径相对于执行目录（项目根），而 markdown 文件在 `raw/` 下

## 后续步骤

转换为 Markdown 后，按 CLAUDE.md 中的 **Ingest 操作规范** 执行：
1. 读取转换后的 markdown，分析内容，识别实体、概念、事件
2. 更新或新建 wiki 页面
3. 将原始 `.epub` 移至 `raw/`（转换后的 `.md` 已在 `raw/` 中）
4. 更新 index.md 和 log.md
5. 确保 inbox 清空
