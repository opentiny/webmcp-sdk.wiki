Welcome to the webmcp-sdk wiki!



```

## 二、如何高亮元素

### 1. 创建高亮容器

在 `dom_tree/index.js` 的 `highlightElement` 函数中：

```javascript
let container = document.getElementById('playwright-highlight-container')
if (!container) {
    container = document.createElement('div')
    container.id = HIGHLIGHT_CONTAINER_ID
    container.style.position = 'fixed'
    container.style.pointerEvents = 'none' // 不阻挡事件
    container.style.zIndex = '2147483640' // 在蒙层之下
    document.body.appendChild(container)
}
```

### 2. 为每个可交互元素创建高亮边框

使用 `getClientRects()` 获取元素的实际边界矩形：

```javascript
const rects = element.getClientRects()

for (const rect of rects) {
    const overlay = document.createElement('div')
    overlay.style.position = 'fixed'
    overlay.style.border = `2px solid ${baseColor}`
    overlay.style.backgroundColor = backgroundColor // 半透明背景
    overlay.style.pointerEvents = 'none'

    overlay.style.top = `${rect.top}px`
    overlay.style.left = `${rect.left}px`
    overlay.style.width = `${rect.width}px`
    overlay.style.height = `${rect.height}px`

    fragment.appendChild(overlay)
}
```

### 3. 创建索引标签

每个高亮元素都有一个数字标签，方便 LLM 引用：

```javascript
label = document.createElement('div')
label.style.position = 'fixed'
label.style.background = baseColor
label.style.color = 'white'
label.style.padding = '1px 4px'
label.style.borderRadius = '4px'
label.textContent = index.toString() // 元素索引号
```

### 4. 响应滚动和窗口变化

高亮位置会随页面滚动自动更新：

```javascript
const throttledUpdatePositions = throttleFunction(updatePositions, 16) // ~60fps
window.addEventListener('scroll', throttledUpdatePositions, true)
window.addEventListener('resize', throttledUpdatePositions)
```


```
