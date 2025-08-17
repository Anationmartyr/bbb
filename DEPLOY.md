# 部署到GitHub Pages指南

## 前提条件
- 确保已将代码推送到GitHub仓库
- 确保已安装Node.js和pnpm

## 部署步骤

### 1. 构建项目
运行以下命令构建项目，输出将生成到docs目录：
```bash
pnpm build
13:```

### 2. 提交更改
将生成的docs目录提交到main分支：
```bash
git add docs
git commit -m "Add built documentation"
git push origin main
21:```

### 3. 配置GitHub仓库
1. 打开仓库设置(Settings)
2. 导航到"Pages"部分
3. 在"Source"下选择"main"分支
4. 从下拉菜单中选择"/docs"目录
5. 点击"Save"保存设置

### 4. 访问您的网站
通常在几分钟后，您的网站将可通过以下URL访问:
`https://<您的GitHub用户名>.github.io/<仓库名称>/`

## 后续更新
每次需要更新网站时，只需重新运行构建命令并提交更改：
```bash
pnpm build
git add docs
git commit -m "Update documentation"
git push origin main
41:```

## 故障排除
- 如果页面空白，检查浏览器控制台是否有404错误，这通常是资源路径问题
- 确保构建命令正确输出到docs目录
- 检查GitHub Pages设置中的部署状态