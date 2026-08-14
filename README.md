# EHS 法规智能对比工具

纯静态网页版，无需后端服务器，部署到 GitHub Pages 即可通过链接跨设备使用。

## 部署步骤

### 1. 创建 GitHub 仓库

- 登录 GitHub，点击 New repository
- 仓库名随意，例如 `ehs-compare`
- 选择 Public（免费账户 Pages 需要 Public）
- 点击 Create repository

### 2. 上传文件

将本文件夹内所有文件上传到仓库根目录：

```
ehs-compare/
├── index.html      ← 主页面（含全部逻辑）
├── .nojekyll       ← 阻止 GitHub Jekyll 处理
└── README.md       ← 说明文档
```

上传方式（任选其一）：
- **网页上传**：仓库页面点 Add file → Upload files → 拖入文件 → Commit
- **Git 命令**：
  ```bash
  git clone https://github.com/你的用户名/ehs-compare.git
  # 把文件复制进去
  cd ehs-compare
  git add .
  git commit -m "EHS法规对比工具"
  git push origin main
  ```

### 3. 开启 GitHub Pages

- 进入仓库 → Settings → Pages
- Source 选择 Deploy from a branch
- Branch 选择 `main`，文件夹选 `/ (root)`
- 点击 Save

等待 1-2 分钟后，访问：

```
https://你的用户名.github.io/ehs-compare/
```

手机、平板、电脑均可通过此链接使用。

## 使用说明

1. 打开页面，展开设置面板
2. 选择 AI 提供商（自动填充 API 地址和模型名）
3. 填入对应平台的 API Key
4. 左侧上传旧规程，右侧上传新法规（PDF/DOCX）
5. 点击"开始对比"，等待 AI 分析
6. 结果表格中可编辑、增删行
7. 点击"导出 Excel"下载结果

## 安全说明

- API Key 存储在浏览器 localStorage 中，不会上传到任何服务器
- 每个使用者在自己设备上输入自己的 API Key
- 页面不收集、不存储任何文档内容，关闭浏览器即清除

## CORS 兼容性

本工具从浏览器直接调用 AI API，要求 API 提供商支持 CORS。以下已确认支持浏览器端调用：

| 提供商 | CORS 支持 |
|-------|----------|
| OpenAI | 支持 |
| 智谱 AI | 支持 |
| DeepSeek | 支持 |
| 通义千问 | 支持 |
| Moonshot | 支持 |
| SiliconFlow | 支持 |

如遇到 CORS 错误，请更换支持的提供商，或使用本地部署版（Flask 后端版本无此限制）。

## 本地使用（无需部署）

直接双击 `index.html` 即可在浏览器中使用，功能完全相同。
