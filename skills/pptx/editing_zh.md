# 编辑演示文稿 (Editing Presentations)

## 基于模板的工作流

当使用现有的演示文稿作为模板时：

1. **分析现有幻灯片**：
   ```bash
   python scripts/thumbnail.py template.pptx
   python -m markitdown template.pptx
   ```
   查看 `thumbnails.jpg` 以了解布局，查看 markitdown 输出以了解占位符文本。

2. **规划幻灯片映射**：对于每个内容部分，选择一个模板幻灯片。

   ⚠️ **使用多样化的布局** — 单调的演示文稿是一个常见的失败模式。不要默认使用基本的标题 + 项目符号幻灯片。积极寻找：
   - 多列布局（2列，3列）
   - 图片 + 文本组合
   - 带有文本覆盖的全出血图片
   - 引用或标注幻灯片
   - 部分分隔符
   - 统计数据/数字标注
   - 图标网格或图标 + 文本行

   **避免：** 对每张幻灯片重复使用相同的文本密集型布局。

   将内容类型与布局风格匹配（例如，关键点 → 项目符号幻灯片，团队信息 → 多列，推荐语 → 引用幻灯片）。

3. **解包**：`python scripts/office/unpack.py template.pptx unpacked/`

4. **构建演示文稿**（自己动手，不要使用子代理）：
   - 删除不需要的幻灯片（从 `<p:sldIdLst>` 中移除）
   - 复制您想要重用的幻灯片（`add_slide.py`）
   - 在 `<p:sldIdLst>` 中重新排序幻灯片
   - **在第 5 步之前完成所有结构更改**

5. **编辑内容**：更新每个 `slide{N}.xml` 中的文本。
   **如果可用，请在此处使用子代理** — 幻灯片是单独的 XML 文件，因此子代理可以并行编辑。

6. **清理**：`python scripts/clean.py unpacked/`

7. **打包**：`python scripts/office/pack.py unpacked/ output.pptx --original template.pptx`

---

## 脚本

| 脚本 | 用途 |
|--------|---------|
| `unpack.py` | 提取并美化打印 PPTX |
| `add_slide.py` | 复制幻灯片或从布局创建 |
| `clean.py` | 移除孤立文件 |
| `pack.py` | 重新打包并验证 |
| `thumbnail.py` | 创建幻灯片的可视化网格 |

### unpack.py

```bash
python scripts/office/unpack.py input.pptx unpacked/
```

提取 PPTX，美化打印 XML，转义智能引号。

### add_slide.py

```bash
python scripts/add_slide.py unpacked/ slide2.xml      # 复制幻灯片
python scripts/add_slide.py unpacked/ slideLayout2.xml # 从布局创建
```

打印 `<p:sldId>` 以添加到所需位置的 `<p:sldIdLst>`。

### clean.py

```bash
python scripts/clean.py unpacked/
```

移除不在 `<p:sldIdLst>` 中的幻灯片、未引用的媒体、孤立的 rels。

### pack.py

```bash
python scripts/office/pack.py unpacked/ output.pptx --original input.pptx
```

验证、修复、压缩 XML，重新编码智能引号。

### thumbnail.py

```bash
python scripts/thumbnail.py input.pptx [output_prefix] [--cols N]
```

创建带有幻灯片文件名作为标签的 `thumbnails.jpg`。默认 3 列，每网格最多 12 张。

**仅用于模板分析**（选择布局）。对于视觉 QA，使用 `soffice` + `pdftoppm` 创建全分辨率的单个幻灯片图像 — 参见 SKILL.md。

---

## 幻灯片操作

幻灯片顺序在 `ppt/presentation.xml` → `<p:sldIdLst>` 中。

**重新排序**：重新排列 `<p:sldId>` 元素。

**删除**：移除 `<p:sldId>`，然后运行 `clean.py`。

**添加**：使用 `add_slide.py`。切勿手动复制幻灯片文件 — 该脚本处理手动复制会遗漏的注释引用、Content_Types.xml 和关系 ID。

---

## 编辑内容

