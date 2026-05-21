---
name: prd-embed
description: 在HTML原型中嵌入可编辑的产品文档/PRD功能。为原型页面添加侧边栏文档面板，支持编辑/预览双模式、Markdown渲染、本地存储持久化。触发词：嵌入文档、PRD侧边栏、文档面板、可编辑说明、原型文档、功能说明面板、文档嵌入。
---

# PRD-Embed · 原型文档嵌入

在 HTML 原型页面中嵌入可编辑的产品文档/PRD，让功能说明与原型一体呈现。

## 适用场景

- **功能原型 + 说明文档**：原型页面右侧展示 PRD/功能说明
- **需求文档可编辑**：产品经理现场修改，即时生效
- **设计交付物**：一份 HTML 文件 = 原型 + 文档

## 核心功能

| 功能 | 说明 |
|------|------|
| 侧边栏面板 | 右侧滑出/固定侧边栏展示文档 |
| 编辑/预览 | 双模式切换：源码编辑 vs Markdown 渲染 |
| 本地存储 | 自动保存到 browser localStorage（仅当前浏览器） |
| 文件保存 | 支持导出含新文档内容的 HTML 文件 |
| Markdown 渲染 | 使用 marked.js 渲染文档 |

## 架构

```
┌─────────────────────┬──────────────────┐
│                     │  📄 文档面板      │
│   主内容区           │  ┌────────────┐  │
│                     │  │ 工具栏      │  │
│   [原型内容]         │  ├────────────┤  │
│                     │  │            │  │
│                     │  │ Markdown   │  │
│                     │  │ 渲染区域    │  │
│                     │  │            │  │
│                     │  │            │  │
│                     │  ├────────────┤  │
│                     │  │ 操作栏      │  │
│                     │  └────────────┘  │
└─────────────────────┴──────────────────┘
```

## 快速使用

### 1. 复制代码片段

将以下代码嵌入你的 React/HTML 原型中：

**CSS 样式**（添加到 `<style>`）：
```css
/* ===== PRD Embed Styles ===== */
.page-wrapper {
  display: flex;
  height: 100vh;
  overflow: hidden;
}

.main-content {
  flex: 1;
  min-width: 0;
  height: 100vh;
  overflow-y: auto;
  transition: flex 0.3s ease;
}

.main-content.with-sidebar {
  flex: 0 0 calc(100% - 480px);
}

.prd-sidebar {
  width: 480px;
  height: 100vh;
  background: #fff;
  border-left: 2px solid #1e3a4d;
  display: flex;
  flex-direction: column;
  flex-shrink: 0;
}

.prd-sidebar-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 16px 24px;
  background: #1e3a4d;
  color: #fff;
}

.prd-sidebar-title {
  font-size: 18px;
  font-weight: 600;
}

.prd-sidebar-close {
  width: 32px;
  height: 32px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: transparent;
  border: 1px solid rgba(255,255,255,0.3);
  color: #fff;
  font-size: 20px;
  cursor: pointer;
}

.prd-toolbar {
  display: flex;
  gap: 8px;
  padding: 12px 24px;
  background: #f5f4f0;
  border-bottom: 1px solid #e1e5e8;
}

.prd-toolbar-btn {
  padding: 8px 16px;
  font-size: 14px;
  background: transparent;
  border: 1px solid #c8ced4;
  cursor: pointer;
}

.prd-toolbar-btn.active {
  background: #1e3a4d;
  color: #fff;
  border-color: #1e3a4d;
}

.prd-sidebar-content {
  flex: 1;
  overflow-y: auto;
  padding: 0;
}

.prd-editor {
  width: 100%;
  min-height: calc(100vh - 160px);
  padding: 24px;
  font-size: 14px;
  line-height: 1.8;
  border: none;
  outline: none;
  resize: none;
}

.prd-preview {
  padding: 24px;
  font-size: 14px;
  line-height: 1.8;
}

.prd-preview h1 { font-size: 24px; margin: 24px 0 16px; border-bottom: 2px solid #1e3a4d; }
.prd-preview h2 { font-size: 20px; margin: 20px 0 12px; border-bottom: 1px solid #e1e5e8; }
.prd-preview h3 { font-size: 18px; margin: 16px 0 8px; }
.prd-preview table { border-collapse: collapse; margin: 16px 0; }
.prd-preview th, .prd-preview td { border: 1px solid #e1e5e8; padding: 8px 12px; }
.prd-preview tr:nth-child(even) { background: #f5f4f0; }

.prd-sidebar-footer {
  padding: 16px 24px;
  background: #f0f2f4;
  border-top: 1px solid #e1e5e8;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.prd-save-status {
  font-size: 12px;
  color: #6b7c8a;
}

.prd-footer-actions {
  display: flex;
  gap: 12px;
}
```

