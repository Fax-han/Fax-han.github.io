+++
date = '2026-12-03T12:18:31+08:00'
draft = false
title = '蓝桥云课刷时长'
tags = ["插件", "蓝桥云课","网课时长"]  # 🔴 注意这里一定要用等于号 =
categories=["技术","网课"]
+++
# 前言：

刷glut备赛系统里的时长的，刷视频不自动跳转老是忘记会掉大量时长，这个原理是开不限时长的webide模拟键盘输入来达到刷时长的目的的。

# 教程：

1. 浏览器安装 [Tampermonkey](https://www.tampermonkey.net/)。

2. 打开 Tampermonkey 管理面板 → 「添加新脚本」→ 全选删除默认内容 → 粘贴 `auto-input.user.js` 全文 → `Ctrl+S` 保存。

- 也可以把 `auto-input.user.js` 拖进浏览器窗口，Tampermonkey 会弹出安装页。

3.右键点击`Tampermonkey图标`，选择`"管理扩展程序"(2)`，打开扩展设置。

4.找到并启用`允许用户脚本`切换开关。

`Tips`:三个的数值建议在1000-3000ms之内，也可以自己尝试，能用就行。
- ------

  auto-input.user.js(把这段代码复制到新脚本那里)

```js
// ==UserScript==
// @name         Auto Input Helper · 自动输入助手
// @namespace    local.auto-input-helper
// @version      1.8.7
// @description  通用自动输入：无限循环「清空 → 输入 → 清空 → 继续」，后台/失焦窗口持续运行（不依赖 execCommand 焦点通道）
// @author       local
// @match        *://*/*
// @match        file:///*
// @run-at       document-idle
// @grant        GM_getValue
// @grant        GM_setValue
// ==/UserScript==

(function () {
  'use strict';

  if (window.__AIH_LOADED__) return;
  window.__AIH_LOADED__ = true;

  // 只在顶层窗口注入，避免顶层和 iframe 各出现一个面板
  if (window.top !== window) return;

  /* ---------------- 存储层：GM_* 优先，回退 localStorage ---------------- */

  const HAS_GM = typeof GM_getValue === 'function' && typeof GM_setValue === 'function';
  const LS_PREFIX = 'aih:';
  const KEY_SETTINGS = 'settings';
  const KEY_POS = 'pos';
  const DRAFT_KEY = 'draft:' + (location.host || 'local');

  function storeGet(key, fallback) {
    try {
      if (HAS_GM) {
        const value = GM_getValue(key, undefined);
        return value === undefined ? fallback : value;
      }
      const raw = window.localStorage.getItem(LS_PREFIX + key);
      return raw === null ? fallback : JSON.parse(raw);
    } catch (err) {
      return fallback;
    }
  }

  function storeSet(key, value) {
    try {
      if (HAS_GM) {
        GM_setValue(key, value);
      } else {
        window.localStorage.setItem(LS_PREFIX + key, JSON.stringify(value));
      }
    } catch (err) {
      // 隐私模式等场景下存储不可用，不影响核心输入功能
    }
  }

  /* ---------------- 常量 ---------------- */

  const DEFAULTS = {
    charDelay: 30,
    roundDelay: 0,
    clearDelay: 100,
    maxRounds: 0,
    clearMode: 'instant',
    loopMode: 'clearThenType',
    collapsed: false,
  };

  const ABORT = Symbol('aih-abort');

  /* ---------------- 后台计时器：绕过标签页隐藏时的 setTimeout 节流 ----------------
   * Chrome/Firefox 对隐藏标签页的最小计时器间隔节流至 1000ms，导致 sleep(25) 实际等 1s，
   * 循环近乎冻结。Web Worker 的 setTimeout 不受此限制，切走标签页后精度保持不变。
   * Worker 创建失败时回退到普通 setTimeout（与旧行为一致）。
   */

  let _bgTimerSeq = 0;
  const _bgTimer = (function () {
    try {
      const code = 'self.onmessage=function(e){var d=e.data;setTimeout(function(){self.postMessage(d.id);},d.ms);}';
      const url = URL.createObjectURL(new Blob([code], { type: 'application/javascript' }));
      const worker = new Worker(url);
      URL.revokeObjectURL(url);
      return worker;
    } catch (err) {
      return null;
    }
  })();

  function bgSleepMs(ms) {
    if (!_bgTimer) return new Promise((resolve) => window.setTimeout(resolve, ms));
    _bgTimerSeq += 1;
    const id = _bgTimerSeq;
    return new Promise((resolve) => {
      function onMessage(event) {
        if (event.data === id) {
          _bgTimer.removeEventListener('message', onMessage);
          resolve();
        }
      }
      _bgTimer.addEventListener('message', onMessage);
      _bgTimer.postMessage({ id: id, ms: ms });
    });
  }

  class UserError extends Error {}

  /* ---------------- 后台运行日志（定位失焦卡点用） ---------------- */

  const _t0 = Date.now();
  function logEvent(tag, data) {
    try {
      const line = '[AIH +' + ((Date.now() - _t0) / 1000).toFixed(1) + 's] ' + tag;
      if (data === undefined) console.log(line);
      else console.log(line, data);
    } catch (err) { /* 控制台不可用时忽略 */ }
  }

  window.addEventListener('blur', () => logEvent('WINDOW_BLUR'));
  window.addEventListener('focus', () => logEvent('WINDOW_FOCUS'));
  document.addEventListener('visibilitychange', () =>
    logEvent('VISIBILITY', document.visibilityState));

  function clampInt(value, fallback, min, max) {
    const n = Number(value);
    if (!Number.isFinite(n)) return fallback;
    return Math.min(max, Math.max(min, Math.round(n)));
  }

  /* ---------------- 面板 DOM（Shadow DOM 隔离站点样式） ---------------- */

  const host = document.createElement('div');
  host.id = 'aih-root';
  host.style.cssText = 'position:fixed;z-index:2147483647;';

  const shadow = host.attachShadow({ mode: 'open' });

  shadow.innerHTML = `
    <style>
      * { box-sizing: border-box; }

      .panel {
        --bg: #ffffff;
        --bg-soft: #f3f6fb;
        --text: #1f2937;
        --muted: #6b7280;
        --border: #dbe2ec;
        --primary: #2f6fed;
        --primary-weak: rgba(47, 111, 237, 0.12);
        --danger: #d64545;
        --ok: #1f9d55;
        --warn: #b45309;

        width: 344px;
        background: var(--bg);
        color: var(--text);
        border: 1px solid var(--border);
        border-radius: 12px;
        box-shadow: 0 14px 40px rgba(15, 23, 42, 0.2);
        overflow: hidden;
        font: 13px/1.45 system-ui, -apple-system, "Segoe UI", "Microsoft YaHei", sans-serif;
      }

      @media (prefers-color-scheme: dark) {
        .panel {
          --bg: #1b2130;
          --bg-soft: #232b3d;
          --text: #e6ebf5;
          --muted: #93a1b8;
          --border: #33405a;
          --primary: #6b96ff;
          --primary-weak: rgba(107, 150, 255, 0.16);
          --danger: #ff6b6b;
          --ok: #4ade80;
          --warn: #fbbf24;
          box-shadow: 0 14px 40px rgba(0, 0, 0, 0.45);
        }
      }

      .header {
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: 8px;
        padding: 9px 12px;
        background: var(--bg-soft);
        border-bottom: 1px solid var(--border);
        cursor: move;
        user-select: none;
        touch-action: none;
      }

      .title { font-weight: 600; font-size: 13px; white-space: nowrap; }
      .hint { margin-left: 6px; font-size: 11px; font-weight: 400; color: var(--muted); }
      .header-btns { display: flex; gap: 2px; flex: 0 0 auto; }

      .icon-btn {
        width: 24px;
        height: 24px;
        display: inline-flex;
        align-items: center;
        justify-content: center;
        border: 0;
        border-radius: 6px;
        background: transparent;
        color: var(--muted);
        font-size: 15px;
        line-height: 1;
        cursor: pointer;
      }
      .icon-btn:hover { background: var(--primary-weak); color: var(--primary); }

      .body { padding: 12px; }

      .field { display: flex; flex-direction: column; gap: 4px; margin-bottom: 10px; }
      .field > label { font-size: 12px; color: var(--muted); }

      .grid2 { display: grid; grid-template-columns: 1fr 1fr; gap: 0 10px; }
      .inline { display: flex; gap: 6px; }
      .inline input { flex: 1 1 auto; min-width: 0; }

      input[type="text"],
      input[type="number"],
      textarea,
      select {
        width: 100%;
        padding: 6px 8px;
        border: 1px solid var(--border);
        border-radius: 8px;
        background: var(--bg);
        color: var(--text);
        font: inherit;
        outline: none;
      }
      input[type="text"]:focus,
      input[type="number"]:focus,
      textarea:focus,
      select:focus {
        border-color: var(--primary);
        box-shadow: 0 0 0 3px var(--primary-weak);
      }
      textarea { resize: vertical; min-height: 58px; }

      .btn {
        padding: 6px 10px;
        border: 1px solid var(--border);
        border-radius: 8px;
        background: var(--bg);
        color: var(--text);
        font: inherit;
        font-size: 12px;
        cursor: pointer;
        white-space: nowrap;
      }
      .btn:hover:not(:disabled) { border-color: var(--primary); color: var(--primary); }
      .btn:disabled { opacity: 0.45; cursor: not-allowed; }
      .btn.primary { background: var(--primary); border-color: var(--primary); color: #fff; }
      .btn.primary:hover:not(:disabled) { filter: brightness(1.06); color: #fff; }
      .btn.danger { color: var(--danger); border-color: var(--danger); }
      .btn.danger:hover:not(:disabled) { background: var(--danger); color: #fff; }
      .btn.on { background: var(--primary); border-color: var(--primary); color: #fff; }

      .actions { display: grid; grid-template-columns: repeat(4, 1fr); gap: 6px; margin: 4px 0 10px; }

      .status {
        min-height: 20px;
        padding: 6px 8px;
        border-radius: 8px;
        background: var(--bg-soft);
        color: var(--muted);
        font-size: 12px;
        word-break: break-all;
      }
      .status.run,
      .status.pick { color: var(--primary); }
      .status.paused { color: var(--warn); }
      .status.done { color: var(--ok); }
      .status.error { color: var(--danger); }
    </style>

    <div class="panel">
      <div class="header" id="header">
        <div class="title">自动输入<span class="hint" id="frameTag"></span><span class="hint">Alt+Shift+A</span></div>
        <div class="header-btns">
          <button class="icon-btn" id="diagBtn" type="button" title="输出环境诊断到控制台">诊</button>
          <button class="icon-btn" id="collapseBtn" type="button" title="折叠 / 展开">–</button>
        </div>
      </div>
      <div class="body" id="body">
        <div class="field">
          <label for="selector">目标选择器</label>
          <div class="inline">
            <input id="selector" type="text" spellcheck="false" placeholder="点「选取」或输入 CSS 选择器">
            <button class="btn" id="pickBtn" type="button">选取</button>
          </div>
        </div>
        <div class="field">
          <label for="text">输入文本</label>
          <textarea id="text" rows="3" placeholder="要反复输入的文本，支持多行"></textarea>
        </div>
        <div class="grid2">
          <div class="field">
            <label for="charDelay">字符间隔 (ms)</label>
            <input id="charDelay" type="number" min="0" max="10000" step="10">
          </div>
          <div class="field">
            <label for="roundDelay">轮次间隔 (ms)</label>
            <input id="roundDelay" type="number" min="0" max="600000" step="50">
          </div>
          <div class="field">
            <label for="clearDelay">清空间隔 (ms)</label>
            <input id="clearDelay" type="number" min="0" max="60000" step="10">
          </div>
          <div class="field">
            <label for="maxRounds">循环次数 (0=∞)</label>
            <input id="maxRounds" type="number" min="0" max="1000000" step="1">
          </div>
        </div>
        <div class="field">
          <label for="loopMode">循环方式</label>
          <select id="loopMode">
            <option value="clearThenType">清空 → 输入 → 清空…（先删除再输入）</option>
            <option value="typeThenClear">输入 → 删除 → 输入…（写满后删除；删除方式跟随清空方式）</option>
          </select>
        </div>
        <div class="actions">
          <button class="btn primary" id="startBtn" type="button">开始</button>
          <button class="btn" id="pauseBtn" type="button" disabled>暂停</button>
          <button class="btn" id="stopBtn" type="button" disabled>停止</button>
          <button class="btn danger" id="clearBtn" type="button">一键清除</button>
        </div>
        <div class="status" id="status">就绪</div>
      </div>
    </div>
  `;

  const staleRoot = document.getElementById('aih-root');
  if (staleRoot && staleRoot !== host) staleRoot.remove();

  document.documentElement.appendChild(host);

  const $ = (selector) => shadow.querySelector(selector);

  const header = $('#header');
  const diagBtn = $('#diagBtn');
  const frameTag = $('#frameTag');
  const collapseBtn = $('#collapseBtn');
  const panelBody = $('#body');
  const selectorInput = $('#selector');
  const pickBtn = $('#pickBtn');
  const textInput = $('#text');
  const charDelayInput = $('#charDelay');
  const roundDelayInput = $('#roundDelay');
  const clearDelayInput = $('#clearDelay');
  const maxRoundsInput = $('#maxRounds');
  const loopModeSelect = $('#loopMode');
  const startBtn = $('#startBtn');
  const pauseBtn = $('#pauseBtn');
  const stopBtn = $('#stopBtn');
  const clearBtn = $('#clearBtn');
  const statusEl = $('#status');

  if (window.top !== window) frameTag.textContent = '· 子框架';

  /* ---------------- 设置与草稿 ---------------- */

  let collapsed = false;

  function readSettings() {
    return {
      charDelay: clampInt(charDelayInput.value, DEFAULTS.charDelay, 0, 10000),
      roundDelay: clampInt(roundDelayInput.value, DEFAULTS.roundDelay, 0, 600000),
      clearDelay: clampInt(clearDelayInput.value, DEFAULTS.clearDelay, 0, 60000),
      maxRounds: clampInt(maxRoundsInput.value, DEFAULTS.maxRounds, 0, 1000000),
      // 清空方式固定为瞬时；已移除逐字退格选项
      clearMode: 'instant',
      loopMode: loopModeSelect.value === 'typeThenClear' ? 'typeThenClear' : 'clearThenType',
    };
  }

  function saveSettings() {
    const settings = readSettings();
    settings.collapsed = collapsed;
    storeSet(KEY_SETTINGS, settings);
  }

  function setCollapsed(value) {
    collapsed = Boolean(value);
    panelBody.style.display = collapsed ? 'none' : '';
    collapseBtn.textContent = collapsed ? '+' : '–';
  }

  let draftTimer = 0;

  function saveDraftNow() {
    window.clearTimeout(draftTimer);
    storeSet(DRAFT_KEY, {
      selector: selectorInput.value.trim(),
      text: textInput.value,
    });
  }

  function scheduleSaveDraft() {
    window.clearTimeout(draftTimer);
    draftTimer = window.setTimeout(saveDraftNow, 300);
  }

  function applySavedState() {
    const saved = Object.assign({}, DEFAULTS, storeGet(KEY_SETTINGS, {}));

    charDelayInput.value = String(clampInt(saved.charDelay, DEFAULTS.charDelay, 0, 10000));
    roundDelayInput.value = String(clampInt(saved.roundDelay, DEFAULTS.roundDelay, 0, 600000));
    clearDelayInput.value = String(clampInt(saved.clearDelay, DEFAULTS.clearDelay, 0, 60000));
    maxRoundsInput.value = String(clampInt(saved.maxRounds, DEFAULTS.maxRounds, 0, 1000000));
    // 旧版 typeBackspace 迁移为「输入→删除」（清空方式统一为瞬时）
    loopModeSelect.value =
      saved.loopMode === 'typeThenClear' || saved.loopMode === 'typeBackspace'
        ? 'typeThenClear'
        : 'clearThenType';

    const draft = storeGet(DRAFT_KEY, null);
    if (draft && typeof draft === 'object') {
      if (typeof draft.selector === 'string') selectorInput.value = draft.selector;
      if (typeof draft.text === 'string') textInput.value = draft.text;
    }

    setCollapsed(Boolean(saved.collapsed));

    const savedPos = storeGet(KEY_POS, null);
    const defaultLeft = Math.max(8, window.innerWidth - 368);
    const defaultTop = Math.max(8, window.innerHeight - 560);
    let left = savedPos && Number.isFinite(savedPos.left) ? savedPos.left : defaultLeft;
    let top = savedPos && Number.isFinite(savedPos.top) ? savedPos.top : defaultTop;
    left = Math.min(left, Math.max(8, window.innerWidth - 120));
    top = Math.min(top, Math.max(8, window.innerHeight - 60));
    host.style.left = left + 'px';
    host.style.top = top + 'px';
  }

  /* ---------------- 状态与按钮 ---------------- */

  function setStatus(text, kind) {
    statusEl.textContent = text;
    statusEl.className = 'status' + (kind ? ' ' + kind : '');
  }

  function setRunning(running) {
    startBtn.disabled = running;
    pauseBtn.disabled = !running;
    stopBtn.disabled = !running;
    if (!running) pauseBtn.textContent = '暂停';
  }

  /* ---------------- 目标元素与写入原语 ---------------- */

  const NON_TEXT_INPUT_TYPES = new Set([
    'button', 'checkbox', 'color', 'file', 'hidden', 'image',
    'radio', 'range', 'reset', 'submit',
  ]);

  function editableKind(el) {
    if (!el || !(el instanceof Element) || !el.isConnected) return null;
    if (el.tagName === 'TEXTAREA') return 'textarea';
    if (el.tagName === 'INPUT') {
      const type = (el.getAttribute('type') || 'text').toLowerCase();
      if (NON_TEXT_INPUT_TYPES.has(type)) return null;
      return 'input';
    }
    if (el.isContentEditable) return 'editable';
    return null;
  }

  /* ---------------- 编辑器适配（Monaco / CodeMirror 5/6 / Ace） ---------------- */

  const EDITOR_SELECTORS = '.monaco-editor, .CodeMirror, .cm-editor, .ace_editor';

  function editorContainerOf(el) {
    if (!el || !(el instanceof Element)) return null;
    return el.closest(EDITOR_SELECTORS);
  }

  function editorTypeOf(container) {
    if (!container || !container.classList) return null;
    if (container.classList.contains('monaco-editor')) return 'monaco';
    if (container.classList.contains('CodeMirror')) return 'cm5';
    if (container.classList.contains('cm-editor')) return 'cm6';
    if (container.classList.contains('ace_editor')) return 'ace';
    return null;
  }

  function editorSurface(type, container) {
    if (type === 'cm6') return container.querySelector('.cm-content') || container;
    if (type === 'ace') {
      return container.querySelector('textarea.ace_text-input') || container.querySelector('textarea') || container;
    }
    return container.querySelector('textarea') || container;
  }

  function resolveEditor(target) {
    const container = editorContainerOf(target);
    if (!container) return null;
    const type = editorTypeOf(container);
    if (!type) return null;
    return { type: type, container: container, surface: editorSurface(type, container) };
  }

  function editorLabel(type) {
    if (type === 'monaco') return 'Monaco';
    if (type === 'cm5') return 'CodeMirror 5';
    if (type === 'cm6') return 'CodeMirror 6';
    if (type === 'ace') return 'Ace';
    return '编辑器';
  }

  function focusElement(el) {
    try {
      el.focus();
    } catch (err) {
      // 元素不可聚焦时忽略
    }
  }

  function getAceEditor(container) {
    if (container && container.env && container.env.editor) return container.env.editor;
    try {
      if (window.ace && typeof window.ace.edit === 'function') return window.ace.edit(container);
    } catch (err) {
      // 忽略
    }
    return null;
  }

  function getMonacoModel(container) {
    const handle = getMonacoEditor(container);
    if (!handle) return null;
    if (typeof handle.getModel === 'function') {
      try {
        const model = handle.getModel();
        if (model && typeof model.getValue === 'function') return model;
      } catch (err) {
        // 编辑器已销毁等情况
      }
      return null;
    }
    // handle 本身就是模型对象（裸模型直搜的结果）
    return typeof handle.setValue === 'function' ? handle : null;
  }

  // 页面未暴露 window.monaco 时，从 React Fiber / Vue 实例里找回 Monaco 编辑器对象。
  // 关键点：Monaco 自己创建的 .monaco-editor 节点不在 React 树里，fiber 挂在外层包装节点上，
  // 因此必须沿 DOM 祖先链向上找带 fiber 的节点，再沿 fiber.return 向上找持有编辑器引用的组件。
  const editorDiscoveryCache = new WeakMap();

  // Monaco 编辑器实例：有 getModel，另有 setValue / executeEdits / getValue 之一
  function isEditorLike(value) {
    return !!value && typeof value === 'object' &&
      typeof value.getModel === 'function' &&
      (typeof value.setValue === 'function' ||
        typeof value.executeEdits === 'function' ||
        typeof value.getValue === 'function');
  }

  // Monaco 文本模型：getValue + setValue 即可完成同步清空/写入
  function isModelLike(value) {
    return !!value && typeof value === 'object' &&
      typeof value.getValue === 'function' && typeof value.setValue === 'function';
  }

  function searchEditorObject(value, depth, seen, budget, predicate, validator) {
    if (!value || budget.count > 12000 || depth < 0) return null;
    if (typeof value !== 'object' && typeof value !== 'function') return null;
    if (value instanceof Node) return null;
    if (seen.has(value)) return null;
    seen.add(value);
    budget.count += 1;
    if (predicate(value) && (!validator || validator(value))) return value;

    let keys;
    try {
      keys = Object.keys(value);
    } catch (err) {
      return null;
    }
    for (let i = 0; i < keys.length && i < 50; i += 1) {
      const key = keys[i];
      if (key === 'window' || key === 'document' || key === 'parent' || key === 'top' || key === 'self' || key === 'ownerDocument') continue;
      let child;
      try {
        child = value[key];
      } catch (err) {
        continue;
      }
      const found = searchEditorObject(child, depth - 1, seen, budget, predicate, validator);
      if (found) return found;
    }
    return null;
  }

  function fiberSlots(fiber) {
    return [fiber.memoizedProps, fiber.memoizedState, fiber.stateNode];
  }

  // React hooks 是链表（fiber.memoizedState → .next → .next…），
  // 编辑器实例常存在某个 hook 的 .memoizedState 里，深度受限的通用搜索经常够不到，沿链迭代。
  function searchFiberHooks(fiber, seen, budget, predicate, validator) {
    let hook;
    try { hook = fiber.memoizedState; } catch (err) { return null; }
    for (let hops = 0; hook && typeof hook === 'object' && hops < 80 && budget.count < 12000; hops += 1) {
      const found = searchEditorObject(hook.memoizedState, 6, seen, budget, predicate, validator);
      if (found) return found;
      if (!('next' in hook)) break;
      hook = hook.next;
    }
    return null;
  }

  function searchFiberSubtree(fiber, maxNodes, seen, budget, predicate, validator) {
    const queue = [];
    let cursor = fiber;
    while (cursor && budget.count < 12000 && queue.length < maxNodes) {
      const slots = fiberSlots(cursor);
      for (let s = 0; s < slots.length; s += 1) {
        const found = searchEditorObject(slots[s], 6, seen, budget, predicate, validator);
        if (found) return found;
      }
      if (cursor.child) queue.push(cursor.child);
      if (cursor.sibling) queue.push(cursor.sibling);
      cursor = queue.shift();
    }
    return null;
  }

  function reactFiberOf(node) {
    if (!node || node.nodeType !== 1) return null;
    let keys;
    try {
      keys = Object.keys(node);
    } catch (err) {
      return null;
    }
    for (let i = 0; i < keys.length; i += 1) {
      const key = keys[i];
      if (key.indexOf('__reactFiber$') === 0 || key.indexOf('__reactInternalInstance$') === 0 || key.indexOf('__reactContainer$') === 0) {
        return node[key];
      }
    }
    return null;
  }

  // 校验候选编辑器确实属于目标容器（页面可能有多个 Monaco）
  function monacoDomValidator(container) {
    return function (candidate) {
      try {
        if (typeof candidate.getDomNode !== 'function') return true;
        const node = candidate.getDomNode();
        if (!node) return true;
        return node === container || container.contains(node) || node.contains(container);
      } catch (err) {
        return false;
      }
    };
  }

  function findEditorViaFramework(container, validator, allowModels) {
    const seen = new WeakSet();
    const budget = { count: 0 };

    // 第一遍：找编辑器实例（可用 DOM 归属校验）
    let node = container;
    for (let up = 0; node && node.nodeType === 1 && up < 30; up += 1, node = node.parentElement) {
      try {
        let fiber = reactFiberOf(node);
        let level = 0;
        while (fiber && level < 60 && budget.count < 12000) {
          const slots = fiberSlots(fiber);
          for (let s = 0; s < slots.length; s += 1) {
            const found = searchEditorObject(slots[s], 8, seen, budget, isEditorLike, validator);
            if (found) return found;
          }
          // hooks 链表迭代（比槽位深度搜索更能覆盖 useState/useRef 里的编辑器引用）
          const hookFound = searchFiberHooks(fiber, seen, budget, isEditorLike, validator);
          if (hookFound) return hookFound;
          const childFound = searchFiberSubtree(fiber.child, 120, seen, budget, isEditorLike, validator);
          if (childFound) return childFound;
          fiber = fiber.return;
          level += 1;
        }
        const vue = node.__vue__ || node.__vueParentComponent;
        if (vue) {
          const found = searchEditorObject(vue, 8, seen, budget, isEditorLike, validator);
          if (found) return found;
        }
      } catch (err) {
        // 忽略
      }
    }

    // 最后手段：认领裸模型对象。模型无法校验 DOM 归属，
    // 只在页面只有一个 Monaco 编辑器时启用，避免清错编辑器。
    if (!allowModels) return null;
    let monacoCount = 0;
    try {
      monacoCount = document.querySelectorAll('.monaco-editor').length;
    } catch (err) {
      return null;
    }
    if (monacoCount !== 1) return null;

    node = container;
    for (let up = 0; node && node.nodeType === 1 && up < 30; up += 1, node = node.parentElement) {
      try {
        let fiber = reactFiberOf(node);
        let level = 0;
        while (fiber && level < 60 && budget.count < 12000) {
          const slots = fiberSlots(fiber);
          for (let s = 0; s < slots.length; s += 1) {
            const found = searchEditorObject(slots[s], 8, seen, budget, isModelLike, null);
            if (found) return found;
          }
          const hookFound = searchFiberHooks(fiber, seen, budget, isModelLike, null);
          if (hookFound) return hookFound;
          fiber = fiber.return;
          level += 1;
        }
        const vue = node.__vue__ || node.__vueParentComponent;
        if (vue) {
          const found = searchEditorObject(vue, 8, seen, budget, isModelLike, null);
          if (found) return found;
        }
      } catch (err) {
        // 忽略
      }
    }
    return null;
  }

  function getMonacoEditor(container) {
    if (!container) return null;
    if (editorDiscoveryCache.has(container)) return editorDiscoveryCache.get(container);

    let found = null;

    // 路径 1：window.monaco 全局（标准暴露方式）
    try {
      const monaco = window.monaco;
      if (monaco && monaco.editor && typeof monaco.editor.getEditors === 'function') {
        const editors = monaco.editor.getEditors();
        for (let i = 0; i < editors.length; i += 1) {
          const ed = editors[i];
          const node = ed.getDomNode ? ed.getDomNode() : null;
          if (node && (node === container || container.contains(node) || node.contains(container))) {
            found = ed;
            break;
          }
        }
      }
    } catch (err) { /* 忽略 */ }

    // 路径 2：React Fiber / Vue 实例搜索
    if (!found) found = findEditorViaFramework(container, monacoDomValidator(container), true);

    // 路径 3：扫描 window 全局变量——站点可能把编辑器挂在自定义属性上（如 window.editor / window._editor 等）
    if (!found) {
      const validator = monacoDomValidator(container);
      const seen = new WeakSet();
      const budget = { count: 0 };
      try {
        const keys = Object.keys(window);
        for (let i = 0; i < keys.length && !found && budget.count < 6000; i += 1) {
          const key = keys[i];
          if (key === 'window' || key === 'self' || key === 'top' || key === 'parent' || key === 'frames') continue;
          let val;
          try { val = window[key]; } catch (err) { continue; }
          if (!val || typeof val !== 'object') continue;
          // 先试 isEditorLike（有 getModel），再试 isModelLike（直接是模型）
          const e = searchEditorObject(val, 4, seen, budget, isEditorLike, validator);
          if (e) { found = e; break; }
        }
      } catch (err) { /* 忽略 */ }
    }

    // 路径 4：Monaco 内部注册表——有些版本把编辑器存在 _themeService / _modelService 等 service 里，
    //          也有版本把所有 editor 实例挂在 standaloneGlobalServices 或 StaticServices 上。
    if (!found) {
      try {
        // Monaco ≥ 0.21 的 standalone 模式：editor 实例存在 _codeEditorService._editors（Map）
        const validator = monacoDomValidator(container);
        const seen = new WeakSet();
        const budget = { count: 0 };
        // 枚举 container 的 DOM 属性，Monaco 在节点上附加 __monacoWidget__ / _monacoWidget
        const domKeys = Object.keys(container);
        for (let i = 0; i < domKeys.length && !found; i += 1) {
          if (domKeys[i].indexOf('__monaco') !== 0 && domKeys[i].indexOf('_monaco') !== 0) continue;
          let val;
          try { val = container[domKeys[i]]; } catch (err) { continue; }
          const e = searchEditorObject(val, 6, seen, budget, isEditorLike, validator);
          if (e) { found = e; }
        }
      } catch (err) { /* 忽略 */ }
    }

    if (found) editorDiscoveryCache.set(container, found);
    return found;
  }

  /* -------- 后台写入通道（Monaco 检查 isTrusted，以下三条路绕过） --------
   *
   * 通道 A：合成 focus 事件
   *   Monaco 的 TextAreaInput 维护 _hasFocus 状态，只要收到 focus 事件就设为 true，
   *   之后处理 input 事件时不再要求 isTrusted。派发 focus 到 textarea，
   *   Monaco 就会接受后续的 nativeSet + input 事件。
   *
   * 通道 B：beforeinput insertText
   *   Monaco 0.26+ 的 beforeinput 处理器只读 e.data，不检查 e.isTrusted，
   *   可直接在 textarea 上派发合成 beforeinput 实现写入。
   *
   * 通道 C：ClipboardEvent paste
   *   Monaco 的 paste 处理器只读 e.clipboardData，不检查 e.isTrusted，
   *   可用自定义 DataTransfer 携带 text/plain 数据。
   *   paste 在当前光标处插入，不替换全部内容；主要用于 TYPE 路径。
   */

  function armMonacoFocus(surface) {
    // 让 Monaco 的 TextAreaInput 以为 textarea 获得了焦点，
    // 从而在后续 input 事件中不跳过 isTrusted 检查。
    try {
      surface.dispatchEvent(new FocusEvent('focus', { bubbles: false, cancelable: false }));
    } catch (err) { /* 忽略 */ }
  }

  function tryBeforeInputInsert(surface, text) {
    // 返回 true 表示事件已派发（Monaco 是否实际处理需运行时验证）
    try {
      const ev = new InputEvent('beforeinput', {
        bubbles: true, cancelable: true,
        inputType: 'insertText',
        data: text,
      });
      surface.dispatchEvent(ev);
      return true;
    } catch (err) {
      return false;
    }
  }

  function tryPasteInsert(surface, text) {
    // ClipboardEvent.paste：Monaco 的 paste 处理器只读 clipboardData，不检查 isTrusted
    try {
      const dt = new DataTransfer();
      dt.setData('text/plain', text);
      const ev = new ClipboardEvent('paste', {
        bubbles: true, cancelable: true,
        clipboardData: dt,
      });
      surface.dispatchEvent(ev);
      return true;
    } catch (err) {
      return false;
    }
  }

  async function insertTextViaDom(surface, text, getLen) {
    // execCommand('insertText') 需要文档真实持有焦点；窗口切走后虽然 activeElement 还在，
    // 但 document.hasFocus() 为 false，execCommand 可能返回 true 却什么都不做（静默失败）。
    if (document.hasFocus()) {
      focusElement(surface);
      let ok = false;
      try {
        ok = document.execCommand('insertText', false, text);
      } catch (err) {
        ok = false;
      }
      if (ok) return;
    }

    // 失焦时逐条尝试三条不检查 isTrusted 的通道；
    // 每尝试一条就校验内容是否增长，成功即停，避免三条都生效导致文字重复。
    const before = getLen ? getLen() : -1;
    const worked = () => {
      if (!getLen) return false;
      return getLen() > before;
    };

    // 通道 A：先合成 focus 让 Monaco 认为 textarea 有焦点，再走 nativeSet + input
    armMonacoFocus(surface);
    if (surface.tagName === 'TEXTAREA' || surface.tagName === 'INPUT') {
      const proto = surface.tagName === 'TEXTAREA' ? HTMLTextAreaElement.prototype : HTMLInputElement.prototype;
      const descriptor = Object.getOwnPropertyDescriptor(proto, 'value');
      const next = (surface.value || '') + text;
      if (descriptor && descriptor.set) descriptor.set.call(surface, next);
      else surface.value = next;
      fireInput(surface, 'insertText');
    } else if (surface.isContentEditable) {
      surface.textContent = (surface.textContent || '') + text;
      fireInput(surface, 'insertText');
    }
    if (worked()) return;
    if (getLen) await bgSleepMs(90);

    // 通道 B：beforeinput insertText（Monaco 0.26+ 不检查 isTrusted）
    tryBeforeInputInsert(surface, text);
    if (worked()) return;
    if (getLen) await bgSleepMs(90);

    // 通道 C：ClipboardEvent paste（Monaco paste 处理器不检查 isTrusted）
    tryPasteInsert(surface, text);
  }

  function makeKeyEvent(type, options) {
    let event;
    try {
      event = new KeyboardEvent(type, options);
    } catch (err) {
      event = new Event(type, { bubbles: true, cancelable: true });
    }
    // Chromium 不读取 init 里的 keyCode，覆盖为旧版属性以兼容编辑器的键位判断
    try {
      Object.defineProperty(event, 'keyCode', { get: function () { return options.keyCode; } });
      Object.defineProperty(event, 'which', { get: function () { return options.keyCode; } });
    } catch (err) {
      // 无法覆盖时保持原样
    }
    return event;
  }

  function dispatchKey(el, key, keyCode, ctrl) {
    const codeMap = { a: 'KeyA', Backspace: 'Backspace', Delete: 'Delete', End: 'End', Home: 'Home' };
    const code = codeMap[key] || 'Delete';
    const options = {
      key: key,
      code: code,
      keyCode: keyCode,
      which: keyCode,
      bubbles: true,
      cancelable: true,
      ctrlKey: Boolean(ctrl),
      metaKey: Boolean(ctrl),
      shiftKey: false,
      altKey: false,
    };
    el.dispatchEvent(makeKeyEvent('keydown', options));
    el.dispatchEvent(makeKeyEvent('keyup', options));
  }

  // 读取编辑区当前内容长度（忽略零宽占位符），用于校验清空是否真正完成
  const ZERO_WIDTH_CODES = [0x200b, 0x200c, 0x200d, 0xfeff];

  function stripZeroWidth(text) {
    return Array.from(String(text))
      .filter((ch) => ZERO_WIDTH_CODES.indexOf(ch.charCodeAt(0)) < 0)
      .join('');
  }

  // 后台专用真值：只读 view-lines（Monaco 渲染状态）。
  // textarea 的值是我们自己写的，不代表模型状态；后台校验必须用渲染结果。
  // 页面完全隐藏时渲染冻结（rAF 停止），此时返回 -1 表示不可验证。
  function viewOnlyLength(editor) {
    if (document.hidden) return -1;
    let lines = editor.container.querySelectorAll('.view-lines > .view-line');
    if (!lines.length) lines = editor.container.querySelectorAll('.view-line');
    let viewLen = 0;
    for (let i = 0; i < lines.length; i += 1) {
      viewLen += stripZeroWidth(lines[i].textContent || '').length;
    }
    return viewLen;
  }

  function editorTextLength(editor) {
    const surface = editor.surface || editor.container;
    if (editor.type === 'monaco') {
      // 页面隐藏时 Monaco 渲染冻结，view-lines 停在旧值；优先用模型值，无模型时用 textarea 值
      if (document.hidden) {
        try {
          const h = getMonacoEditor(editor.container);
          const m = h && typeof h.getModel === 'function' ? h.getModel() : h;
          if (m && typeof m.getValue === 'function') return stripZeroWidth(m.getValue()).length;
        } catch (err) { /* 忽略 */ }
        return surface && typeof surface.value === 'string' ? stripZeroWidth(surface.value).length : 0;
      }
      const taLen = surface && typeof surface.value === 'string'
        ? stripZeroWidth(surface.value).length
        : 0;
      let lines = editor.container.querySelectorAll('.view-lines > .view-line');
      if (!lines.length) lines = editor.container.querySelectorAll('.view-line');
      if (!lines.length) return taLen; // 视图未渲染（编辑器隐藏）时以隐藏 textarea 为准
      let viewLen = 0;
      for (let i = 0; i < lines.length; i += 1) {
        viewLen += stripZeroWidth(lines[i].textContent || '').length;
      }
      return Math.max(taLen, viewLen);
    }
    if (surface && typeof surface.value === 'string') {
      return stripZeroWidth(surface.value).length;
    }
    return stripZeroWidth(surface.textContent || '').length;
  }

  async function clearEditor(editor, token, settings, round) {
    if (editor.type === 'cm5') {
      const cm = editor.container.CodeMirror;
      if (cm && typeof cm.setValue === 'function') {
        cm.setValue('');
        setStatus('第 ' + round + ' 轮：已清空 CodeMirror 5', 'run');
        return;
      }
    }
    if (editor.type === 'ace') {
      const aceEditor = getAceEditor(editor.container);
      if (aceEditor && typeof aceEditor.setValue === 'function') {
        aceEditor.setValue('', -1);
        setStatus('第 ' + round + ' 轮：已清空 Ace', 'run');
        return;
      }
    }
    if (editor.type === 'monaco') {
      const tryClearModel = (model) => {
        if (!model || typeof model.setValue !== 'function') return false;
        model.setValue('');
        if (typeof model.getValue === 'function' && model.getValue() !== '') return false;
        setStatus('第 ' + round + ' 轮：已清空 Monaco', 'run');
        return true;
      };
      try {
        const handle = getMonacoEditor(editor.container);
        const model = handle && typeof handle.getModel === 'function' ? handle.getModel() : handle;
        if (tryClearModel(model)) return;
      } catch (err) {
        editorDiscoveryCache.delete(editor.container);
      }
      if (tryClearModel(getMonacoModel(editor.container))) return;
    }

    let surface = editor.surface || editor.container;
    focusElement(surface);

    if (surface.isContentEditable) {
      for (let attempt = 0; attempt < 3; attempt += 1) {
        if (editorTextLength(editor) === 0) return;
        const selection = window.getSelection();
        const range = document.createRange();
        range.selectNodeContents(surface);
        selection.removeAllRanges();
        selection.addRange(range);
        let ok = false;
        try {
          ok = document.execCommand('delete');
        } catch (err) {
          ok = false;
        }
        if (!ok) {
          surface.textContent = '';
          fireInput(surface, 'deleteContentBackward');
          return;
        }
        await sleep(60, token);
      }
      surface.textContent = '';
      fireInput(surface, 'deleteContentBackward');
      return;
    }

    // 隐藏 textarea：多通道清空。编辑器响应是异步的，必须校验内容确实清空后才能开始输入，
    // 否则会在残留文本上叠加。
    // 整个清空流程最多重试 3 个大循环：中途站点弹窗/焦点抢占/编辑器短暂失焦，
    // 都会表现为「按键无响应」，重新聚焦后往往能恢复。
    const bruteSweep = async (key, keyCode, ctrl, maxOps, label) => {
      let ops = 0;
      let lastLen = editorTextLength(editor);
      let stalled = 0;
      while (ops < maxOps) {
        const len = editorTextLength(editor);
        if (len === 0) return true;
        if (len >= lastLen) {
          stalled += 1;
          if (stalled >= 10) return false;
        } else {
          stalled = 0;
        }
        lastLen = len;
        for (let burst = 0; burst < 25 && ops < maxOps; burst += 1, ops += 1) {
          dispatchKey(surface, key, keyCode, ctrl);
        }
        if (ops % 250 === 0) {
          setStatus('第 ' + round + ' 轮：' + label + '（已发送 ' + ops + ' 次删除，剩 ' + len + ' 字符）…', 'run');
        }
        await sleep(20, token);
      }
      return editorTextLength(editor) === 0;
    };

    let channelDead = false;

    // 单次清空尝试：后台/失焦时直接走 value 同步通道；前台走键盘快路径 → 暴力通道 → 浏览器级通道。
    // 返回 true 表示内容已清空。
    const runClearCycle = async () => {
      // 窗口不置顶（document.hasFocus() === false）时：
      // - 合成键盘事件被 Monaco 的焦点门控忽略（editorTextFocus 不成立）
      // - execCommand / select() 需要真实文档焦点，同样失效
      // 唯一可靠通道是 nativeSet：直接置空隐藏 textarea 并触发 input 事件，
      // Monaco 的 textAreaInput 处理器计算 diff 后同步模型——完全不需要焦点。
      const bg = document.hidden || !document.hasFocus();

      if (bg) {
        // 先合成 focus 让 Monaco 进入 hasFocus 状态（键位门控与命令上下文随之生效）
        armMonacoFocus(surface);
        await sleep(40, token);

        // 页面完全隐藏时渲染冻结（rAF 停止），view-lines 无法作为真值，
        // 固定节奏发模型级删除键 + textarea 置空，信任按序消化
        if (document.hidden) {
          for (let i = 0; i < 40; i += 1) {
            dispatchKey(surface, 'Backspace', 8, false);
          }
          await sleep(150, token);
          for (let i = 0; i < 3; i += 1) {
            nativeSet(surface, '');
            await sleep(150, token);
          }
          return true;
        }

        // 可见但失焦：模型级清空。paste 写入后光标在文本末尾，
        // 连发 Backspace（Monaco 的 deleteLeft 命令直接改模型，不经过 textarea diff），
        // 每批后轮询 view-lines 确认长度下降，删到 0 为止。
        for (let attempt = 0; attempt < 4; attempt += 1) {
          let prev = -1;
          let stalled = 0;
          while (stalled < 6) {
            const v = viewOnlyLength(editor);
            if (v === 0) return true;
            if (v === prev) stalled += 1;
            else { stalled = 0; prev = v; }
            for (let k = 0; k < 10; k += 1) {
              dispatchKey(surface, 'Backspace', 8, false);
            }
            await sleep(70, token);
          }
          // Backspace 通道停滞：兜底走 textarea diff 置空（对 textarea 同步过的内容有效）
          logEvent('BG_CLEAR_KEY_STALL', { round, attempt, view: viewOnlyLength(editor), ta: surface.value });
          nativeSet(surface, '');
          for (let t = 0; t < 10; t += 1) {
            await sleep(80, token);
            if (viewOnlyLength(editor) === 0) return true;
          }
        }
        // 多轮重试仍未确认：信任已删除（Monaco 异步消化），继续流程
        return true;
      }

      focusElement(surface);
      await sleep(30, token);

      // 快路径：Ctrl+End 到底 → Ctrl+A 全选 → Backspace
      dispatchKey(surface, 'End', 35, true);
      await sleep(40, token);
      for (let attempt = 0; attempt < 3; attempt += 1) {
        if (editorTextLength(editor) === 0) return true;
        dispatchKey(surface, 'a', 65, true);
        await sleep(50, token);
        dispatchKey(surface, 'Backspace', 8, false);
        await sleep(80, token);
      }
      if (editorTextLength(editor) === 0) return true;

      // 按键通道探测：单次 Backspace 必须让长度下降，否则视为通道无响应
      const before = editorTextLength(editor);
      dispatchKey(surface, 'Backspace', 8, false);
      await sleep(80, token);
      const after = editorTextLength(editor);
      if (after < before) {
        channelDead = false;

        // 暴力通道：从尾部逐字 Backspace；删不动再从开头逐字 Delete
        let clearedKeys = await bruteSweep('Backspace', 8, false, 20000, '逐字清空中');
        if (!clearedKeys) {
          dispatchKey(surface, 'Home', 36, true);
          await sleep(30, token);
          clearedKeys = await bruteSweep('Delete', 46, false, 20000, '正向逐字清空中');
        }
        if (clearedKeys || editorTextLength(editor) === 0) return true;
      } else {
        channelDead = true;
      }

      // 通道 4：浏览器级清空——与逐字输入同一通道（execCommand + input 事件同步进模型），
      // 不经过 Monaco 的键位/焦点门控。keys 被拦或焦点上下文失效时仍可工作。
      let stalled4 = 0;
      let lastLen4 = editorTextLength(editor);
      for (let ops4 = 0; ops4 < 300 && stalled4 < 6; ops4 += 1) {
        if (editorTextLength(editor) === 0) return true;
        focusElement(surface);
        try {
          if (typeof surface.select === 'function') surface.select();
          try { document.execCommand('selectAll'); } catch (err) { /* 忽略 */ }
          try { document.execCommand('delete'); } catch (err) { /* 忽略 */ }
          await sleep(30, token);
          if (editorTextLength(editor) >= lastLen4) {
            nativeSet(surface, '');
            await sleep(40, token);
          }
        } catch (err) {
          // 忽略
        }
        const len2 = editorTextLength(editor);
        if (len2 >= lastLen4) stalled4 += 1;
        else stalled4 = 0;
        lastLen4 = len2;
        if (ops4 % 20 === 0 && lastLen4 > 0) {
          setStatus('第 ' + round + ' 轮：浏览器级清空中（剩 ' + lastLen4 + ' 字符）…', 'run');
        }
      }
      return editorTextLength(editor) === 0;
    };

    // 重新按选择器解析目标（站点可能中途重建/切换了编辑器）
    const refreshTarget = async () => {
      try {
        const el = resolveTarget();
        const fresh = resolveEditor(el);
        if (fresh) {
          editor = fresh;
          surface = fresh.surface || fresh.container;
        }
      } catch (err) {
        // 解析失败沿用原目标
      }
    };

    for (let cycle = 0; cycle < 3; cycle += 1) {
      if (editorTextLength(editor) === 0) return;
      if (cycle > 0) {
        setStatus('第 ' + round + ' 轮：清空未完成，重新聚焦后重试（' + (cycle + 1) + '/3）…', 'paused');
        await sleep(500, token);
        await refreshTarget();
      }
      if (await runClearCycle()) return;
    }

    // 三个循环都失败：大概率触发站点的内容变更频率限制（滚动窗口），长等待后做最后一次尝试
    if (editorTextLength(editor) !== 0) {
      setStatus('第 ' + round + ' 轮：疑似站点频率限制，等待 30 秒后最后尝试一次（可点「停止」跳过）…', 'paused');
      await sleep(30000, token);
      if (editorTextLength(editor) === 0) return;
      await refreshTarget();
      if (await runClearCycle()) return;
    }

    if (editorTextLength(editor) !== 0) {
      const locked = surface.disabled || surface.readOnly;
      try {
        let lines = editor.container.querySelectorAll('.view-lines > .view-line');
        if (!lines.length) lines = editor.container.querySelectorAll('.view-line');
        console.warn('[AIH-CLEAR-FAIL]', JSON.stringify({
          length: editorTextLength(editor),
          taLen: surface && typeof surface.value === 'string' ? surface.value.length : -1,
          viewLines: lines.length,
          firstLine: lines.length ? String(lines[0].textContent || '').slice(0, 60) : '',
          disabled: Boolean(surface.disabled),
          readOnly: Boolean(surface.readOnly),
          activeElement: document.activeElement
            ? document.activeElement.tagName + '.' + String(document.activeElement.className || '').slice(0, 40)
            : null,
        }));
      } catch (err) {
        // 控制台不可用时忽略
      }
      if (locked) {
        throw new UserError('编辑器已被站点禁用/锁定（disabled 或 readOnly），本轮已中止');
      }
      if (!surface.isConnected) {
        throw new UserError('目标编辑器已被站点从页面移除/重建（原节点游离），请重新「选取」后再试，本轮已中止');
      }
      if (editor.container.getClientRects().length === 0) {
        throw new UserError('目标编辑器当前不可见（可能切换了标签页/面板），本轮已中止');
      }
      if (channelDead) {
        throw new UserError('清空失败（剩 ' + editorTextLength(editor) + ' 字符）：按键通道无响应，可能被站点弹窗抢占焦点或编辑器被锁定，本轮已中止');
      }
      throw new UserError('清空失败（剩 ' + editorTextLength(editor) + ' 字符）：删除停滞，本轮已中止，未在残留内容上继续输入');
    }
  }

  async function typeInEditor(editor, text, token, settings, round) {
    const chars = Array.from(text);
    const total = chars.length;
    const surface = editor.surface || editor.container;

    let setValue = null;
    if (editor.type === 'cm5') {
      const cm = editor.container.CodeMirror;
      if (cm && typeof cm.setValue === 'function') {
        setValue = function (value) { cm.setValue(value); };
      }
    } else if (editor.type === 'ace') {
      const aceEditor = getAceEditor(editor.container);
      if (aceEditor && typeof aceEditor.setValue === 'function') {
        setValue = function (value) { aceEditor.setValue(value, -1); };
      }
    } else if (editor.type === 'monaco') {
      let handle = null;
      try {
        handle = getMonacoEditor(editor.container);
      } catch (err) {
        handle = null;
      }
      let model = handle && typeof handle.getModel === 'function' ? handle.getModel() : handle;
      if (!model || typeof model.setValue !== 'function') {
        model = getMonacoModel(editor.container);
      }
      if (model && typeof model.setValue === 'function') {
        // 优先用 executeEdits（不需要焦点，能在后台正确写入）；
        // 只有在 handle 是编辑器实例（有 executeEdits）时才用，否则退回 model.setValue。
        if (handle && handle !== model && typeof handle.executeEdits === 'function') {
          setValue = function (value) {
            try {
              const m = handle.getModel();
              if (!m) { model.setValue(value); return; }
              const fullRange = m.getFullModelRange();
              handle.executeEdits('aih', [{ range: fullRange, text: value, forceMoveMarkers: true }]);
            } catch (err) {
              model.setValue(value);
            }
          };
        } else {
          setValue = function (value) { model.setValue(value); };
        }
      }
    }

    if (setValue) {
      logEvent('TYPE_VIA_MODEL', { round, hasFocus: document.hasFocus() });
      if (settings.charDelay <= 0) {
        setValue(text);
        setStatus('第 ' + round + ' 轮：已写入 ' + total + ' 字符（' + editorLabel(editor.type) + '）', 'run');
        return;
      }
      let acc = '';
      for (let i = 0; i < total; i += 1) {
        await pauseGate(token);
        acc += chars[i];
        setValue(acc);
        if ((i + 1) % 5 === 0 || i === total - 1) {
          setStatus('第 ' + round + ' 轮：写入中 ' + (i + 1) + '/' + total + '（' + editorLabel(editor.type) + '）', 'run');
        }
        await sleep(settings.charDelay, token);
      }
      return;
    }

    focusElement(surface);
    logEvent('TYPE_VIA_DOM', { round, hasFocus: document.hasFocus(), surface: surface.tagName });

    // 失焦时：模型级写入。首选「合成 Ctrl+A 全选 + paste 事件」——paste 处理器
    // 只读 clipboardData 直接改模型，不经过 textarea diff，无双写/乱序问题。
    // 兜底才是 textarea 整段替换。每步用 view-lines（渲染状态）确认后才继续。
    if (!document.hasFocus()) {
      await pauseGate(token);
      armMonacoFocus(surface);
      await sleep(40, token);

      if (!document.hidden) {
        // 写入前确认起点为空：防止在未清干净的模型上叠加（重复的常见来源）。
        // 用 Backspace 模型级删除兜底（textarea diff 对 paste 写入的内容无效）
        for (let t = 0; t < 8; t += 1) {
          if (viewOnlyLength(editor) === 0) break;
          for (let k = 0; k < 10; k += 1) {
            dispatchKey(surface, 'Backspace', 8, false);
          }
          await sleep(100, token);
        }

        // paste 写入（无选区时插入到光标处；模型为空则等价于整段写入）
        dispatchKey(surface, 'a', 65, true);
        await sleep(50, token);
        tryPasteInsert(surface, text);
        let ok = false;
        for (let t = 0; t < 12; t += 1) {
          await sleep(80, token);
          const v = viewOnlyLength(editor);
          if (v === total) { ok = true; break; }
        }
        if (!ok) {
          // 兜底：textarea 整段替换（arm focus 后 Monaco 会消化 diff）
          logEvent('BG_TYPE_FALLBACK', { round, view: viewOnlyLength(editor), total });
          nativeSet(surface, text);
          for (let t = 0; t < 12; t += 1) {
            await sleep(80, token);
            const v = viewOnlyLength(editor);
            if (v === total) { ok = true; break; }
          }
        }
        if (!ok) logEvent('BG_TYPE_UNVERIFIED', { round, view: viewOnlyLength(editor), total });
      } else {
        // 页面隐藏：渲染冻结无法确认，直接整段替换并按节奏发操作
        nativeSet(surface, text);
        await sleep(200, token);
      }

      setStatus('第 ' + round + ' 轮：已写入（后台）' + total + ' 字符', 'run');
      if (settings.charDelay > 0 && total > 0) {
        await sleep(settings.charDelay * total, token);
      }
      return;
    }

    if (settings.charDelay <= 0) {
      await pauseGate(token);
      await insertTextViaDom(surface, text);
      setStatus('第 ' + round + ' 轮：已写入 ' + total + ' 字符（' + editorLabel(editor.type) + '）', 'run');
      return;
    }
    for (let i = 0; i < total; i += 1) {
      await pauseGate(token);
      await insertTextViaDom(surface, chars[i]);
      if ((i + 1) % 5 === 0 || i === total - 1) {
        setStatus('第 ' + round + ' 轮：写入中 ' + (i + 1) + '/' + total + '（' + editorLabel(editor.type) + '）', 'run');
      }
      await sleep(settings.charDelay, token);
    }
  }

  function collectDiagnostics() {
    const count = (selector) => {
      try {
        return document.querySelectorAll(selector).length;
      } catch (err) {
        return -1;
      }
    };
    const active = document.activeElement;
    return {
      url: location.href,
      isTopFrame: window.top === window,
      editors: {
        monaco: count('.monaco-editor'),
        codeMirror5: count('.CodeMirror'),
        codeMirror6: count('.cm-editor'),
        ace: count('.ace_editor'),
      },
      globals: {
        monaco: Boolean(window.monaco && window.monaco.editor),
        CodeMirror: typeof window.CodeMirror,
        ace: Boolean(window.ace),
      },
      frameworkEditor: (function () {
        try {
          const els = document.querySelectorAll('.monaco-editor');
          const result = [];
          for (let i = 0; i < els.length; i += 1) {
            result.push(Boolean(getMonacoEditor(els[i])));
          }
          return result;
        } catch (err) {
          return false;
        }
      })(),
      frameworks: (function () {
        let react = false;
        let vue = false;
        const els = [document.documentElement, document.body];
        try {
          Array.prototype.push.apply(els, document.querySelectorAll('.monaco-editor'));
        } catch (err) {
          // 忽略
        }
        for (let i = 0; i < els.length && els[i]; i += 1) {
          let keys;
          try {
            keys = Object.keys(els[i]);
          } catch (err) {
            continue;
          }
          for (let k = 0; k < keys.length; k += 1) {
            if (keys[k].indexOf('__react') === 0) react = true;
            if (keys[k] === '__vue__' || keys[k] === '__vueParentComponent') vue = true;
          }
        }
        return { react: react, vue: vue };
      })(),
      textareas: Array.prototype.slice.call(document.querySelectorAll('textarea'), 0, 5).map((t) => ({
        id: t.id,
        cls: String(t.className || ''),
      })),
      contenteditables: Array.prototype.slice.call(document.querySelectorAll('[contenteditable="true"]'), 0, 5).map((e) => ({
        id: e.id,
        cls: String(e.className || ''),
      })),
      activeElement: active
        ? active.tagName + (active.id ? '#' + active.id : '') +
          (active.className ? '.' + String(active.className).trim().split(/\s+/).join('.') : '')
        : null,
    };
  }

  function resolveTarget() {
    const selector = selectorInput.value.trim();
    if (!selector) throw new UserError('请先设置目标选择器（可点击「选取」）');

    let el = null;
    try {
      el = document.querySelector(selector);
    } catch (err) {
      throw new UserError('选择器语法错误：' + selector);
    }

    if (!el) throw new UserError('未找到目标元素：' + selector);
    if (!el.isConnected) throw new UserError('目标元素已从页面移除');
    if (el.disabled) throw new UserError('目标元素已被禁用（disabled）');
    if ('readOnly' in el && el.readOnly) throw new UserError('目标元素是只读的（readonly）');
    if (!editableKind(el) && !editorContainerOf(el)) {
      throw new UserError('目标元素不可输入（也不是可识别的编辑器）');
    }
    return el;
  }

  function fireInput(el, inputType) {
    let event;
    try {
      event = new InputEvent('input', { bubbles: true, inputType: inputType || 'insertText' });
    } catch (err) {
      event = new Event('input', { bubbles: true });
    }
    el.dispatchEvent(event);
  }

  // 绕过 React 等受控组件在实例上覆盖的 value setter，直接走原型 setter
  function nativeSet(el, value) {
    const proto = el.tagName === 'TEXTAREA' ? HTMLTextAreaElement.prototype : HTMLInputElement.prototype;
    const descriptor = Object.getOwnPropertyDescriptor(proto, 'value');
    if (descriptor && descriptor.set) descriptor.set.call(el, value);
    else el.value = value;
    fireInput(el, 'insertText');
  }

  function editableText(el) {
    return el.textContent || '';
  }

  function selectEnd(el) {
    el.focus();
    const selection = window.getSelection();
    const range = document.createRange();
    range.selectNodeContents(el);
    range.collapse(false);
    selection.removeAllRanges();
    selection.addRange(range);
  }

  function editableAppend(el, text) {
    selectEnd(el);
    let ok = false;
    try {
      ok = document.execCommand('insertText', false, text);
    } catch (err) {
      ok = false;
    }
    if (!ok) {
      el.textContent = (el.textContent || '') + text;
      fireInput(el, 'insertText');
    }
  }

  function editableClear(el) {
    el.focus();
    const selection = window.getSelection();
    const range = document.createRange();
    range.selectNodeContents(el);
    selection.removeAllRanges();
    selection.addRange(range);

    let ok = false;
    try {
      ok = document.execCommand('delete');
    } catch (err) {
      ok = false;
    }
    if (!ok || editableText(el).length > 0) {
      el.textContent = '';
      fireInput(el, 'deleteContentBackward');
    }
  }

  function deleteLastCharEditable(el) {
    selectEnd(el);
    let ok = false;
    try {
      ok = document.execCommand('delete');
    } catch (err) {
      ok = false;
    }
    if (!ok) {
      const chars = Array.from(el.textContent || '');
      chars.pop();
      el.textContent = chars.join('');
      fireInput(el, 'deleteContentBackward');
    }
  }

  /* ---------------- 可中止、可暂停的等待 ---------------- */

  function pauseGate(token) {
    if (token.aborted) return Promise.reject(ABORT);
    if (!token.paused) return Promise.resolve();
    return new Promise((resolve, reject) => {
      const id = window.setInterval(() => {
        if (token.aborted) {
          window.clearInterval(id);
          reject(ABORT);
          return;
        }
        if (!token.paused) {
          window.clearInterval(id);
          resolve();
        }
      }, 40);
    });
  }

  async function sleep(ms, token) {
    let remain = ms;
    while (remain > 0) {
      await pauseGate(token);
      if (token.aborted) throw ABORT;
      const chunk = Math.min(remain, 25);
      const started = performance.now();
      await bgSleepMs(chunk);
      // 暂停期间不计入剩余时间，实现"冻结"效果
      if (!token.paused) remain -= performance.now() - started;
    }
    if (token.aborted) throw ABORT;
  }

  /* ---------------- 清空与输入 ---------------- */

  async function clearTarget(el, token, settings, round) {
    const editor = resolveEditor(el);
    if (editor) {
      await clearEditor(editor, token, settings, round);
      return;
    }
    const kind = editableKind(el);
    if (!kind) throw new UserError('目标元素不可输入');
    if (kind === 'editable') {
      editableClear(el);
      return;
    }
    nativeSet(el, '');
  }

  async function typeTarget(el, text, token, settings, round) {
    const editor = resolveEditor(el);
    if (editor) {
      await typeInEditor(editor, text, token, settings, round);
      return;
    }
    const kind = editableKind(el);
    if (!kind) throw new UserError('目标元素不可输入');

    const chars = Array.from(text);
    const total = chars.length;

    if (kind === 'editable') {
      if (settings.charDelay <= 0) {
        await pauseGate(token);
        editableAppend(el, text);
        setStatus('第 ' + round + ' 轮：已输入 ' + total + ' 字符', 'run');
        return;
      }
      for (let i = 0; i < total; i += 1) {
        await pauseGate(token);
        editableAppend(el, chars[i]);
        if ((i + 1) % 5 === 0 || i === total - 1) {
          setStatus('第 ' + round + ' 轮：输入中 ' + (i + 1) + '/' + total, 'run');
        }
        await sleep(settings.charDelay, token);
      }
      return;
    }

    if (settings.charDelay <= 0) {
      await pauseGate(token);
      nativeSet(el, text);
      setStatus('第 ' + round + ' 轮：已输入 ' + total + ' 字符', 'run');
      return;
    }

    let acc = '';
    for (let i = 0; i < total; i += 1) {
      await pauseGate(token);
      acc += chars[i];
      nativeSet(el, acc);
      if ((i + 1) % 5 === 0 || i === total - 1) {
        setStatus('第 ' + round + ' 轮：输入中 ' + (i + 1) + '/' + total, 'run');
      }
      await sleep(settings.charDelay, token);
    }
  }

  /* ---------------- 循环任务引擎 ---------------- */

  const engine = {
    token: null,
    promise: null,

    start() {
      if (this.token) return;
      const token = { aborted: false, paused: false };
      this.token = token;
      setRunning(true);
      this.promise = this.run(token).finally(() => {
        this.token = null;
        this.promise = null;
        setRunning(false);
      });
    },

    stop() {
      if (!this.token) return;
      this.token.aborted = true;
      this.token.paused = false;
    },

    togglePause() {
      const token = this.token;
      if (!token) return;
      token.paused = !token.paused;
      pauseBtn.textContent = token.paused ? '继续' : '暂停';
      setStatus(token.paused ? '已暂停' : '继续运行', token.paused ? 'paused' : 'run');
    },

    async run(token) {
      const initial = readSettings();
      const max = initial.maxRounds > 0 ? initial.maxRounds : Infinity;
      let round = 0;

      try {
        while (round < max) {
          const settings = readSettings();
          const text = textInput.value;
          const target = resolveTarget();
          round += 1;

          const bg = document.hidden || !document.hasFocus();
          if (bg) logEvent('ROUND_START_BG', { round, hasFocus: document.hasFocus(), hidden: document.hidden });

          if (settings.loopMode === 'typeThenClear') {
            // 输入 → 删除 → 输入…：删除方式完全由「清空方式」决定
            setStatus('第 ' + round + ' 轮：输入中…', 'run');
            await typeTarget(target, text, token, settings, round);

            if (settings.roundDelay > 0) {
              setStatus('第 ' + round + ' 轮：输入完成，等待 ' + settings.roundDelay + 'ms 后删除…', 'run');
              await sleep(settings.roundDelay, token);
            }

            setStatus('第 ' + round + ' 轮：删除中…', 'run');
            await clearTarget(target, token, settings, round);

            if (settings.clearDelay > 0) {
              setStatus('第 ' + round + ' 轮：等待 ' + settings.clearDelay + 'ms 后重新输入…', 'run');
              await sleep(settings.clearDelay, token);
            }
          } else {
            // 清空 → 输入 → 清空…：每轮先删除旧内容，再输入
            setStatus('第 ' + round + ' 轮：清空中…', 'run');
            await clearTarget(target, token, settings, round);

            if (settings.clearDelay > 0) {
              setStatus('第 ' + round + ' 轮：等待 ' + settings.clearDelay + 'ms 后输入…', 'run');
              await sleep(settings.clearDelay, token);
            }

            setStatus('第 ' + round + ' 轮：输入中…', 'run');
            await typeTarget(target, text, token, settings, round);

            if (settings.roundDelay > 0) {
              setStatus('第 ' + round + ' 轮完成，等待 ' + settings.roundDelay + 'ms…', 'run');
              await sleep(settings.roundDelay, token);
            }
          }
        }
        setStatus('已完成 ' + round + ' 轮', 'done');
      } catch (err) {
        if (err === ABORT) {
          setStatus('已停止', '');
        } else if (err instanceof UserError) {
          setStatus(err.message, 'error');
        } else {
          console.error('[AutoInputHelper]', err);
          setStatus('运行出错：' + (err && err.message ? err.message : err), 'error');
        }
      }
    },
  };

  /* ---------------- 一键清除 ---------------- */

  async function oneClickClear() {
    engine.stop();
    if (engine.promise) {
      try {
        await engine.promise;
      } catch (err) {
        // 引擎内部已处理错误，这里只等待收敛
      }
    }

    let clearedTarget = false;
    try {
      const target = resolveTarget();
      const editor = resolveEditor(target);
      if (editor) {
        await clearEditor(editor, { aborted: false, paused: false }, readSettings(), 0);
        clearedTarget = true;
      } else if (editableKind(target) === 'editable') {
        editableClear(target);
        clearedTarget = true;
      } else {
        nativeSet(target, '');
        clearedTarget = true;
      }
    } catch (err) {
      // 目标当前不可用时，仍然清空草稿
    }

    textInput.value = '';
    saveDraftNow();
    setStatus(
      clearedTarget ? '已清除：目标输入框与草稿均已清空' : '已清除草稿（目标输入框当前不可用）',
      clearedTarget ? 'done' : 'error'
    );
  }

  /* ---------------- 点击选取目标 ---------------- */

  let pick = null;

  function isOurNode(node) {
    return node === host || (node instanceof Node && host.contains(node));
  }

  function escapeSelector(value) {
    if (window.CSS && typeof window.CSS.escape === 'function') return window.CSS.escape(value);
    return String(value).replace(/[^a-zA-Z0-9_-]/g, (ch) => '\\' + ch);
  }

  function cssPath(el) {
    if (!(el instanceof Element)) return '';

    if (el.id) {
      const byId = '#' + escapeSelector(el.id);
      try {
        if (document.querySelectorAll(byId).length === 1) return byId;
      } catch (err) {
        // 忽略非法 id
      }
    }

    const parts = [];
    let current = el;
    while (current && current.nodeType === 1) {
      if (current === document.documentElement) {
        parts.unshift('html');
        break;
      }

      let part = current.tagName.toLowerCase();

      if (current.id) {
        const byId = '#' + escapeSelector(current.id);
        try {
          if (document.querySelectorAll(byId).length === 1) {
            parts.unshift(byId);
            break;
          }
        } catch (err) {
          // 忽略非法 id
        }
      }

      const parent = current.parentElement;
      if (parent) {
        const sameTag = Array.prototype.filter.call(
          parent.children,
          (node) => node.tagName === current.tagName
        );
        if (sameTag.length > 1) part += ':nth-of-type(' + (sameTag.indexOf(current) + 1) + ')';
      }

      parts.unshift(part);
      current = parent;
    }
    return parts.join(' > ');
  }

  function highlightPick(el) {
    if (!pick || pick.el === el) return;
    restoreHighlight();
    if (!el || !(el instanceof Element) || isOurNode(el)) return;
    pick.el = el;
    pick.outline = el.style.getPropertyValue('outline');
    pick.outlineOffset = el.style.getPropertyValue('outline-offset');
    el.style.setProperty('outline', '2px solid #4c8dff', 'important');
    el.style.setProperty('outline-offset', '1px', 'important');
  }

  function restoreHighlight() {
    if (!pick || !pick.el) return;
    pick.el.style.setProperty('outline', pick.outline);
    pick.el.style.setProperty('outline-offset', pick.outlineOffset);
    pick.el = null;
  }

  function onPickMove(event) {
    if (!pick || isOurNode(event.target)) return;
    highlightPick(event.target);
  }

  function onPickClick(event) {
    if (!pick || isOurNode(event.target)) return;
    event.preventDefault();
    event.stopPropagation();

    const el = event.target;
    cancelPick();

    const candidate = editableKind(el) ? el : editorContainerOf(el);
    if (!candidate) {
      setStatus('选取的元素不是输入框，也不是可识别的编辑器（Monaco / CodeMirror / Ace）', 'error');
      return;
    }

    const selector = cssPath(candidate);
    selectorInput.value = selector;
    if (editorContainerOf(candidate)) {
      const type = editorTypeOf(editorContainerOf(candidate));
      setStatus('已选中' + editorLabel(type) + '编辑器：' + selector);
      saveDraftNow();
      return;
    }
    saveDraftNow();
    setStatus('已选取：' + selector);
  }

  function onPickKey(event) {
    if (event.key !== 'Escape') return;
    event.preventDefault();
    event.stopPropagation();
    cancelPick();
    setStatus('已取消选取', '');
  }

  function startPick() {
    if (pick) {
      cancelPick();
      return;
    }
    pick = { el: null, outline: '', outlineOffset: '' };
    pickBtn.textContent = '取消';
    pickBtn.classList.add('on');
    setStatus('选取模式：点击页面上的输入框（Esc 取消）', 'pick');
    document.addEventListener('mousemove', onPickMove, true);
    document.addEventListener('click', onPickClick, true);
    document.addEventListener('keydown', onPickKey, true);
  }

  function cancelPick() {
    if (!pick) return;
    restoreHighlight();
    document.removeEventListener('mousemove', onPickMove, true);
    document.removeEventListener('click', onPickClick, true);
    document.removeEventListener('keydown', onPickKey, true);
    pick = null;
    pickBtn.textContent = '选取';
    pickBtn.classList.remove('on');
  }

  /* ---------------- 面板拖拽 ---------------- */

  let dragging = null;

  header.addEventListener('pointerdown', (event) => {
    if (event.button !== 0) return;
    if (event.target instanceof Element && event.target.closest('button')) return;
    const rect = host.getBoundingClientRect();
    dragging = { dx: event.clientX - rect.left, dy: event.clientY - rect.top };
    try {
      header.setPointerCapture(event.pointerId);
    } catch (err) {
      // 指针捕获失败时仍可拖拽
    }
  });

  header.addEventListener('pointermove', (event) => {
    if (!dragging) return;
    const maxLeft = Math.max(8, window.innerWidth - 80);
    const maxTop = Math.max(8, window.innerHeight - 40);
    const left = Math.min(Math.max(0, event.clientX - dragging.dx), maxLeft);
    const top = Math.min(Math.max(0, event.clientY - dragging.dy), maxTop);
    host.style.left = left + 'px';
    host.style.top = top + 'px';
  });

  function endDrag() {
    if (!dragging) return;
    dragging = null;
    storeSet(KEY_POS, {
      left: parseFloat(host.style.left) || 0,
      top: parseFloat(host.style.top) || 0,
    });
  }

  header.addEventListener('pointerup', endDrag);
  header.addEventListener('pointercancel', endDrag);

  /* ---------------- 事件绑定 ---------------- */

  collapseBtn.addEventListener('click', () => {
    setCollapsed(!collapsed);
    saveSettings();
  });

  selectorInput.addEventListener('input', scheduleSaveDraft);
  textInput.addEventListener('input', scheduleSaveDraft);

  [charDelayInput, roundDelayInput, clearDelayInput, maxRoundsInput].forEach((input) => {
    input.addEventListener('change', saveSettings);
  });
  loopModeSelect.addEventListener('change', saveSettings);

  startBtn.addEventListener('click', () => {
    if (!textInput.value) {
      setStatus('请先输入要重复输入的文本', 'error');
      textInput.focus();
      return;
    }
    try {
      resolveTarget();
    } catch (err) {
      setStatus(err.message || String(err), 'error');
      return;
    }
    saveDraftNow();
    engine.start();
  });

  pauseBtn.addEventListener('click', () => engine.togglePause());
  stopBtn.addEventListener('click', () => engine.stop());
  clearBtn.addEventListener('click', () => {
    void oneClickClear();
  });
  pickBtn.addEventListener('click', startPick);

  diagBtn.addEventListener('click', () => {
    const info = collectDiagnostics();
    try {
      console.log('[AIH-DIAG]\n' + JSON.stringify(info, null, 2));
    } catch (err) {
      // 控制台不可用时忽略
    }
    setStatus('诊断结果已输出到浏览器控制台（F12 → Console），可复制反馈', 'done');
  });

  document.addEventListener(
    'keydown',
    (event) => {
      if (!event.altKey || !event.shiftKey) return;
      const isA = event.code === 'KeyA' || String(event.key).toLowerCase() === 'a';
      if (!isA) return;
      event.preventDefault();
      event.stopPropagation();
      if (pick) cancelPick();
      host.style.display = host.style.display === 'none' ? '' : 'none';
    },
    true
  );

  /* ---------------- 启动 ---------------- */

  applySavedState();
})();

```

------

最后在这里选一些课程，里面有些习题，打开webide即可。然后输入文档内容选择窗口点开始就可以循环输入了，可以切窗口或者丢后台，放着就行，字符间隔和轮次间隔建议设置到1000ms以上，切了后台之后这个插件的运行有时候会抽风，时间越大越稳定，毕竟就三周实习，也懒得修了。

![time](time.png)

![webide](webide.png)

# 总结：

辅助刷时长，该写题写题该干嘛干嘛。