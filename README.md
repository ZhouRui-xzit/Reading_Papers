# Papers

这是一个轻量的本地 + Git 文献索引仓库。

核心约定：

- `pdfs/`：本地保存 PDF，不提交到 GitHub。
- `papers/index.md`：维护全部文献的索引信息。
- `bib/references.bib`：可选 BibTeX 汇总，方便以后接入 LaTeX、Zotero 或 Pandoc。

暂时只做索引管理，不记录阅读状态，也不维护每篇文献的详细笔记。

## 推荐工作流

1. 把 PDF 放进 `pdfs/`，文件名建议使用 `年份-第一作者-短标题.pdf`。
2. 在 `papers/index.md` 里新增一行，填写标题、作者、年份、DOI、链接和本地 PDF 路径。
3. 如需写 BibTeX，再把条目补到 `bib/references.bib`。
4. 提交索引和 BibTeX 到 GitHub。PDF 默认不会被提交。

## 索引字段

`papers/index.md` 当前使用这些字段：

- 年份
- 标题
- 作者
- 期刊/会议
- DOI
- 标签
- PDF
- 链接

## GitHub 同步

第一次连接远程仓库时运行：

```powershell
git remote add origin https://github.com/<你的用户名>/<仓库名>.git
git branch -M main
git push -u origin main
```

之后日常同步：

```powershell
git add README.md papers/index.md bib/references.bib .gitignore
git commit -m "Update paper index"
git push
```

如果你确实想把 PDF 也同步到 GitHub，建议另开一个私有仓库并使用 Git LFS；但默认方案是不提交 PDF。