**React 组件**（添加到 JSX）：
```jsx
// State
const [showPrdSidebar, setShowPrdSidebar] = useState(false);
const [prdMode, setPrdMode] = useState('preview');
const [prdContent, setPrdContent] = useState(() => {
  const saved = localStorage.getItem('prd_content');
  return saved || `# 产品功能说明文档\n\n在此编写文档...`;
});
const [saveStatus, setSaveStatus] = useState('');

// Layout
<div className="page-wrapper">
  <div className={`main-content ${showPrdSidebar ? 'with-sidebar' : ''}`}>
    {/* 你的主内容 */}
  </div>
  
  {showPrdSidebar && (
    <div className="prd-sidebar">
      <div className="prd-sidebar-header">
        <div className="prd-sidebar-title">功能说明文档</div>
        <button onClick={() => setShowPrdSidebar(false)}>×</button>
      </div>
      <div className="prd-toolbar">
        <button 
          className={prdMode === 'preview' ? 'active' : ''}
          onClick={() => setPrdMode('preview')}
        >预览</button>
        <button 
          className={prdMode === 'edit' ? 'active' : ''}
          onClick={() => setPrdMode('edit')}
        >编辑</button>
      </div>
      <div className="prd-sidebar-content">
        {prdMode === 'edit' ? (
          <textarea
            className="prd-editor"
            value={prdContent}
            onChange={(e) => {
              setPrdContent(e.target.value);
              localStorage.setItem('prd_content', e.target.value);
            }}
          />
        ) : (
          <div 
            className="prd-preview"
            dangerouslySetInnerHTML={{ __html: marked.parse(prdContent) }}
          />
        )}
      </div>
      <div className="prd-sidebar-footer">
        <span>{saveStatus}</span>
        <button onClick={() => {
          navigator.clipboard.writeText(prdContent);
          setSaveStatus('已复制');
        }}>复制全文</button>
      </div>
    </div>
  )}
</div>
```

### 2. 引入 marked.js

```html
<script src="https://cdn.jsdelivr.net/npm/marked/marked.min.js"></script>
```

### 3. 触发按钮

```jsx
<button onClick={() => setShowPrdSidebar(!showPrdSidebar)}>
  功能说明
</button>
```

## 完整示例

见示例文件：`examples/prd-embed-demo.html`

## 注意事项

### 1. localStorage 限制
- 仅保存于当前浏览器，换设备/浏览器会丢失
- 有 5MB 存储限制，超长文档会保存失败

### 2. XSS 安全（重要）
使用 `dangerouslySetInnerHTML` 渲染 Markdown 存在 XSS 风险。建议：
- 仅编辑受信任的内容
- 或使用 DOMPurify 净化 HTML：
```bash
npm install dompurify
```
```jsx
import DOMPurify from 'dompurify';
dangerouslySetInnerHTML={{ __html: DOMPurify.sanitize(marked.parse(prdContent)) }}
```

### 3. 依赖
- 需要 marked.js 库解析 Markdown
- 文件保存功能需要 Chrome/Edge 86+（支持 File System Access API）

### 4. 样式冲突
所有 CSS 类以 `prd-` 为前缀，但仍需检查：
- `.page-wrapper`、`.main-content` 可能与现有布局冲突
- 建议添加更具体的前缀如 `.myapp-prd-`

### 5. 文件保存的浏览器限制
`showOpenFilePicker` API 需要：
- HTTPS 或 localhost
- 用户交互触发（按钮点击）
- 用户主动选择文件（无法自动指定路径）

如果需要在不支持的环境中使用，回退方案：
```jsx
// 检测支持情况
const canSaveFile = 'showOpenFilePicker' in window;

