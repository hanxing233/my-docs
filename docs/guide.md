# 使用指南

1. 使用 Markdown 编写文档内容
2. 将代码推送到 GitHub 的 main 分支
3. GitHub Actions 自动安装 MkDocs 并构建静态文件
4. 构建结果自动部署到 gh-pages 分支
5. 通过 GitHub Pages 访问部署后的网站

## 本地预览命令

```bash
python -m mkdocs serve
```

执行后打开 http://127.0.0.1:8000 即可预览站点效果。

## 本地构建命令

```bash
python -m mkdocs build
```

构建结果生成在项目根目录的 site 文件夹中，该目录中的文件就是部署到 gh-pages 分支的内容。

## 触发条件

工作流只在 main 分支推送且 docs 目录、mkdocs.yml 或工作流文件发生变化时运行。

## 个人信息

- 班级：24计科1班
- 姓名：杨彬鑫
- 学号：202403050106
