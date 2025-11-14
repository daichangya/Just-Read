# Just Read 扩展 API 中文指南

本文档基于 `docs/api-reference.md`，以中文概述 Just Read 浏览器扩展的主要脚本、公开函数与组件，同时给出使用示例，方便中文读者了解代码结构与扩展方式。内容覆盖四个核心入口：

- `background.js` —— 后台脚本，管理浏览器事件、上下文菜单与自动运行。
- `content_script.js` —— 注入页面的阅读器核心，实现界面渲染、交互与高级功能。
- `options.js` —— 选项页，提供样式编辑、域名配置与高级选项。
- `messager.js` —— 与官网通信的轻量桥接脚本。

---

## 后台脚本 `background.js`

### 工具函数

- `isEmpty(obj)`：判断对象是否为空，避免在 autorun 列表写入时出现 `null/undefined`。  
  示例：
  ```js
  if (!isEmpty(currentDomains)) {
    // 防止重复添加 autorun 条目
  }
  ```

```1:6:background.js
function isEmpty(obj) {
  if (obj) return Object.keys(obj).length === 0;
  return true;
}
```

### 启动入口

- `startJustRead(tab?)`
  - 用途：在给定标签页（或当前活动标签页）启动阅读模式。
  - 参数：`tab` (`chrome.tabs.Tab` | `undefined`)
  - 返回：`void`
  - 副作用：调用 `executeScripts` 注入脚本，更新扩展图标徽章。
- `startSelectText()`
  - 用途：启用“选择文本模式”，并调用 `startJustRead()`。
  - 副作用：写入 `useText: true` 到同步存储。

```8:67:background.js
function startJustRead(tab) {
  if (tab) {
    executeScripts(tab.id);
  } else {
    chrome.tabs.query({ currentWindow: true, active: true }, (tabArray) => {
      if (tabArray.length) executeScripts(tabArray[0].id);
    });
  }
}

function startSelectText() {
  chrome.storage.sync.set({ useText: true });
  startJustRead();
}
```

### 内容脚本注入

- `executeScripts(tabId)`
  - 用途：向目标标签页依次注入第三方库与 `content_script.js`。
  - 参数：`tabId` (`number`)
  - 返回：`Promise<void>`
  - 关键行为：
    - 通过 `preventInstance` 避免重复注入。
    - 设置扩展徽章为 “on” 并在完成后清理。
    - 根据用户设置调用 `addSiteToAutorunList`。

```18:61:background.js
function executeScripts(tabId) {
  if (preventInstance[tabId]) return;
  // ... existing code ...
}
```

> 使用示例：在快捷键回调中直接调用：
> ```js
> chrome.commands.onCommand.addListener((command) => {
>   if (command === "open-just-read") executeScripts(activeTabId);
> });
> ```

### 上下文菜单管理

- `createPageCM()` / `createLinkCM()` / `createAutorunCM()`：分别创建查看页面、查看链接及加入自动运行的右键菜单项。
- `updateCMs()`：根据 `chrome.storage.sync` 中的 `enable-*` 开关动态创建 / 移除菜单。

```68:184:background.js
function createPageCM() {
  // ... existing code ...
}
function updateCMs() {
  // ... existing code ...
}
```

### 自动运行列表

- `addSiteToAutorunList(info, tab)`
  - 用途：将当前站点写入 `auto-enable-site-list`，支持带路径的正则模式。
  - 副作用：更新同步存储并记录日志。

```101:138:background.js
function addSiteToAutorunList(info, tab) {
  // ... existing code ...
}
```

### 全局事件绑定

- 扩展图标点击 → `startJustRead`
- 快捷键 → `startJustRead` / `startSelectText`
- `chrome.runtime.onMessage` → 打开选项页、更新菜单、关闭标签等
- 右键菜单点击 → 根据菜单项执行不同操作
- `chrome.tabs.onUpdated` → 自动检测 autorun 条件或 `jr=on` 参数