**子代理：** 如果可用，请在此处使用它们（完成第 4 步之后）。每张幻灯片是一个单独的 XML 文件，因此子代理可以并行编辑。在您给子代理的提示中，包括：
- 要编辑的幻灯片文件路径
- **“使用 Edit 工具进行所有更改”**
- 下面的格式规则和常见陷阱

对于每张幻灯片：
1. 读取幻灯片的 XML
2. 识别**所有**占位符内容 — 文本、图片、图表、图标、标题
3. 将每个占位符替换为最终内容

**使用 Edit 工具，而不是 sed 或 Python 脚本。** Edit 工具强制明确要替换的内容和位置，从而产生更好的可靠性。

### 格式规则

- **加粗所有标题、副标题和行内标签**：在 `<a:rPr>` 上使用 `b="1"`。这包括：
  - 幻灯片标题
  - 幻灯片内的部分标题
  - 行内标签，如（例如：“Status:”，“Description:”）在行首
- **切勿使用 Unicode 项目符号 (•)**：使用带有 `<a:buChar>` 或 `<a:buAutoNum>` 的正确列表格式
- **项目符号一致性**：让项目符号从布局继承。仅指定 `<a:buChar>` 或 `<a:buNone>`。

---

## 常见陷阱

### 模板适应

当源内容的项目少于模板时：
- **完全移除多余元素**（图片、形状、文本框），不要只是清除文本
- 清除文本内容后检查孤立的视觉元素
- 运行视觉 QA 以捕获不匹配的计数

当用不同长度的内容替换文本时：
- **较短的替换**：通常安全
- **较长的替换**：可能会溢出或意外换行
- 文本更改后使用视觉 QA 进行测试
- 考虑截断或拆分内容以适应模板的设计约束

**模板槽位 ≠ 源项目**：如果模板有 4 个团队成员但源只有 3 个用户，删除第 4 个成员的**整个组**（图片 + 文本框），而不仅仅是文本。

### 多项目内容

如果源有多个项目（编号列表、多个部分），为每个项目创建单独的 `<a:p>` 元素 — **切勿连接成一个字符串**。

**❌ 错误** — 所有项目在一个段落中：
```xml
<a:p>
  <a:r><a:rPr .../><a:t>Step 1: Do the first thing. Step 2: Do the second thing.</a:t></a:r>
</a:p>
```

**✅ 正确** — 分隔段落并带有粗体标题：
```xml
<a:p>
  <a:pPr algn="l"><a:lnSpc><a:spcPts val="3919"/></a:lnSpc></a:pPr>
  <a:r><a:rPr lang="en-US" sz="2799" b="1" .../><a:t>Step 1</a:t></a:r>
</a:p>
<a:p>
  <a:pPr algn="l"><a:lnSpc><a:spcPts val="3919"/></a:lnSpc></a:pPr>
  <a:r><a:rPr lang="en-US" sz="2799" .../><a:t>Do the first thing.</a:t></a:r>
</a:p>
<a:p>
  <a:pPr algn="l"><a:lnSpc><a:spcPts val="3919"/></a:lnSpc></a:pPr>
  <a:r><a:rPr lang="en-US" sz="2799" b="1" .../><a:t>Step 2</a:t></a:r>
</a:p>
<!-- 继续模式 -->
```

从原始段落复制 `<a:pPr>` 以保留行距。在标题上使用 `b="1"`。

### 智能引号

由 unpack/pack 自动处理。但 Edit 工具将智能引号转换为 ASCII。

**添加带有引号的新文本时，使用 XML 实体：**

```xml
<a:t>the &#x201C;Agreement&#x201D;</a:t>
```

| 字符 | 名称 | Unicode | XML 实体 |
|-----------|------|---------|------------|
| `“` | 左双引号 | U+201C | `&#x201C;` |
| `”` | 右双引号 | U+201D | `&#x201D;` |
| `‘` | 左单引号 | U+2018 | `&#x2018;` |
| `’` | 右单引号 | U+2019 | `&#x2019;` |

### 其他

- **空白**：在带有前导/尾随空格的 `<a:t>` 上使用 `xml:space="preserve"`
- **XML 解析**：使用 `defusedxml.minidom`，而不是 `xml.etree.ElementTree`（会破坏命名空间）
