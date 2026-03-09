# 部署说明文档

## 项目概述

这是一个浪漫表白单页网站，具有以下功能：
- 页面中央显示300×300像素的大型爱心图形
- 页面加载3秒后，大爱心炸裂成50-100个随机大小的小爱心
- 小爱心从大爱心位置向四周飘散，具有不同的飘落速度和旋转效果
- 同时显示"我爱你"文字，带有淡入和缩放动画
- 响应式设计，适配不同设备

## 部署选项

### 1. GitHub Pages

**步骤：**
1. 在GitHub上创建一个新的仓库
2. 将项目文件上传到仓库
3. 进入仓库设置，找到"Pages"选项
4. 选择分支（通常是main），保存设置
5. 等待几分钟，GitHub会生成一个公共URL

**优点：**
- 完全免费
- 部署简单
- 自动HTTPS
- 与Git版本控制集成

### 2. Netlify

**步骤：**
1. 访问 https://www.netlify.com/
2. 使用GitHub账号登录
3. 点击"New site from Git"
4. 选择你的GitHub仓库
5. 配置构建选项（对于静态网站，通常不需要特殊配置）
6. 点击"Deploy site"
7. Netlify会生成一个随机URL，你可以自定义

**优点：**
- 免费计划可用
- 部署速度快
- 自动HTTPS
- 支持自定义域名
- 提供CDN加速

### 3. Vercel

**步骤：**
1. 访问 https://vercel.com/
2. 使用GitHub账号登录
3. 点击"New Project"
4. 选择你的GitHub仓库
5. 配置项目设置（对于静态网站，通常不需要特殊配置）
6. 点击"Deploy"
7. Vercel会生成一个公共URL

**优点：**
- 免费计划可用
- 部署速度快
- 自动HTTPS
- 支持自定义域名
- 提供CDN加速

### 4. Cloudflare Pages

**步骤：**
1. 访问 https://pages.cloudflare.com/
2. 使用Cloudflare账号登录
3. 点击"Create a project"
4. 连接你的GitHub仓库
5. 配置构建选项
6. 点击"Deploy"
7. Cloudflare会生成一个公共URL

**优点：**
- 免费计划可用
- 部署速度快
- 自动HTTPS
- 支持自定义域名
- 提供CDN加速和安全防护

## 技术要求

- 项目只包含静态文件（HTML、CSS、JavaScript），不需要后端服务
- 所有资源都是内联的，不需要外部依赖
- 网站大小小于100KB，加载速度快

## 测试建议

部署完成后，建议在以下设备和浏览器上测试：
- 桌面端：Chrome、Firefox、Safari、Edge
- 移动端：iOS Safari、Android Chrome
- 不同屏幕尺寸：手机、平板、桌面

## 性能优化

- 代码已最小化，没有外部依赖
- 使用CSS绘制爱心图形，避免图片资源
- 动画使用CSS transitions和animations，性能高效
- 小爱心元素在动画结束后会自动移除，避免内存泄漏

## 自定义选项

如果你想修改网站内容，可以编辑以下部分：

1. **文字内容**：修改`index.html`中的`我爱你`文字
2. **文字大小**：修改`.message`类的`font-size`属性
3. **爱心颜色**：修改CSS中的颜色值
4. **动画时间**：修改JavaScript中的定时器和动画持续时间
5. **背景颜色**：修改`body`的`background`属性

## 故障排除

- **动画不播放**：检查浏览器是否支持CSS animations
- **响应式问题**：确保viewport meta标签正确设置
- **部署失败**：检查是否正确上传了所有文件
- **加载缓慢**：确保没有添加大型外部资源