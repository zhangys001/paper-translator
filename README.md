# paper-translator

Claude Code Skill:将英文 PDF 论文自动翻译为图文表并茂的中文 Markdown 文档。

## 作用

- 自动提取 PDF 中的高清图片与结构化数据表
- 学术级中文翻译,LaTeX 公式原样保留
- 图片与 Markdown 表格在中文图注/表注处原位回填
- 输出完整成果:`./translated_paper/README_ZH.md`

## 使用

将 `SKILL.md` 放到 `~/.claude/skills/paper-translator/` 目录,然后在对话中说「翻译这份 PDF 论文」即可自动触发。

依赖:`pymupdf pdfplumber pandas`(运行时自动安装)。
