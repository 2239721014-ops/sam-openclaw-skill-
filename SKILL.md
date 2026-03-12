---
name: research-web-publisher
description: 调研报告网页发布工作流。用于将调研内容发布为可在线查看的HTML网页，并推送到GitHub生成国内可访问的镜像链接。触发场景：(1) 用户要求发布调研报告 (2) 需要将HTML部署到线上 (3) 需要生成国内可访问的链接 (4) 完成从内容到网页发布的完整流程
---

# Research Web Publisher

将调研内容发布为网页的完整工作流。

## 适用场景

- 发布调研报告、市场分析、内容创作
- 需要生成国内可访问的HTML链接
- 从原始内容到在线查看的完整流程

## 工作流程

### 1. 收集需求

与用户确认：
- 源文件路径（HTML/markdown/文档）
- 标题和元信息
- 是否需要飞书文档版本
- GitHub仓库信息（已有还是新建）

### 2. 资料处理

- 读取源文件内容
- 如果是HTML，保持原样
- 如果是markdown或其他格式，转换为HTML（可使用模板）
- 确保内容完整，CSS样式内联

### 3. 推送到 GitHub

```bash
cd <repo-path>
git add <file>
git commit -m "Add/update report"
git push
```

如果仓库不存在：
- 提示用户在GitHub创建仓库
- 获取仓库URL
- 配置remote并推送

### 4. 生成国内访问链接

使用 jsDelivr CDN 生成国内可访问链接：

```
https://cdn.jsdelivr.net/gh/<username>/<repo>@main/<filename>
```

或者使用 htmlpreview 预览：

```
https://htmlpreview.github.io/?<jsdelivr-url>
```

### 5. 可选：生成飞书文档

如果需要国内更稳定的访问：
- 使用 feishu_doc 创建飞书文档
- 将HTML内容转换为飞书支持的格式
- 返回飞书文档链接

## 输出格式

完成后向用户返回：
1. GitHub 原始文件链接
2. jsDelivr 国内镜像链接（主要使用）
3. 飞书文档链接（如需要）

## 注意事项

- GitHub token 可能过期，必要时提示用户更新
- jsDelivr 需要仓库公开才能使用
- 飞书文档适合纯内容，复杂CSS效果会丢失
