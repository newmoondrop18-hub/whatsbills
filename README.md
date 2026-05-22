# 💰 WhatsApp Invoice System

一个为马来西亚 WhatsApp 小商家设计的快速发票生成系统。

## 🎯 功能特性

✅ **快速创建发票** - 30秒生成专业发票
✅ **自动PDF下载** - 一键生成PDF文件
✅ **WhatsApp分享** - 直接通过WhatsApp发送给客户
✅ **本地化支持** - 支持中文、马来语、英文
✅ **移动友好** - 完全支持手机访问

## 🚀 快速开始

### 本地开发

```bash
# 安装依赖
npm install

# 启动开发服务器
npm run dev
```

访问 [http://localhost:3000](http://localhost:3000)

### 生产构建

```bash
npm run build
npm run start
```

## 📦 部署到 Vercel

1. 推送代码到 GitHub
2. 打开 [https://vercel.com](https://vercel.com)
3. 选择 "Import GitHub Repository"
4. 选择 `newmoondrop18-hub/whatsbills`
5. 点击 Deploy

就完成了！你的应用会自动发布到 `https://your-app.vercel.app`

## 📁 项目结构

```
whatsbills/
├── app/
│   ├── page.js          # 主页面
│   ├── layout.js        # 布局
│   └── globals.css      # 全局样式
├── package.json         # 依赖
├── next.config.js       # Next.js配置
└── README.md            # 文档
```

## 🛠️ 技术栈

- **Framework**: Next.js 14
- **Frontend**: React 18
- **PDF生成**: jsPDF + html2canvas
- **部署**: Vercel

## 💡 下一步升级计划

### Level 2 - 商业版本
- [ ] Supabase 数据库集成
- [ ] 保存客户信息
- [ ] 自动 Invoice 编号
- [ ] 发票历史记录
- [ ] DuitNow QR码

### Level 3 - SaaS版本
- [ ] 用户认证系统
- [ ] 订阅支付（Stripe）
- [ ] 自动 WhatsApp API
- [ ] 客户管理系统
- [ ] 分析报表

### Level 4 - 全功能平台
- [ ] AI 自动回复
- [ ] 报价单功能
- [ ] 自动提醒系统
- [ ] 库存管理
- [ ] 多商家代理系统

## 🎯 目标用户

- 微商
- TikTok seller
- 美容师
- 蛋糕店
- 装修工人
- 自由职业者
- 小贩
- 摄影师

## 📱 市场参考

相似产品：
- [NakResit](https://www.nakresit.com/zh)
- [eBil](https://ebil.my/home)
- [MyInvois.me](https://myinvois.me/)

## 💰 定价模式

### Free Plan
- 每月20张发票
- 基础功能
- WhatsApp分享

### Pro Plan (RM19/月)
- Unlimited 发票
- PDF品牌定制
- e-Invoice 支持
- 自动提醒
- 优先支持

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

## 📝 许可证

MIT License

---

**建议**：现在就推送这个到 Vercel，30分钟内你就能有一个可用的发票系统！🚀
