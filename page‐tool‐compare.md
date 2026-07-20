```js
(async () => {
  /**
   * DOM Parser Compare Viewer
   *
   * 使用方式：
   * 1. Chrome DevTools → Sources → Snippets
   * 2. 新建 Snippet，粘贴并保存
   * 3. 在目标网页运行 Snippet
   */

  const { PageController } = await import(
  'https://cdn.jsdelivr.net/npm/@page-agent/page-controller/+esm'
  )

  // const src = "http://localhost:8080/runtime.js";
  const src = "https://unpkg.com/@opentiny/next-sdk@0.4/dist/runtime.js";
  if (!window.WebMCP && !window.registerPageAgentTool) {
    await new Promise((r, j) => {
      const s = document.createElement("script");
      s.src = src;
      s.onload = r;
      s.onerror = j;
      document.head.appendChild(s);
    });
  }

  if (WebMCP) {
    WebMCP.registerPageAgentTool(WebMCP.consoleCloudPageAgentToolOptions)
  }

  const pageController = new PageController({
    enableMask: false,
    viewportExpansion: -1,
  })

  const getMcp = () => navigator.modelContextTesting || document.modelContext || navigator.modelContext

  async function getMyParserResult() {
    const mcpToolResult = await getMcp().executeTool('page-agent-tool', JSON.stringify({ action: 'browserState', responseMode: 'full' }))
    let content = ''
    let mcpToolText = ''
    try {
      mcpToolText = JSON.parse(mcpToolResult).content[0].text
    } catch (error) {
      console.error('parse mcp tool result error', error)
    }
    try {
      const prefix = '浏览器状态: '
      if (mcpToolText.startsWith(prefix)) {
         mcpToolText.substring(prefix)
      }
      content = JSON.parse(mcpToolText).content
    } catch (error) {
      console.error('browserState content[0].text is not json format')
      mcpToolText = mcpToolText.match(/```yaml([\s\S]*?)```/)?.[1]?.trim() || ''
    }
    try {
      content = JSON.parse(`"${mcpToolText}"`)
    } catch (error) {}
    
    return content.trim();
  }

  async function getPageAgentResult() {
    const browserState = await pageController.getBrowserState();
    await pageController.hideMask();
    return browserState.content;
  }

  const config = {
    windowName: '__dom_parser_compare_viewer__',
    windowFeatures: 'popup=yes,width=1500,height=900,left=80,top=60',

    leftTitle: 'My Parser',
    rightTitle: 'Page Agent',

    // 默认顺序执行，避免两个解析器同时修改临时 DOM
    parallel: false,
  };

  // ============================================================
  // 通用逻辑，通常不需要修改
  // ============================================================

  function normalizeContent(value) {
    if (typeof value === 'string') {
      return value;
    }

    if (value === undefined) {
      return '';
    }

    try {
      return JSON.stringify(value, null, 2);
    } catch {
      return String(value);
    }
  }

  function formatError(error) {
    if (error instanceof Error) {
      return [
        `解析失败：${error.message}`,
        '',
        error.stack || '',
      ].join('\n');
    }

    return `解析失败：${String(error)}`;
  }

  function getMetrics(content, duration) {
    const lines = content ? content.split('\n').length : 0;
    const characters = content.length;

    return {
      lines,
      characters,
      duration,
      text: `${lines.toLocaleString()} 行 · ${characters.toLocaleString()} 字符 · ${duration.toFixed(1)} ms`,
    };
  }

  async function executeParser(parser) {
    const startTime = performance.now();

    try {
      const value = await parser();
      const content = normalizeContent(value);
      const duration = performance.now() - startTime;

      return {
        ok: true,
        content,
        metrics: getMetrics(content, duration),
      };
    } catch (error) {
      const content = formatError(error);
      const duration = performance.now() - startTime;

      return {
        ok: false,
        content,
        metrics: getMetrics(content, duration),
      };
    }
  }

  function createViewerWindow() {
    const viewer = window.open(
      '',
      config.windowName,
      config.windowFeatures,
    );

    if (!viewer) {
      throw new Error(
        '新窗口打开失败，请允许当前网站打开弹窗后重新运行 Snippet。',
      );
    }

    viewer.document.open();

    viewer.document.write(`