```186:298:background.js
chrome.action.onClicked.addListener(startJustRead);
chrome.commands.onCommand.addListener(function (command) {
  if (command == "open-just-read") startJustRead();
  if (command == "select-text") startSelectText();
});
// ... existing code ...
```

---

## 内容脚本 `content_script.js`

此文件实现阅读器主体：提取页面内容、构建 iframe、注入 UI、管理评论与高亮等。以下按功能模块整理常用函数。

### 常用工具

- `isEmpty(obj)` — 判断对象是否为空。
- `mutePage()` / `muteMe(elem)` — 静音页面上的音视频元素。
- `uuidv4()` — 生成唯一 ID，用于弹窗、评论标记等。
- `stylesheetToString(s)` — 将 `CSSStyleSheet` 转为纯文本。
- `convertCssVariableToReadableValue(color)` — 解析 CSS 变量并返回实际颜色值。

```57:98:content_script.js
function mutePage() {
  document.querySelectorAll("video").forEach((video) => muteMe(video));
  document.querySelectorAll("audio").forEach((audio) => muteMe(audio));
}
// ... existing code ...
```

### 选择器与撤销栈

- `startSelectElement(doc)` / `startDeleteElement(doc)` — 控制用户在原页面或阅读器中选区、删除元素。
- `actionWithStack(actionName, elem)` / `popStack()` — 管理可撤销操作，配合 `undo` 按钮。

```106:322:content_script.js
function startSelectElement(doc) {
  // ... existing code ...
}
const stack = [];
function popStack() {
  // ... existing code ...
}
```

> 使用示例：
> ```js
> if (useText) startSelectElement(document);
> undoBtn.addEventListener("click", popStack);
> ```

### 样式同步

- `getStylesFromStorage(storage)` / `setStylesOfStorage()` — 与 `chrome.storage.sync` 之间同步用户主题。

```329:345:content_script.js
function getStylesFromStorage(storage) {
  // ... existing code ...
}
```

### 元数据提取

- `getArticleDate()` / `getArticleTitle()` / `getArticleAuthor()` — 多策略提取文章日期、标题、作者。
- `getArticleContainer()` — 根据启发式选取正文容器，并清理样式。

```352:758:content_script.js
function getArticleTitle() {
  // ... existing code ...
}
```

### 覆盖层生命周期

- `closeOverlay()` — 关闭阅读器 iframe，恢复原页面状态。
- `linkListener(e)` — 处理 iframe 内部链接，保持锚点滚动与外链跳转。
- `checkAgainstBlacklist(elem, level)` — 避免选择黑名单元素（如评论区）。

### 高级功能构建器

- `addArticleMeta()`、`addCloseButton()`、`addPrintButton()`、`addShareButton()`、`addDelModeButton()`、`addSummarizeButton()`、`addUndoButton()`、`addExtInfo()` —— 生成阅读器顶部工具条与附加信息。
- `handleSummarizeClick(modelToTryWith?)` —— 调用 OpenAI 接口总结文章，支持自动升级模型与错误提示。

```1013:1527:content_script.js
function addSummarizeButton() {
  // ... existing code ...
}
function handleSummarizeClick(modelToTryWith) {
  // ... existing code ...
}
```

> 示例：为按钮绑定总结逻辑
> ```js
> const summarizeBtn = addSummarizeButton();
> summarizeBtn.addEventListener("click", () => handleSummarizeClick());
> ```

### 样式 GUI 与内联编辑

- `addGUI()` / `updateEditorStyles(editor)` / `openFullStyles()` / `saveStyles()` —— 管理内置 dat.GUI 控件与样式编辑器。
- `initHighlighter()` / `createEditBar()` / `highlightSelectedText()` 等 —— 提供高亮、字体颜色、加粗斜体等文本编辑功能。

### 评论系统

- `addComment(loc)` / `placeComment()` / `cancelComment()` —— 管理内联评论与侧边压缩评论列表。
- `addInlineCommentFunctionality()` —— 绑定事件，维持评论锚点与回退功能。

