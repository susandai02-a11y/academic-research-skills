# academic-research-skills

> 将文献资料转化为结构化清单、空白分析与论文大纲，支持批量处理与置信度标注。

一个面向学术研究的 Agent Skill（AI 技能），可把非结构化的文献文本解析为结构化研究卡片，自动完成主题聚类、研究空白分析，并生成论文大纲。支持 Markdown / JSON / CSV 三种输出格式、批量处理、多编码容错与 `dry-run` 预览。

## 功能特性

- **文献结构化**：从纯文本中解析标题、作者、年份、关键词、摘要、结论、局限等字段，生成 `ResearchCard`。
- **置信度标注**：基于字段完整度自动计算 0–1 置信度，低置信度条目会标记「请人工复核」。
- **主题聚类**：基于关键词重叠对文献进行主题归类。
- **研究空白分析**：从主题覆盖度、方法多样性、时间分布、理论深度四个维度给出提示。
- **论文大纲生成**：根据聚类结果自动生成标准论文结构大纲。
- **批量处理**：一次处理目录下全部 `.txt` 文献文件。
- **格式输出**：Markdown / JSON / CSV。
- **多编码容错**：UTF-8 → GBK → GB18030 依次回退，兼容中文文献常见编码。
- **dry-run 预览**：只预览将要写入的内容，不落盘。

## 目录结构

```
.
├── SKILL.md            # 技能元数据（frontmatter）
├── config.json         # 技能配置
├── run.py              # CLI 入口，转发至 scripts/main.py
├── selftest.py         # 自检脚本（8 项断言）
└── scripts/
    └── main.py         # 核心实现
```

## 安装

在 WorkBuddy 中，可通过 GitHub 技能安装助手安装本技能：

1. 让助手从 GitHub 安装 `academic-research-skills`。
2. 或直接克隆本仓库，并将技能目录复制到 WorkBuddy 的技能目录（默认 `~/.workbuddy/skills/`）：

```bash
git clone https://github.com/<owner>/academic-research-skills.git
cp -r academic-research-skills ~/.workbuddy/skills/
```

## 使用

命令行入口为 `run.py`，通用形式：

```bash
python run.py process -i <输入> -o <输出> [选项]
```

参数说明：

| 参数 | 说明 |
| --- | --- |
| `-i, --input` | 输入文件或目录 |
| `-o, --output` | 输出文件或目录 |
| `--format` | 输出格式：`markdown`（默认）/ `json` / `csv` |
| `--gap-analysis` | 执行研究空白分析 |
| `--outline` | 生成论文大纲 |
| `--batch` | 批量处理目录（输入需为目录） |
| `--dry-run` | 预览模式，不写盘 |
| `--verbose` | 输出详细日志 |
| `--selftest` | 运行内置自测 |

### 示例

单文件处理（Markdown 输出）：

```bash
python run.py process -i input.txt -o output.md
```

带空白分析与论文大纲：

```bash
python run.py process -i input.txt -o output.md --gap-analysis --outline
```

批量处理整个目录，输出 JSON：

```bash
python run.py process -i ./papers/ -o ./output/ --batch --format json
```

仅预览、不写盘：

```bash
python run.py process -i input.txt -o output.md --dry-run
```

运行自测：

```bash
python run.py --selftest
```

### 输入格式

纯文本，每篇文献之间用空行分隔，字段支持中英文冒号：

```
标题：深度学习在医疗影像诊断中的应用
作者：张三；李四
年份：2023
关键词：深度学习；医疗影像；CNN
摘要：本文综述了深度学习在医疗影像诊断中的最新进展。
结论：深度学习在影像诊断中表现出高准确率。
局限：样本量有限。
```

## 自检

```bash
python selftest.py
```

## 错误码

运行时错误使用 `E001`–`E012` 错误码，涵盖输入无效、格式不支持、批量部分失败、网络失败等场景。

## License

[MIT](LICENSE)