<!doctype html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8" />

  <title>DOM Parser Compare Viewer</title>

  <style>
    :root {
      color-scheme: light;
      font-family:
        -apple-system,
        BlinkMacSystemFont,
        "Segoe UI",
        "PingFang SC",
        "Microsoft YaHei",
        sans-serif;
    }

    * {
      box-sizing: border-box;
    }

    html,
    body {
      width: 100%;
      height: 100%;
      margin: 0;
      overflow: hidden;
      background: #f8fafc;
      color: #0f172a;
    }

    body {
      display: grid;
      grid-template-rows: auto minmax(0, 1fr);
    }

    button {
      min-height: 32px;
      padding: 5px 12px;
      border: 1px solid #cbd5e1;
      border-radius: 6px;
      background: #fff;
      color: #0f172a;
      font: inherit;
      cursor: pointer;
    }

    button:hover {
      background: #f1f5f9;
    }

    button:active {
      background: #e2e8f0;
    }

    button:disabled {
      cursor: not-allowed;
      opacity: 0.55;
    }

    .toolbar {
      display: flex;
      align-items: center;
      gap: 8px;
      min-height: 52px;
      padding: 8px 12px;
      border-bottom: 1px solid #cbd5e1;
      background: #fff;
    }

    .title-group {
      min-width: 0;
      margin-right: auto;
    }

    .title {
      overflow: hidden;
      font-size: 15px;
      font-weight: 650;
      text-overflow: ellipsis;
      white-space: nowrap;
    }

    .page-info {
      overflow: hidden;
      max-width: 680px;
      margin-top: 2px;
      color: #64748b;
      font-size: 12px;
      text-overflow: ellipsis;
      white-space: nowrap;
    }

    .status {
      min-width: 70px;
      color: #64748b;
      font-size: 12px;
      text-align: right;
    }

    .layout {
      min-height: 0;
      display: grid;
      grid-template-columns: minmax(0, 1fr) minmax(0, 1fr);
      gap: 1px;
      background: #cbd5e1;
    }

    .layout.vertical {
      grid-template-columns: minmax(0, 1fr);
      grid-template-rows: minmax(0, 1fr) minmax(0, 1fr);
    }

    .panel {
      min-width: 0;
      min-height: 0;
      display: grid;
      grid-template-rows: auto minmax(0, 1fr);
      background: #fff;
    }

    .panel-header {
      display: flex;
      align-items: center;
      gap: 8px;
      min-height: 44px;
      padding: 6px 10px;
      border-bottom: 1px solid #e2e8f0;
    }

    .panel-title {
      overflow: hidden;
      font-size: 14px;
      font-weight: 650;
      text-overflow: ellipsis;
      white-space: nowrap;
    }

    .panel-meta {
      overflow: hidden;
      margin-left: auto;
      color: #64748b;
      font-size: 12px;
      text-overflow: ellipsis;
      white-space: nowrap;
    }

    .panel-error .panel-meta {
      color: #dc2626;
    }

    textarea {
      width: 100%;
      height: 100%;
      min-width: 0;
      min-height: 0;
      padding: 14px;
      resize: none;
      border: 0;
      outline: none;
      background: #0f172a;
      color: #e2e8f0;
      font-family:
        "SFMono-Regular",
        "Cascadia Code",
        Consolas,
        "Liberation Mono",
        monospace;
      font-size: 12px;
      line-height: 1.55;
      tab-size: 2;
      white-space: pre;
      overflow: auto;
    }

    textarea.wrap {
      white-space: pre-wrap;
      overflow-wrap: anywhere;
    }

    textarea::selection {
      background: #334155;
    }

    @media (max-width: 900px) {
      .layout {
        grid-template-columns: minmax(0, 1fr);
        grid-template-rows: minmax(0, 1fr) minmax(0, 1fr);
      }

      .page-info {
        max-width: 320px;
      }
    }
  </style>
</head>

