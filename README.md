# 旅行规划助手

一个静态旅行规划网页，提供旅行偏好设置、路线规划、清单管理和个人旅行档案等功能。

## 访问方式

- 在线网站：部署到 Netlify 后补充公开网址
- 本地预览：在浏览器中打开项目根目录的 `index.html`

## 项目结构

- `index.html`：网页结构、样式和交互逻辑

## 部署设置

这是不需要构建工具的静态网页：

- Build command：留空
- Publish directory：`.`（项目根目录）

## 安全说明

项目不应提交密码、私有 token 或 Supabase `service_role` 密钥。网页只使用允许在浏览器端公开的 Supabase publishable key；相关数据表仍需通过 Row Level Security (RLS) 策略保护用户数据。
