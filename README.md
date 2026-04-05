# AI生态社区

## 项目简介

AI生态社区是一个基于前后端分离架构的博客系统，支持文章发布、评论、标签分类等功能。

## 技术栈

### 后端
- Python Flask
- Flask-SQLAlchemy
- PyMySQL
- JWT 认证
- Flask-CORS

### 前端
- Vue 3
- Vite
- Axios
- Element Plus
- Pinia

### 数据库
- MySQL 5.7 / 8.0

### 部署
- Nginx
- Gunicorn

## 快速开始

### 后端启动
```bash
cd backend
python3.9 -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
python run.py
```

### 前端启动
```bash
cd frontend
npm install
npm run dev
```

## 部署

详见 [部署文档](docs/DEPLOY.md)

## 功能特性

- [x] 用户注册登录
- [x] JWT 身份验证
- [x] QQ 第三方登录
- [x] 文章发布编辑
- [x] Markdown 编辑器
- [x] 富文本编辑器
- [x] 评论功能
- [x] 分类标签
- [x] 图片上传
- [x] 后台管理
- [x] 响应式布局

## 接口文档

API 文档请参考各路由文件。

## License

MIT