<body>
  <header class="toolbar">
    <div class="title-group">
      <div class="title">DOM Parser Compare Viewer</div>
      <div class="page-info" id="page-info"></div>
    </div>

    <span class="status" id="status"></span>

    <button id="refresh" type="button">重新解析</button>
    <button id="swap" type="button">交换左右</button>
    <button id="direction" type="button">上下排列</button>
    <button id="wrap" type="button">自动换行</button>
    <button id="close" type="button">关闭</button>
  </header>

  <main class="layout" id="layout">
    <section class="panel" id="left-panel">
      <div class="panel-header">
        <span class="panel-title" id="left-title"></span>
        <span class="panel-meta" id="left-meta"></span>
        <button id="copy-left" type="button">复制</button>
        <button id="download-left" type="button">下载</button>
      </div>

      <textarea
        id="left-content"
        readonly
        spellcheck="false"
        aria-label="左侧解析结果"
      ></textarea>
    </section>

    <section class="panel" id="right-panel">
      <div class="panel-header">
        <span class="panel-title" id="right-title"></span>
        <span class="panel-meta" id="right-meta"></span>
        <button id="copy-right" type="button">复制</button>
        <button id="download-right" type="button">下载</button>
      </div>

      <textarea
        id="right-content"
        readonly
        spellcheck="false"
        aria-label="右侧解析结果"
      ></textarea>
    </section>
  </main>
