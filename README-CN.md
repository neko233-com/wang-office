# wang-office

[English](README.md) | 简体中文

纯 Wang 的 OOXML 极简读写库，覆盖 DOCX/XLSX/PPTX，依赖 `wang-archive`。

## 能力
- `Docx(text)` / `DocxText(hex)`
- `Xlsx(tsv)` / `XlsxTsv(hex)` / `XlsxFormulas(hex)`
- 工作簿对象模型：`ParseWorkbook(hex)` -> `Workbook`（`Sheets: List<Sheet>`、`SharedStrings`），`CellAt(wb, sheet, ref)` -> `Cell`（`Ref`、`Row`、`Col`、`Kind`、`Value`、`Formula`、`Style`），支持共享字符串、内联字符串、数值/布尔/错误单元格与样式索引。
- 公式求值：`EvaluateCell(wb, sheet, ref)`、`EvaluateFormula(wb, sheet, formula)`、`XlsxEvaluated(hex)`；支持单元格引用、跨表引用、区域、算术/比较/连接运算符，以及 `SUM`/`AVERAGE`/`MIN`/`MAX`/`COUNT`/`COUNTA`/`IF`/`ABS`/`ROUND`/`LEN`/`UPPER`/`LOWER`/`CONCAT`/`AND`/`OR`/`NOT`，产生 `#DIV/0!`、`#REF!`、`#CIRC!`、`#VALUE!`、`#NAME?` 等错误值。
- `Pptx(slides)` / `PptxText(hex, slideCount)`
- `MediaNames(hex)` / `ExtractMedia(hex, partName)`：枚举并提取 `word/media`、`xl/media`、`ppt/media` 内嵌二进制部件。
- `EscapeXml` / `UnescapeXml`、`StrToHex` / `HexToStr`、`IntStr`

边界：支持 UTF-8 OOXML 文本提取、工作簿/工作表/单元格模型、公式求值、公式源码提取与媒体原始字节提取。`ExtractMedia` 只返回媒体原始字节，不负责图片/音视频解码。生成侧使用 DEFLATE 压缩 ZIP parts，读取侧通过 `wang-archive` 支持 stored、DEFLATE、ZIP64 与加密 ZIP。图表/数据透视表/绘图渲染、样式修改及完整写侧对象模型尚未实现。

## 测试
```bash
wang test tests/Office.test.wang
wang test --native tests/Office.test.wang
```

## 资源

- `src/resources/manifest.json`、`template.txt`；`src/Resources.wang`：`ManifestJson`、`ValidateManifest`、`ValidateTextResource(text)`
- `tests/resources/sample.txt`（UTF-8 中文）、`sample.tsv`、`sample-slides.txt` 通过 `io.read_all` 加载，由 `tests/Resources.test.wang` 校验
