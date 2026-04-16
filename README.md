# 保险代理人个人网站

> 专业保险顾问个人展示网站 - MVP 版本

## 🚀 功能特性

- 📱 完全响应式设计（移动端优先）
- 🎨 专业保险行业配色方案
- 🖼️ 头像上传 + AI 智能抠图（Remove.bg API）
- 📝 完整的个人展示页面
- 📞 联系方式表单
- ☁️ Cloudflare Pages 部署

## 🛠️ 技术栈

| 技术 | 说明 |
|------|------|
| HTML5 + CSS3 + JS | 原生前端技术 |
| Tailwind CSS (CDN) | 样式框架 |
| Remove.bg API | AI 抠图 |
| Cloudflare Pages | 静态部署 |

## 📁 项目结构

```
insurances-agent/
├── index.html          # 主页面
└── README.md           # 项目文档
```

## 🔧 配置说明

### Remove.bg API（可选）

1. 注册 [Remove.bg](https://www.remove.bg/) 账号获取 API Key
2. 编辑 `index.html`，找到以下代码并替换：

```javascript
const REMOVE_BG_API_KEY = 'YOUR_REMOVE_BG_API_KEY';
```

> 💡 不配置 API Key 也能正常使用，但头像将没有抠图功能

### 部署到 Cloudflare Pages

1. 将项目推送到 GitHub 仓库
2. 登录 [Cloudflare Dashboard](https://dash.cloudflare.com/)
3. 进入 **Workers & Pages** → **Create application** → **Pages** → **Connect to Git**
4. 选择仓库，配置构建命令（留空）
5. 部署完成，获取 `*.pages.dev` 域名

## 📋 页面模块

- **Hero** - 头像、姓名、职位、一句话介绍
- **关于我** - 个人简介、资质、从业数据
- **服务项目** - 6类保险服务卡片展示
- **为什么选择我** - 4大核心优势
- **客户评价** - 3条真实客户反馈
- **联系方式** - 电话/微信/邮箱 + 咨询表单

## ⚙️ 本地开发

直接在浏览器打开 `index.html` 即可预览

## 📝 待填充信息

- [ ] 姓名
- [ ] 头像照片
- [ ] 联系电话
- [ ] 微信号
- [ ] 邮箱
- [ ] 个人简介内容
- [ ] 客户评价（真实案例）

---

*© 2026 Insurance Agent MVP*
