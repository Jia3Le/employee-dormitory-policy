# 员工宿舍行为规范

本项目包含员工宿舍行为规范的演示文稿，使用 [Marp](https://marp.app/) Markdown 格式编写，可导出为 PPT、PDF 或 HTML。

## 文件说明

- `slides.md` — Marp 格式的演示文稿源文件（共 3 页：封面、总则页、细则页）

## 如何使用

### 方式一：VS Code + Marp 插件（推荐）
1. 安装 VS Code 扩展 **Marp for VS Code**
2. 打开 `slides.md`
3. 点击右上角预览按钮查看效果
4. 按 `Ctrl+Shift+P` → `Marp: Export Slide Deck` 导出为 PPTX/PDF

### 方式二：命令行
```bash
# 安装 Marp CLI
npm install -g @marp-team/marp-cli

# 导出为 PPTX
marp slides.md --pptx

# 导出为 PDF
marp slides.md --pdf
```

## 内容概览

| 页码 | 内容 |
|------|------|
| 1 | 封面：员工宿舍行为规范 |
| 2 | 总则：遵纪守法、爱护公物、文明礼貌、保持卫生 |
| 3 | 具体管理规定：安全、作息访客、卫生设施、违规处理 |
