# Todo List App

一个功能完整的待办事项应用，具有本地存储功能。

## ✨ 功能特性

- ✅ **添加任务** - 输入后按 Enter 或点击添加按钮
- ✅ **完成任务** - 勾选复选框标记任务完成
- ✅ **删除任务** - 逐个删除任务
- ✅ **筛选任务** - 查看所有、活跃或已完成的任务
- ✅ **清除已完成** - 一次性删除所有已完成的任务
- ✅ **本地存储** - 任务自动保存到浏览器本地存储
- ✅ **响应式设计** - 在手机和桌面上都能正常使用
- ✅ **任务计数** - 显示还有多少任务待完成

## 🚀 快速开始

### 在线使用
1. 访问项目的 GitHub Pages（如果已配置）
2. 或克隆项目到本地

### 本地运行

1. **克隆仓库**
   ```bash
   git clone https://github.com/edenanya/todo-app.git
   cd todo-app
   ```

2. **打开应用**
   - 直接用浏览器打开 `index.html` 文件
   - 或启动一个本地服务器（推荐）：
     ```bash
     # 使用 Python
     python -m http.server 8000
     
     # 或使用 Node.js (如果安装了 http-server)
     http-server
     ```
   - 然后访问 `http://localhost:8000`

## 📁 项目结构

```
todo-app/
├── index.html       # HTML 主文件
├── styles.css       # 样式文件
├── app.js          # JavaScript 应用逻辑
└── README.md       # 说明文档
```

## 💾 本地存储

所有任务都自动保存到浏览器的 `localStorage` 中，位置为 `todos` 键下。
- 即使关闭浏览器，任务也会被保留
- 清除浏览器缓存会删除所有任务
- 不同的浏览器或设备有独立的存储空间

## 🎨 技术栈

- **HTML5** - 页面结构
- **CSS3** - 样式和动画
- **Vanilla JavaScript** - 应用逻辑（无框架依赖）
- **LocalStorage API** - 数据持久化

## 🔧 自定义

### 修改颜色主题

在 `styles.css` 中修改渐变色：
```css
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
```

### 修改存储键名

在 `app.js` 中修改：
```javascript
this.storageKey = 'todos';  // 改为你想要的名字
```

## 📝 使用说明

1. **添加任务**：在输入框输入任务内容，按 Enter 或点击 "Add Task"
2. **完成任务**：点击任务左边的复选框
3. **删除任务**：点击任务右边的 "Delete" 按钮
4. **筛选视图**：
   - **All** - 显示所有任务
   - **Active** - 只显示未完成的任务
   - **Completed** - 只显示已完成的任务
5. **清除已完成**：点击 "Clear Completed" 删除所有已完成的任务

## 📱 浏览器兼容性

- Chrome（推荐）
- Firefox
- Safari
- Edge
- 其他现代浏览器

## 🤝 贡献

欢迎提交 Pull Request 或报告问题！

## 📄 许可证

MIT License - 随意使用和修改
