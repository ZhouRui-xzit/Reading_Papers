# Papers

这是一个轻量的本地 + Git 文献管理仓库。

核心约定：

- `pdfs/`：本地保存 PDF，不提交到 GitHub。
- `papers/`：每篇文献一个 Markdown，记录题名、作者、DOI、标签、阅读笔记等。
- `papers/index.md`：文献总索引，便于检索和排序。
- `bib/references.bib`：可选 BibTeX 汇总，方便以后接入 LaTeX、Zotero 或 Pandoc。

## 推荐工作流

1. 把 PDF 放进 `pdfs/`，文件名建议使用 `年份-第一作者-短标题.pdf`。
2. 复制 `papers/_template.md` 为新文献笔记，例如 `papers/2024-smith-transformer-review.md`。
3. 在 Markdown 的 front matter 中填入基础信息，并把 `pdf` 指向本地 PDF 路径。
4. 在 `papers/index.md` 中加一行索引。
5. 提交 Markdown、BibTeX 和索引到 GitHub。PDF 默认不会被提交。

## GitHub 同步

第一次连接远程仓库时运行：

```powershell
git remote add origin https://github.com/<你的用户名>/<仓库名>.git
git branch -M main
git push -u origin main
```

之后日常同步：

```powershell
git add README.md papers bib .gitignore
git commit -m "Update paper notes"
git push
```

如果你确实想把 PDF 也同步到 GitHub，建议另开一个私有仓库并使用 Git LFS；但默认方案是不提交 PDF。
