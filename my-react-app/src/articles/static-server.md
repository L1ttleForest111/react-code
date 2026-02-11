# Static Server 使用指南

## 什么是 Static Server

Static Server 是一个轻量级的静态文件服务器，用于快速托管和访问本地静态文件。

## 核心特性

- 📁 **托管静态文件**：支持 HTML、CSS、JS、图片等所有静态资源
- 🌐 **HTTP 访问**：通过浏览器访问本地文件
- ⚡ **轻量快速**：开箱即用，无需复杂配置
- 🔧 **自定义端口**：可指定端口号启动服务
- 🚀 **零依赖**：安装简单，使用方便

## 安装

```bash
npm install -g static-server
```

**注意：** `-g` 表示全局安装，只需执行一次。

## 基本用法

### 1. 启动服务

在包含静态文件的目录下执行：

```bash
static-server
```

默认会在 `http://localhost:8080` 启动服务。

### 2. 指定端口

```bash
static-server -p 3000
```

服务将运行在 `http://localhost:3000`

### 3. 指定根目录

```bash
static-server ./dist
```

服务 `dist` 文件夹下的文件。

## 实际场景

### 前端开发流程

1. **构建项目**
   ```bash
   npm run build
   ```
   生成 `dist/` 静态文件

2. **压缩并发送**
   ```bash
   # 压缩 dist 文件夹为 dist.zip
   # 发送给后端或测试人员
   ```

3. **接收方启动服务**
   ```bash
   # 解压 dist.zip
   cd dist
   static-server -p 8080
   ```

4. **浏览器访问**
   打开 `http://localhost:8080` 查看项目

### 工作流示意图

```
开发者          后端/测试人员
   |                |
 npm run build      |
   ↓                |
  dist/             |
   ↓                |
 dist.zip  ------>  解压
                    ↓
                static-server
                    ↓
                localhost:8080
```

## 常见问题

### Q: static-server 和开发服务器有什么区别？

| 特性 | static-server | npm run dev |
|------|---------------|-------------|
| 用途 | 预览构建后的静态文件 | 开发调试 |
| 热更新 | ❌ 不支持 | ✅ 支持 |
| 文件监听 | ❌ 不支持 | ✅ 支持 |
| 性能 | 生产级别优化 | 开发模式 |
| 修改后生效 | 需要重新 build | 自动刷新 |

### Q: 修改代码后如何生效？

```bash
# 1. 重新构建
npm run build

# 2. 替换旧的 dist 文件
# 3. 重新启动 static-server
static-server -p 8080
```

### Q: 端口被占用怎么办？

```bash
# 使用其他端口
static-server -p 3000
```

### Q: 如何停止服务？

在终端按 `Ctrl + C` 停止服务。

## 其他静态服务器方案

### Python SimpleHTTPServer

```bash
python -m http.server 8080
```

### Node.js http-server

```bash
npx http-server -p 8080
```

### Nginx/Apache

生产环境推荐使用专业的 Web 服务器。

## 最佳实践

1. **开发阶段**：使用 `npm run dev`
2. **预览构建**：使用 `static-server`
3. **生产环境**：使用 Nginx/Apache 或云服务
4. **快速分享**：配合内网穿透工具使用

## 总结

Static Server 是前端开发中预览构建结果的理想工具，简单、快速、高效。适合团队协作时的快速测试和预览场景。