</body>
</html>
    `);

    viewer.document.close();

    return viewer;
  }

  const viewer = createViewerWindow();
  const doc = viewer.document;

  const elements = {
    pageInfo: doc.getElementById('page-info'),
    status: doc.getElementById('status'),

    layout: doc.getElementById('layout'),

    refresh: doc.getElementById('refresh'),
    swap: doc.getElementById('swap'),
    direction: doc.getElementById('direction'),
    wrap: doc.getElementById('wrap'),
    close: doc.getElementById('close'),

    leftPanel: doc.getElementById('left-panel'),
    rightPanel: doc.getElementById('right-panel'),

    leftTitle: doc.getElementById('left-title'),
    rightTitle: doc.getElementById('right-title'),

    leftMeta: doc.getElementById('left-meta'),
    rightMeta: doc.getElementById('right-meta'),

    leftContent: doc.getElementById('left-content'),
    rightContent: doc.getElementById('right-content'),

    copyLeft: doc.getElementById('copy-left'),
    copyRight: doc.getElementById('copy-right'),

    downloadLeft: doc.getElementById('download-left'),
    downloadRight: doc.getElementById('download-right'),
  };

  const state = {
    leftTitle: config.leftTitle,
    rightTitle: config.rightTitle,
    leftResult: null,
    rightResult: null,
    swapped: false,
    wrap: false,
    vertical: false,
    refreshing: false,
  };

  elements.pageInfo.textContent = `${document.title} · ${location.href}`;
  elements.pageInfo.title = location.href;

  function getDisplayedLeft() {
    return state.swapped
      ? {
          title: state.rightTitle,
          result: state.rightResult,
        }
      : {
          title: state.leftTitle,
          result: state.leftResult,
        };
  }

  function getDisplayedRight() {
    return state.swapped
      ? {
          title: state.leftTitle,
          result: state.leftResult,
        }
      : {
          title: state.rightTitle,
          result: state.rightResult,
        };
  }

  function renderPanel(panel, titleElement, metaElement, contentElement, data) {
    titleElement.textContent = data.title;

    if (!data.result) {
      metaElement.textContent = '';
      contentElement.value = '';
      panel.classList.remove('panel-error');
      return;
    }

    metaElement.textContent = data.result.metrics.text;
    contentElement.value = data.result.content;

    panel.classList.toggle('panel-error', !data.result.ok);
  }

  function render() {
    renderPanel(
      elements.leftPanel,
      elements.leftTitle,
      elements.leftMeta,
      elements.leftContent,
      getDisplayedLeft(),
    );

    renderPanel(
      elements.rightPanel,
      elements.rightTitle,
      elements.rightMeta,
      elements.rightContent,
      getDisplayedRight(),
    );

    elements.leftContent.classList.toggle('wrap', state.wrap);
    elements.rightContent.classList.toggle('wrap', state.wrap);

    elements.layout.classList.toggle('vertical', state.vertical);

    elements.wrap.textContent = state.wrap
      ? '取消换行'
      : '自动换行';

    elements.direction.textContent = state.vertical
      ? '左右排列'
      : '上下排列';

    elements.status.textContent = state.refreshing
      ? '解析中…'
      : '解析完成';

    elements.refresh.disabled = state.refreshing;
  }

  async function refresh() {
    if (state.refreshing) {
      return;
    }

    state.refreshing = true;
    elements.status.textContent = '解析中…';
    elements.refresh.disabled = true;

    elements.leftContent.value = '正在解析……';
    elements.rightContent.value = '等待解析……';

    try {
      if (config.parallel) {
        const [leftResult, rightResult] = await Promise.all([
          executeParser(getMyParserResult),
          executeParser(getPageAgentResult),
        ]);

        state.leftResult = leftResult;
        state.rightResult = rightResult;
      } else {
        state.leftResult = await executeParser(getMyParserResult);

        render();

        const rightTextarea = state.swapped
          ? elements.leftContent
          : elements.rightContent;

        rightTextarea.value = '正在解析……';

        state.rightResult = await executeParser(getPageAgentResult);
      }
    } finally {
      state.refreshing = false;
      render();
    }
  }

  async function copyText(text, button) {
    const originalText = button.textContent;

    try {
      await navigator.clipboard.writeText(text);
      button.textContent = '已复制';
    } catch {
      const temporaryTextarea = doc.createElement('textarea');

      temporaryTextarea.value = text;
      temporaryTextarea.style.position = 'fixed';
      temporaryTextarea.style.opacity = '0';

      doc.body.appendChild(temporaryTextarea);
      temporaryTextarea.select();

      doc.execCommand('copy');
      temporaryTextarea.remove();

      button.textContent = '已复制';
    }

    viewer.setTimeout(() => {
      button.textContent = originalText;
    }, 1000);
  }

  function sanitizeFilename(value) {
    return value
      .replace(/[\\/:*?"<>|]+/g, '-')
      .replace(/\s+/g, '-')
      .replace(/^-+|-+$/g, '')
      .slice(0, 80);
  }

  function downloadText(title, content) {
    const blob = new Blob([content], {
      type: 'text/plain;charset=utf-8',
    });

    const url = URL.createObjectURL(blob);
    const link = doc.createElement('a');

    const timestamp = new Date()
      .toISOString()
      .replace(/[:.]/g, '-');

    link.href = url;
    link.download =
      `${sanitizeFilename(title) || 'parser-result'}-${timestamp}.txt`;

    doc.body.appendChild(link);
    link.click();
    link.remove();

    URL.revokeObjectURL(url);
  }

  elements.refresh.addEventListener('click', refresh);

  elements.swap.addEventListener('click', () => {
    state.swapped = !state.swapped;
    render();
  });

  elements.wrap.addEventListener('click', () => {
    state.wrap = !state.wrap;
    render();
  });

  elements.direction.addEventListener('click', () => {
    state.vertical = !state.vertical;
    render();
  });

  elements.close.addEventListener('click', () => {
    viewer.close();
  });

  elements.copyLeft.addEventListener('click', () => {
    copyText(
      elements.leftContent.value,
      elements.copyLeft,
    );
  });

  elements.copyRight.addEventListener('click', () => {
    copyText(
      elements.rightContent.value,
      elements.copyRight,
    );
  });

  elements.downloadLeft.addEventListener('click', () => {
    const displayed = getDisplayedLeft();

    downloadText(
      displayed.title,
      displayed.result?.content || '',
    );
  });

  elements.downloadRight.addEventListener('click', () => {
    const displayed = getDisplayedRight();

    downloadText(
      displayed.title,
      displayed.result?.content || '',
    );
  });

  doc.addEventListener('keydown', event => {
    if (
      (event.ctrlKey || event.metaKey) &&
      event.key.toLowerCase() === 'r'
    ) {
      event.preventDefault();
      refresh();
      return;
    }

    if (event.key === 'Escape') {
      viewer.close();
    }
  });

  viewer.focus();
  render();
  await refresh();
})();

```