### 搜索、自动滚动与进度条

- `scheduleSearch()` / `doSearch()` —— 实现阅读器内即时搜索。
- `scrollPage()` / `toggleScroll()` —— 自动滚动与速度调节。
- `initScrollbar()` / `updateProgressBar()` —— 自定义滚动条与阅读进度。

### 分享与保存

- `getContentFromJrView(keepJR)` —— 导出 iframe 内容。
- `getSavableLink()` —— 创建可分享的链接，同时处理评论持久化。

### 域名专属逻辑与加载流程

- `getDomainSelectors()` —— 读取 `domainSelectors` 自定义选择器。
- `createSimplifiedOverlay()` —— 构建阅读器 iframe，填充 UI、评论与事件。
- `continueLoading()` / `finishLoading()` / `launch()` —— 控制整个加载生命周期，根据 Premium 与设置决定行为。

---

## 选项页 `options.js`

选项页负责主题管理、域名配置与高级功能开关，核心逻辑如下。

### 核心存储函数

- `isEmpty(obj)` — 判断样式对象是否为空。
- `setDomains(domains)` — 将自动运行域名数组转为多行字符串。
- `getDataFromStorage(storage)` — 根据同步存储初始化所有控件。
- `setStylesOfStorage(nextFunc?)` / `removeStyleFromStorage(stylesheet)` — 持久化或删除主题文件。

```55:150:options.js
function getDataFromStorage(storage) {
  // ... existing code ...
}
```

### 主题管理交互

- `makeDoubleClick(doubleClickCallback, singleClickCallback)` — 区分单击与双击，支持重命名。
- `checkFileName(fileName)` / `rename()` / `confirmChange()` / `styleListOnClick()` — 处理主题列表选择、校验与保存。

### 加载与 Premium 判断

- `continueLoading()` — 确保暗色主题存在，并按需调用 API 检查 Premium。
- `finishLoading()` — 生成主题列表，绑定事件，解锁 Premium 功能。
- `allowPremiumStuff()` — 隐藏升级提示，启用 premium 控件。
- `getStylesheets()` — 选项页入口，读取同步存储并初始化。

```274:421:options.js
function continueLoading() {
  // ... existing code ...
}
```

### 保存与应用主题

- `saveTheme()` / `continueSaving()` — 保存 Ace 编辑器中的 CSS，并在成功后展示动画。
- `useTheme()` — 设置当前主题为正在使用的主题，并触发动效。
- `addEventListeners()` — 绑定所有表单控件，包括自动滚动、评论选项、上下文菜单开关与 Premium 限制提示。

### 通知

- `createNotification(options)` / `showPremiumNotification()` — 构建并展示 Premium 升级提示。

```742:796:options.js
function showPremiumNotification() {
  // ... existing code ...
}
```

---

## 网页通信脚本 `messager.js`

- 启动时向 `https://justread.link` 页面发送 `{ hasJR: true }`，用于检测扩展是否安装。
- 监听来自官网的 `message` 事件，若包含 `jrSecret` 或 `resetJRLastChecked`，则通过 `chrome.runtime.sendMessage` 转发给后台脚本。

```1:19:messager.js
const url = "https://justread.link";
window.postMessage({ hasJR: true }, url);
window.addEventListener("message", (event) => {
  if (event.origin !== url) return;
  // ... existing code ...
});
```

---

## 使用与扩展建议

- 新增 UI 控件时，可参考 `content_script.js` 中的构建模式：先创建 DOM，再在 `doStuff()` 中绑定事件，必要时更新撤销栈、高亮和评论逻辑。
- 新增存储字段时，务必同时更新 `content_script.js` 与 `options.js` 中读取 `chrome.storage.sync` 的位置，保持同步。
- Premium 功能应复用 `isPremium` 标志，并通过 `checkPremium()` / `continueLoading()` 的逻辑维护，避免重复网络请求。

---

如需更详细的英文说明与示例，请参考 `docs/api-reference.md`。
