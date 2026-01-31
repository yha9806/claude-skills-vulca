# Overleaf Upload Command

使用Playwright MCP自动上传文件到Overleaf并验证编译结果。

## 参数

- `$ARGUMENTS`: 文件路径或操作类型
  - 单个文件: `/overleaf-upload f2_calibration_reliability.pdf`
  - 多个文件: `/overleaf-upload f2_calibration.pdf main.tex`
  - 预设: `/overleaf-upload figures` (上传所有figures目录的PDF)
  - 预设: `/overleaf-upload latex` (上传所有.tex文件)
  - 状态检查: `/overleaf-upload status` (只打开Overleaf查看状态)

## 配置

```yaml
PROJECT_URL: https://www.overleaf.com/project/692b54c117b64e16d316c502
PROJECT_FOLDER: paper1_framework

# 文件搜索路径
SEARCH_PATHS:
  - /mnt/i/VULCA 2.0/VULCA2.0_Project/experiments/results/figures
  - /mnt/i/VULCA 2.0/VULCA2.0_Project/paper_writing/overleaf_upload/paper1_framework
  - /mnt/i/VULCA 2.0/VULCA2.0_Project/paper_writing/papers/shared_figures
```

## 工作流程

### Step 1: 解析参数确定要上传的文件

根据 `$ARGUMENTS` 确定文件列表:

**如果是文件名** (如 `f2_calibration.pdf`):
1. 在 SEARCH_PATHS 中搜索文件
2. 使用找到的第一个匹配

**如果是 "figures"**:
```bash
ls "/mnt/i/VULCA 2.0/VULCA2.0_Project/experiments/results/figures/"*.pdf
```

**如果是 "latex"**:
```bash
ls "/mnt/i/VULCA 2.0/VULCA2.0_Project/paper_writing/overleaf_upload/paper1_framework/"*.tex
```

### Step 2: 导航到Overleaf项目

使用Playwright MCP:
```
mcp__playwright__browser_navigate
url: https://www.overleaf.com/project/692b54c117b64e16d316c502
```

等待页面加载完成后取snapshot确认状态。

### Step 3: 上传每个文件

对于每个要上传的文件，执行:

1. **点击Upload按钮**
   ```
   mcp__playwright__browser_click
   element: "Upload button in file tree toolbar"
   ref: 查找带有 "upload" 图标的按钮
   ```

2. **上传文件**
   ```
   mcp__playwright__browser_file_upload
   paths: ["/absolute/path/to/file"]
   ```

3. **处理覆盖对话框** (如果文件已存在)
   ```
   mcp__playwright__browser_snapshot
   # 检查是否有 "Overwrite" 按钮

   mcp__playwright__browser_click
   element: "Overwrite button"
   ```

4. **记录上传结果**

### Step 4: 编译并验证

1. **点击Recompile**
   ```
   mcp__playwright__browser_click
   element: "Recompile button"
   ref: PDF工具栏中的Recompile按钮
   ```

2. **等待编译完成** (约5-10秒)
   ```
   mcp__playwright__browser_wait_for
   time: 5
   ```

3. **检查日志**
   ```
   mcp__playwright__browser_click
   element: "View logs button"
   ```

4. **验证结果**
   - Errors = 0: 继续
   - Errors > 0: 报告错误并提供修复建议
   - 检查与上传文件相关的overfull/underfull警告

### Step 5: 生成报告

输出上传报告:

```markdown
## Overleaf Upload Complete

### 上传文件
| 文件 | 状态 | 来源 |
|------|------|------|
| f2_calibration.pdf | ✅ 已覆盖 | results/figures/ |
| main.tex | ✅ 已覆盖 | overleaf_upload/ |

### 编译结果
- 状态: ✅ 成功
- Errors: 0
- Warnings: 1 (无关)

### 验证
- PDF正确渲染
- 无新的排版警告
```

## 常见问题处理

### 登录问题
如果未登录，会跳转到登录页面。此时:
1. 提示用户手动登录
2. 登录后重新运行命令

### 上传失败
1. 检查文件路径是否正确
2. 检查文件大小是否超限 (通常50MB)
3. 尝试刷新页面后重试

### 编译错误
1. 查看错误详情
2. 定位到具体行号
3. 提供修复建议

## 示例

```bash
# 上传单个图表
/overleaf-upload f2_calibration_reliability.pdf

# 上传多个文件
/overleaf-upload f2_calibration.pdf f3_case_study.pdf main.tex

# 上传所有图表
/overleaf-upload figures

# 只检查项目状态
/overleaf-upload status
```

## 注意事项

1. 确保Playwright MCP浏览器已启动
2. 首次使用可能需要手动登录Overleaf
3. 大文件上传可能需要更长等待时间
4. 编译超时时可增加等待时间

## 关联技能

- `paper-audit.md`: 论文数据审计
- `semantic-consistency-validator.md`: 语义一致性验证
