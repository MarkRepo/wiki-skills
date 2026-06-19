# 图片型PDF OCR Ingest

将图片型PDF（无文字层）通过OCR提取文字后 ingest 到 wiki。

**触发条件**：遇到图片型PDF（pdftotext提取为空，或pdfinfo显示Creator含"Image Conversion"）

**输入**：本地PDF路径或目录

## 依赖检查

```bash
which pdftotext pdftoppm pdfinfo tesseract sips || echo "缺少依赖"
# 安装: brew install poppler tesseract tesseract-lang
# sips 是 macOS 自带工具
```

## 处理流程

### Step 1: 判断PDF类型

```bash
# 检查是否有文字层
pdftotext "$PDF" - | wc -c
# > 50字节 → 文字型PDF，直接用 pdftotext
# ≤ 50字节 → 图片型PDF，走OCR管线

# 也可看元数据确认
pdfinfo "$PDF" | grep "Creator\|Producer"
# "Image Conversion Plug-in" → 图片型
```

### Step 2A: 文字型PDF（直接提取）

```bash
pdftotext -layout "$PDF" /tmp/output.txt
```

### Step 2B: 图片型PDF（OCR管线）

```bash
PDF="path/to/file.pdf"
TMP=$(mktemp -d)
BASENAME=$(basename "$PDF" .pdf)

# 1. PDF → PPM图片（150dpi，中文够用）
pdftoppm -r 150 "$PDF" "$TMP/page"

# 2. PPM → TIFF（macOS tesseract偏好TIFF）
for ppm in "$TMP"/page-*.ppm; do
    page=$(basename "$ppm" .ppm | sed 's/page-//')
    sips -s format tiff "$ppm" --out "$TMP/page-${page}.tiff" &>/dev/null
done

# 3. Tesseract OCR（中英双语，psm 3=自动分析）
for tiff in "$TMP"/page-*.tiff; do
    page=$(basename "$tiff" .tiff | sed 's/page-//')
    tesseract "$tiff" "$TMP/page-${page}" -l chi_sim+eng --psm 3 \
        -c preserve_interword_spaces=1 2>/dev/null
done

# 4. 合并多页
cat "$TMP"/page-*.txt > /tmp/ocr_output.txt
rm -rf "$TMP"
```

### Step 3: 保存图表页面（可选）

图表/数据图无法用文字还原，保存原始页面图片供wiki引用：

```bash
ASSETS_DIR="raw/assets/$BOOK_NAME"
mkdir -p "$ASSETS_DIR"
# 输出JPG，120dpi（存档用，不需要太高分辨率）
pdftoppm -r 120 -jpeg "$PDF" "$ASSETS_DIR/$(basename "$PDF" .pdf)"
# 生成的图片路径：raw/assets/书名/文件名-1.jpg, -2.jpg ...
# wiki引用：![图表描述](raw/assets/书名/文件名-1.jpg)
```

### Step 4: 标准 wiki ingest

拿到 `/tmp/ocr_output.txt` 后，按 CLAUDE.md 的 **Ingest 操作规范** 执行：

1. OCR文本保存到 `raw/` 对应子目录，frontmatter 标注：
   ```yaml
   transcription_method: tesseract-ocr
   ocr_lang: chi_sim+eng
   quality: B  # OCR可能有识别错误，尤其是数字和专有名词
   ```
2. 识别并记录无法OCR的图表，在wiki页面中用图片引用代替
3. 按正常ingest流程更新wiki页面

## 批量处理

使用项目内的脚本一键批量OCR整个目录：

```bash
cd /Users/yangqi/Documents/personal-wiki
bash scripts/pdf_ocr.sh <目录或PDF路径> [输出目录]

# 示例：批量处理某课程目录
bash scripts/pdf_ocr.sh raw/大类资产框架手册·付鹏\ \ 大师课/
```

脚本特性：
- 自动识别文字型/图片型PDF（分别走不同路径）
- `.txt` 输出文件与PDF同目录
- 已处理的文件自动跳过（幂等）
- 保持目录结构

## OCR质量注意事项

| 内容类型 | OCR质量 | 处理建议 |
|---------|---------|---------|
| 印刷体中文正文 | ★★★★☆ | 直接使用，偶有错字 |
| 数字、百分比 | ★★★☆☆ | 写入wiki时注明"OCR，待核实" |
| 专有名词（公司、指数）| ★★★☆☆ | Claude纠错时重点检查 |
| 图表内文字（坐标轴）| ★★☆☆☆ | 存图片引用，不依赖OCR |
| 手写体/艺术字 | ★☆☆☆☆ | 保存图片，人工补充 |

## 踩坑记录

- **tesseract在macOS上不认 PPM/PNG 路径**：必须先用 `sips` 转为 TIFF，且用 `realpath` 传绝对路径
- **`/tmp` 是 symlink**：tesseract 需要 `/private/tmp` 真实路径，用 `$(realpath ...)` 或直接写 `/private/tmp`
- **pdftotext 对图片PDF输出空白**：正常现象，不是命令错误
- **大类资产课程PDF**：华尔街见闻课程PDF均为图片型（Creator: Adobe Acrobat Image Conversion Plug-in），需走OCR管线