// 不支持时提供下载
if (!canSaveFile) {
  const blob = new Blob([htmlContent], { type: 'text/html' });
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = 'updated.html';
  a.click();
}
```

## 常见问题

### Q1: 保存后打开文件，内容显示乱码或缺失
**原因**：特殊字符未正确转义  
**解决**：确保转义顺序正确：
```javascript
// 正确顺序
const escaped = content
  .replace(/\\/g, '\\\\')  // 第1步：反斜杠
  .replace(/`/g, '\\`')      // 第2步：反引号
  .replace(/\$/g, '\\$');     // 第3步：美元符

// 错误顺序！如果先转义反引号，会把反斜杠转义搞乱
```

### Q2: 文件保存按钮点击无反应
**原因**：浏览器不支持 File System Access API  
**解决**：检查浏览器版本（Chrome 86+），或使用下载方式代替

### Q3: localStorage 保存成功但刷新后丢失
**原因**：可能超出存储限额（5MB）或启用了隐私模式  
**解决**：检查存储大小或改用文件保存方式

### Q4: 样式与现有页面冲突
**解决**：添加更具体的前缀，如将 `.prd-sidebar` 改为 `.myproject-prd-sidebar`

### Q5: 文档中的代码块显示异常
**原因**：marked.js 语法高亮需要额外配置  
**解决**：配合 highlight.js 使用：
```html
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/styles/github.min.css">
<script src="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/highlight.min.js"></script>
<script>marked.parse(content, { highlight: (code, lang) => hljs.highlight(code, {language: lang}).value })</script>
```

## 完整文件保存代码

如需实现"保存到原文件"功能（覆盖原 HTML 文件）：

```jsx
<button
  onClick={async () => {
    try {
      // 打开文件选择器
      const [fileHandle] = await window.showOpenFilePicker({
        types: [{ description: 'HTML', accept: { 'text/html': ['.html'] } }]
      });

      // 读取原文件
      const file = await fileHandle.getFile();
      const html = await file.text();

      // 定位并替换文档内容
      // 假设原代码格式: return saved || `文档内容`;
      const startMarker = 'return saved || `';
      const endMarker = '`;\n      });';
      const startIdx = html.indexOf(startMarker);
      const endIdx = html.indexOf(endMarker, startIdx);

      if (startIdx === -1 || endIdx === -1) {
        alert('无法定位文档位置，请检查代码格式');
        return;
      }

      // 转义反引号和$符号
      const escaped = prdContent
        .replace(/\\/g, '\\\\')  // 反斜杠
        .replace(/`/g, '\`')      // 反引号
        .replace(/\$/g, '\$');     // 美元符

      // 构建新文件
      const newHtml = html.slice(0, startIdx + startMarker.length) +
                     escaped +
                     html.slice(endIdx);

      // 写入
      const writable = await fileHandle.createWritable();
      await writable.write(newHtml);
      await writable.close();

      alert('已保存');
    } catch (err) {
      if (err.name === 'AbortError') return; // 用户取消
      console.error(err);
      alert('保存失败，请手动复制替换');
    }
  }}
>
  保存到原文件
</button>
```

**关键注意点**：
1. 转义顺序：先 `\` 后 `` ` ``，否则转义后的反斜杠会被再次转义
2. `startMarker` 和 `endMarker` 必须与原始代码格式完全匹配
3. 建议保留原始代码的缩进格式，避免替换失败

---

## 快速开始

### 方式1：手动复制
1. 复制上述 CSS 到你的 HTML `<style>` 标签
2. 复制 React 组件代码到你的 JSX
3. 添加 marked.js 依赖
4. 添加触发按钮

### 方式2：使用 Skill（推荐）
在 Claude Code 中使用：
```
使用 prd-embed 给这个原型添加文档面板
```

触发关键词：嵌入文档、PRD侧边栏、文档面板、可编辑说明、原型文档
