# PDF 解析工具的场景选择

很多人抱怨本地知识库回答财报和论文总张冠李戴，其实 80% 的锅不在大模型，而在第一步 PDF 提取就把双栏文字拼乱了、把跨页表格压成了一坨乱码。实测 2026 年主流开源解析方案，按场景选直接避坑。

## 1. 复杂中文财报、扫描件、嵌套表格：MinerU / PaddleOCR 生态

中文排版、印章干扰、合并单元格是纯英文解析器的噩梦。MinerU 对中文双栏、公式和跨页表格的版面还原最稳，缺点是需要一点显卡算力，纯 CPU 跑大文档会偏慢。

## 2. 英文学术论文、数学公式、轻量化部署：Marker / Docling

IBM 开源的 Docling 和社区高星的 Marker 对英文论文、LaTeX 公式和标准表格支持极好，输出 Markdown 结构干净，且 Docling 对 Office 全家桶（docx/pptx/pdf）统一兼容，接进工程流水线非常顺手。

## 3. 极速纯文本 PDF（无扫描、单栏文档）：PyMuPDF（fitz）

如果确定文档本身就是电子版纯文字，别动用重型视觉模型杀鸡用牛刀，PyMuPDF 几毫秒就能抽完一本书，CPU 占用几乎为零。

## 省心原则

先用脚本判断 PDF 是电子版还是扫描件，电子单栏走 PyMuPDF，复杂双栏表格再上 MinerU 或 Docling，速度和准确率两头全占。

## 内容核验

- “80% 的锅”没有给出可核验的统计来源。双栏阅读顺序和跨页表格确实可能影响解析结果，但不能据此确定错误归因比例。
- “MinerU 最稳”以及 Marker、Docling 的效果评价需要结合具体文档、版本、配置和基准测试判断。MinerU 支持复杂版面及跨页表格处理，CPU 和 GPU 均可运行。[MinerU 项目](https://github.com/opendatalab/MinerU)
- Docling 支持 PDF、DOCX 和 PPTX 等格式，PDF 并非 Office 文件格式。[Docling 支持的格式](https://docling-project.github.io/docling/usage/supported_formats/)
- PyMuPDF 的实际耗时和 CPU 消耗取决于文档与硬件，不能保证几毫秒抽完整本书或 CPU 占用几乎为零。直接提取也不一定保留正确的阅读顺序。[PyMuPDF 文本提取说明](https://pymupdf.readthedocs.io/en/latest/recipes-text.html)
- 部分 PDF 混合了文字层和扫描图片，判断时宜逐页检查。复杂表格和关键数字应对照原文核验。
