# my-docs

《开源软件开发》课程实验项目：使用 MkDocs 编写技术文档，并通过 GitHub Actions 自动构建、部署到 GitHub Pages。

## 目录结构

```text
my-docs/
├── docs/
│   ├── index.md
│   ├── about.md
│   ├── guide.md
│   └── api.md
├── .github/
│   └── workflows/
│       └── deploy.yml
├── mkdocs.yml
└── README.md
```

## 本地预览

```bash
python -m mkdocs serve
```

## 自动部署流程

推送 docs 目录或 mkdocs.yml 到 main 分支后，GitHub Actions 安装 MkDocs 并执行 mkdocs build，将 site 目录部署到 gh-pages 分支。

## 网站地址

https://hanxing233.github.io/my-docs/

## 作者

- 班级：24计科1班
- 姓名：杨彬鑫
- 学号：202403050106
