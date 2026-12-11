# GUST-HOME-WORK-
guang dong university of science and technology  home work
// ==UserScript==
// @name         C 语言练习助手（读取题目 / DeepSeek 生成 / 填入代码·手动提交）
// @namespace    https://gustcadv.online/c-helper
// @version      3.0.0
// @description  半自动：脚本填代码、用户手动提交。在 gustcadv.online 的 C 语言练习页注入控制面板：读取题干 → DeepSeek 生成 C89 代码（输出格式可选）→ 逐字写入手写代码框后停止，由你检查并手动点击「交付试炼」；「检测判题结果」按钮手动抓取判题详情（期望/实际输出逐字符 diff）；带逗号格式一键切换、输入速度滑块、快速模式、连续失败熔断。
// @author       anonymous
// @match        http://gustcadv.online/*
// @match        https://gustcadv.online/*
// @match        http://*.gustcadv.online/*
// @match        https://*.gustcadv.online/*
// @run-at       document-idl ae
// @grant        GM_xmlhttpRequest
// @grant        GM_getValue
// @grant        GM_setValue
// @grant        GM_registerMenuCommand
// @connect      api.deepseek.com
// ==/UserScript==

/*
 * v3.0.0 半自动版（按需求清单改造）：
 *   - 改动一：取消自动点击「交付试炼」。按钮改名「填入代码」，逐字写入 + 终校验
 *     通过后即停止，绿色提示「✅ 代码已填入，请检查后手动点击「交付试炼」提交」。
 *     删除自动提交、提交前随机延迟、站点弹窗自动确认。「提交前确认」复选框保留，
 *     语义改为：写入完成后是否响提示音 + 面板边框闪烁提醒去提交。
 *     新增「检测判题结果」按钮：手动提交后按一下才抓结果记数，熔断仅由它驱动。
 *   - 改动二：mkSelect/mkSlider 工厂新增「输出格式」下拉与「输入速度」滑块
 *     （5~30ms，默认 10ms，旁显预估耗时），插在 toggleRow 之后、状态栏之前，设置持久化。
 *   - 改动四：下拉值传入 callDeepSeek；带/不带空格在 user content 末尾追加硬约束，
 *     自动判断不追加（沿用 SYS_PROMPT 兜底）；日志显示「本次输出格式：…」。
 *   - 改动三：新增「切换逗号格式」按钮（代码已生成才可用），只替换 printf
 *     字符串字面量内部的逗号（", " ↔ ","），不影响函数参数等逻辑逗号。
 *   - 改动四：新增「输入速度」滑块 5~30ms（默认 10ms），旁显当前值与预估耗时
 *     （代码长度 × 间隔）；「快速模式」开关默认关：开启先试 execCommand 整写、
 *     失败降级逐字；关闭强制逐字。逐字核心事件序列原样保留。
 *   - 改动五：判题「未通过」时按标签定位期望/实际输出（不限长度的独立提取路径，
 *     不复用 collectTexts），逐字符 diff 指出第一个不同字符位置与两侧内容；
 *     提取不到则提示核对空格/标点/换行，不报错崩溃。
 *
 * v2.1 改动：
 *   - 「填入」升级为「填入并提交」：写入后自动点击「交付试炼」，不用再手动点。
 *   - 自动提交后检测「完美通关 / 分数 / 只读归档」，把结果显示在面板。
 *   - 恢复熔断：连续 3 次提交失败自动停止并提示人工介入。
 *   - 「提交前确认」勾选框默认开启，取消勾选后可一键无弹窗提交（设置会记住）。
 *   - textarea 探测用 MutationObserver + 去抖，不再长期轮询，开启时几乎无感。
 *   - 永不自动进入下一关、永不连续刷关：一次只处理当前这一关。
 *
 * v2.3.0 修复（依据实测日志）：
 *   - 代码框按 placeholder「手写你的」定位——它才是「交付试炼」真正读取的框；
 *     页面里的另一个 textarea 是 stdin 测试数据框，已明确排除。
 *   - 写入改回最朴素的三行：value 赋值 + input + change。之前用原型 setter
 *     反而绕过了页面自己的 state 同步，导致内容被重渲染回滚。
 *   - 找不到框时提示「未找到手写代码框」；写入被回滚时提示「回读校验失败」，不再笼统报“编辑器没有接受赋值”。
 *   - 提交前插入 2~5 秒随机延迟（面板显示倒计时），模拟人工思考。
 *   - 题目抓取按「在线 / 剩余时间 / 派蒙 / ~/answer / 试炼演练 /（stdin）/ 愿风神护佑」
 *     截断，并去掉“蒙德·初识天地 · 第 N 关 + 标题”这类前缀，只留题干。
 *   - 提示词新增格式硬约束：题目写「你好,100!」就不许写成「你好, 100!」。
 *
 * v2.7.0 调整（依据实测：写入与终校验均通过，但服务器判「未通过」；用户要求降低填写速度）：
 *   - 逐字间隔从 8~20ms 降到 40~120ms，另加换行/标点停顿与每 15~30 字符的
 *     思考停顿（250~800ms），更接近真人节奏（可在 CFG.TYPE_* 调整）。
 *   - 终态检测加固：collectTexts 漏检时改用 body.innerText 兜底，
 *     「试炼已结束 / 只读归档 / 已归档」可见即中止，不再无效提交。
 *   - 提交失败后自动抓取页面「期望/实际/输出/输入」反馈行打印到日志，
 *     便于区分格式差异与状态问题。
 *   - 慢速写入后提交前延迟封顶改为「额外等待 ≤3s」，避免总时长过长。
 *
 * v2.6.0 修复（依据实测截图：试炼已结束/只读归档后脚本仍写入归档框并点击提交，得到「未通过」）：
 *   - 新增终态门禁：写入前与点击前都检测「试炼已结束 / 只读归档 / 已归档」，
 *     命中即中止——不再往归档框写字、不再触发无效提交、不计入熔断。
 *   - 生成代码后在日志打印题目「例如…」示例行，便于人工核对空格/标点。
 *   - 提交失败时补充提示：仅格式差异可改预览框重试；已归档则需刷新或进入下一关。
 *
 * v2.5.0 修复（依据实测：直接赋值后代码闪现即被清空，站点弹「输入区为空」确认框）：
 *   - 页面 input 监听会把 isTrusted=false 的程序化整段赋值回滚清空，
 *     故写入改为三级回退，每级写完延迟 500ms 回读，值不存活就降级：
 *     第 1 级 execCommand insertText（用户点击同步调用栈内执行，事件可信）；
 *     第 2 级 逐字符键盘模拟（keydown/keypress + 原生 setter 追加 + InputEvent + keyup，
 *       每字符 8~20ms 随机间隔，Enter/Tab 用对应键事件，写完补 blur/change）；
 *     第 3 级 ClipboardEvent paste 注入兜底。
 *   - 写入前先原生 setter 清空 + input + 等 100ms；面板显示逐字进度（约每 10% 一条日志）。
 *   - 全部写完 800ms 后终校验（忽略首尾空白与 \r\n 差异），不通过提示
 *     「写入被回滚，请改用手动粘贴」并中止；点击「交付试炼」前即时校验，空框绝不提交。
 *   - 随机延迟保留：第 2/3 级写入后额外等 1~2s，其余 2~5s，点击前总等待 ≤8s。
 *   - 状态栏显示本次命中的写入层级与实际耗时。
 *
 * v2.2.0（已废弃）：多策略写入回退（原型 setter / iframe / execCommand / 逐字模拟）。
 *   实测手写框吃直接赋值，这些方案全部移除，生成代码原样写入。
 *
 * v2.1.2 排障改动：
 *   - 注入时给 <html> 打 data-gustc-boot 标记：控制台被过滤也能判断脚本跑没跑。
 *   - GM_ 存储改走 gmGet/gmSet 包装，@grant 缺失时降级而不是抛 TypeError 整脚本中断。
 *   - GM_xmlhttpRequest / GM_registerMenuCommand 也做了能力探测，缺失时给出明确报错。
 *
 * v2.1.1 排障改动：
 *   - 注入后第一件事就打日志，控制台没有这行 = 脚本根本没被注入（不是代码报错）。
 *   - 面板补上 id="c-helper-panel"，方便 DevTools 里直接查。
 *   - 重复注入保护改为「真的存在面板才跳过」，旧版本残留的标志位不会再挡住新版本。
 *   - 页面有多个 textarea 时按可编辑性 / class / 与提交按钮同区域 打分选择，不再瞎猜。
 */

(function () {
  'use strict';

  /* ===== 0. 注入自检：控制台看不到这行，就说明脚本没被执行 ===== */
  const VERSION = '3.0.0';

  try {
    // DOM 标记：即使 DevTools 的 Console 被过滤/清空，也能用
    // document.documentElement.dataset.gustcBoot 判断脚本到底跑没跑
    document.documentElement.setAttribute('data-gustc-boot', VERSION);
    window.__GUSTC_C_HELPER_VERSION__ = VERSION;
  } catch (e) { /* ignore */ }

  try {
    console.log(
      '%c[C助手] v' + VERSION + ' 已注入：' + location.href,
      'color:#22c55e;font-weight:bold'
    );
  } catch (e) { /* ignore */ }

  // 只有“面板确实已经在了”才跳过；旧版本留下的 window 标志位不再阻挡新版本
  if (document.querySelector('[data-gustc-helper]')) {
    try { console.log('[C助手] 检测到已有面板，跳过重复注入'); } catch (e2) { /* ignore */ }
    return;
  }
  window.__GUSTC_C_HELPER_LOADED__ = true;

  /* ======================= 1. 配置 ======================= */

  const CFG = {
    API_URL: 'https://api.deepseek.com/chat/completions',
    MODEL: 'deepseek-chat',
    TEMPERATURE: 0.2,
    MAX_TOKENS: 2048,
    REQUEST_TIMEOUT: 120000,

    POLL_MS: 400,           // 「检测判题结果」按钮的短轮询间隔
    CHECK_TIMEOUT: 3000,    // 手动检测判题结果的最长等待

    MAX_CONSECUTIVE_FAIL: 3, // 熔断阈值

    KEY_STORE: 'gustc_helper_deepseek_key',
    CONFIRM_STORE: 'gustc_helper_confirm_submit',   // 现语义：写入完成后是否提醒去提交
    FORMAT_STORE: 'gustc_helper_format_mode',       // 输出格式下拉选择
    SPEED_STORE: 'gustc_helper_type_ms',            // 输入速度滑块
    FAST_STORE: 'gustc_helper_fast_mode',           // 快速模式开关
    MAX_DESC_CHARS: 6000,

    // 输入速度滑块范围（v3.0.0）：每字符间隔 5~30ms，默认 10ms
    SPEED_MIN: 5,
    SPEED_MAX: 30,
    SPEED_DEFAULT: 10,
  };

  const SCORE_RE = /\d+(?:\.\d+)?\s*分/;
  const PERFECT_RE = /完美通关/;
  const READONLY_RE = /只读归档/;
  const FAIL_RE = /未通过|提交失败|编译错误|语法错误|答案错误|评测失败|答案不正确/;

  /* ---- GM_ 能力探测：油猴没授权时优雅降级，而不是抛 TypeError 直接死掉 ---- */
  const GM_CAP = {
    store: typeof GM_getValue === 'function' && typeof GM_setValue === 'function',
    xhr: typeof GM_xmlhttpRequest === 'function',
    menu: typeof GM_registerMenuCommand === 'function',
  };

  function gmGet(key, def) {
    try {
      if (typeof GM_getValue === 'function') return GM_getValue(key, def);
    } catch (e) { /* ignore */ }
    return def;
  }

  function gmSet(key, val) {
    try {
      if (typeof GM_setValue === 'function') {
        GM_setValue(key, val);
        return true;
      }
    } catch (e) { /* ignore */ }
    return false;
  }

  const SYS_PROMPT = [
    '你是一个 C 语言编译器，只输出代码，不输出任何其他内容。',
    '- 使用 C89 风格：所有变量声明必须放在代码块最开头，禁止 for(int i=0;...) 这种 C99 写法',
    '- main 函数必须写成 int main()，函数末尾必须有 return 0;',
    '- 每个语句必须以分号结尾',
    '- 字符串输出必须严格按题目要求的大小写，一个字母都不能错',
    '- 输出格式必须与题目用例逐字符一致：题目写「你好,100!」就绝不能写成「你好, 100!」；逗号后有没有空格、感叹号前有没有空格，一律以题目原文为准',
    '- 禁止自行添加任何空格、缩进、标点或提示语；题目给了样例输入/输出，就照抄样例的格式',
    '- 题目说「末尾换行」就必须加 \\n',
    '- 只用标准库函数，只用 #include <stdio.h> 等标准头文件',
    '- 只输出纯代码，不要 markdown 代码块标记，不要任何解释文字，不要注释',
    '',
    '输出必须是一个完整可编译的 .c 源文件：包含所有需要的 #include 和 int main() 函数。',
    '第一个字符必须是 #，最后一个字符必须是 }。',
  ].join('\n');

  /* ======================= 2. 状态 ======================= */

  const state = {
    busy: false,
    ta: null,
    problem: null,
    collapsed: false,
    failures: 0,
    confirmBeforeSubmit: true, // 现语义：写入完成后响铃 + 闪烁提醒去手动提交
    code: '',
    formatMode: 'auto',        // auto | space | nospace
    lastFormat: '',            // 最近一次生成/切换实际采用的格式
    typeMs: 10,                // 逐字间隔（滑块控制）
    fastMode: false,           // 快速模式：先试 execCommand 整写
    lastSnapshot: null,        // 最近一次填入前的页面快照，供「检测判题结果」比对
  };

  let panel = null;
  let bodyWrap = null;
  let statusEl = null;
  let problemBox = null;
  let codeBox = null;
  let logEl = null;
  let failEl = null;
  let btnRead = null;
  let btnGen = null;
  let btnFill = null;
  let foldBtn = null;
  let confirmToggle = null;
  let formatSelect = null;
  let btnToggleComma = null;
  let btnCheckResult = null;
  let speedInput = null;
  let speedValEl = null;
  let fastToggle = null;

  /* ======================= 3. 基础工具 ======================= */

  const sleep = (ms) => new Promise((r) => setTimeout(r, ms));

  function norm(s) {
    return String(s == null ? '' : s)
      .replace(/\u00a0/g, ' ')
      .replace(/\s+/g, ' ')
      .trim();
  }

  function errMsg(e) {
    if (!e) return '未知错误';
    return e.message ? String(e.message) : String(e);
  }

  function safeJson(text) {
    try { return JSON.parse(text); } catch (e) { return null; }
  }

  function isVisible(el) {
    if (!el || !el.getBoundingClientRect) return false;
    if (!el.getClientRects().length) return false;
    const cs = getComputedStyle(el);
    return cs.display !== 'none' && cs.visibility !== 'hidden' && cs.opacity !== '0';
  }

  function isDisabled(el) {
    if (!el) return true;
    if (el.disabled) return true;
    if (el.getAttribute && el.getAttribute('aria-disabled') === 'true') return true;
    if (el.classList && (el.classList.contains('disabled') || el.classList.contains('is-disabled'))) return true;
    return false;
  }

  function make(tag, style, props) {
    const n = document.createElement(tag);
    if (style) Object.assign(n.style, style);
    if (props) {
      Object.keys(props).forEach((k) => {
        if (k === 'text') n.textContent = props[k];
        else n.setAttribute(k, props[k]);
      });
    }
    return n;
  }

  /* =================== 4. 编辑器 / 按钮定位（多重 fallback） =================== */

  // 代码输入框定位，按优先级：
  //   1) placeholder 含「手写你的」——实测就是「交付试炼」真正读取的那个框
  //   2) class 含 xxx
  //   3) 可编辑 + 可见 + 面积最大的（排除 stdin 测试数据框）
  //   4) 可见 + 面积最大的
  //   5) 第一个
  const STDIN_HINT = /测试数据|标准输入|stdin/i;

  function findTextarea() {
    const all = Array.prototype.slice.call(document.querySelectorAll('textarea'));
    const pageOnes = all.filter((t) => !(panel && panel.contains(t)));
    if (!pageOnes.length) return null;

    const ph = (t) => (t.getAttribute('placeholder') || '');

    // 1) 最可靠的锚点：手写代码框
    for (let i = 0; i < pageOnes.length; i++) {
      if (/手写你的|在此手写|手写代码/.test(ph(pageOnes[i]))) return pageOnes[i];
    }

    // 2) class 里带 xxx
    for (let i = 0; i < pageOnes.length; i++) {
      const cls = pageOnes[i].className || '';
      if (/(^|[\s_-])xxx([\s_-]|$)/i.test(cls)) return pageOnes[i];
    }

    // 3) 可编辑 + 可见 + 面积最大（先把「测试数据」框排除掉）
    const editors = pageOnes.filter((t) => !isLockedInput(t) && isVisible(t) && !STDIN_HINT.test(ph(t)));
    if (editors.length) {
      editors.sort((a, b) => area(b) - area(a));
      return editors[0];
    }

    // 4) 可见 + 面积最大
    const visible = pageOnes.filter(isVisible);
    if (visible.length) {
      visible.sort((a, b) => area(b) - area(a));
      return visible[0];
    }

    // 5) 第一个
    return pageOnes[0];
  }

  function area(el) {
    try {
      const r = el.getBoundingClientRect();
      return r.width * r.height;
    } catch (e) {
      return 0;
    }
  }

  // 找不到时按需求在控制台打印数量，方便排查
  function findTextareaStrict() {
    const ta = findTextarea();
    if (ta) return ta;

    const all = Array.prototype.slice.call(document.querySelectorAll('textarea'));
    const mine = panel ? Array.prototype.slice.call(panel.querySelectorAll('textarea')).length : 0;
    const pageOnes = all.filter((t) => !(panel && panel.contains(t)));

    console.error('[C助手] 未找到手写代码框');
    console.error(
      '[C助手] document.querySelectorAll("textarea").length =', all.length,
      '（其中本助手面板占 ' + mine + ' 个，页面实际 ' + pageOnes.length + ' 个）'
    );
    console.error('[C助手] 当前地址：', location.href);
    if (pageOnes.length > 0) {
      console.error('[C助手] 页面上的 textarea 前 5 个：', pageOnes.slice(0, 5));
    }
    throw new Error('未找到手写代码框（页面 textarea 数量=' + pageOnes.length + '），详情见控制台');
  }

  function isLockedInput(ta) {
    if (!ta) return true;
    if (ta.disabled) return true;
    if (ta.readOnly) return true;
    if (ta.getAttribute && ta.getAttribute('readonly') !== null) return true;
    if (ta.getAttribute && ta.getAttribute('aria-readonly') === 'true') return true;
    if (ta.getAttribute && ta.getAttribute('disabled') !== null) return true;
    return false;
  }

  /* =================== 5. 题目提取 =================== */

  function getProblemRoot(ta) {
    let node = ta ? ta.parentElement : null;
    for (let i = 0; node && i < 14; i++, node = node.parentElement) {
      if (panel && panel.contains(node)) break;
      if ((node.innerText || '').length >= 120) return node;
    }
    return (
      document.querySelector('main') ||
      document.querySelector('[class*="problem"]') ||
      document.querySelector('[class*="question"]') ||
      document.querySelector('[class*="content"]') ||
      document.body
    );
  }

  function textOfContainer(root) {
    if (!root) return '';
    const clone = root.cloneNode(true);
    clone
      .querySelectorAll(
        'script,style,noscript,textarea,button,input,select,option,svg,canvas,iframe,[data-gustc-helper]'
      )
      .forEach((n) => n.remove());

    let text = clone.textContent || '';
    text = text.replace(/\r/g, '\n').replace(/\u00a0/g, ' ');
    text = text
      .split('\n')
      .map((line) => line.replace(/[ \t]+/g, ' ').trim())
      .filter((line) => line.length > 0)
      .join('\n');
    text = text.replace(/\n{3,}/g, '\n\n').trim();
    return text.slice(0, CFG.MAX_DESC_CHARS);
  }

  function extractTitle(root) {
    const selectors = [
      '[class*="problem-title"]',
      '[class*="question-title"]',
      '[class*="title"]',
      '[class*="Title"]',
      'h1', 'h2', 'h3', 'h4',
      '[class*="name"]',
    ];
    for (let s = 0; s < selectors.length; s++) {
      let nodes;
      try {
        nodes = (root || document).querySelectorAll(selectors[s]);
      } catch (e) {
        continue;
      }
      for (let i = 0; i < nodes.length; i++) {
        const n = nodes[i];
        if ((panel && panel.contains(n)) || !isVisible(n)) continue;
        const t = norm(n.innerText);
        if (t.length >= 2 && t.length <= 120 && t.indexOf('交付试炼') === -1) return t;
      }
    }
    return '';
  }

  // 页面上会混进一堆和题目无关的文字，截到第一个噪声词为止
  const NOISE_RE = /(在线\s*\d+\s*人|剩余时间|派蒙|~\s*\/\s*answer|\/answer\/main|试炼演练|（stdin）|\(stdin\)|愿风神护佑|交付试炼|运行我的代码|执行输出|返回秘境)/;

  function trimPageNoise(text) {
    let t = String(text || '');
    const m = t.search(NOISE_RE);
    if (m > 0) t = t.slice(0, m);
    return t.replace(/[·、,，:：\-—\s]+$/, '').trim();
  }

  function extractProblem() {
    const ta = findTextareaStrict();
    const root = getProblemRoot(ta);

    const title = extractTitle(root) || extractTitle(document);
    let description = textOfContainer(root);
    if (description.length < 20) description = textOfContainer(document.body);

    // 截掉页面上的杂项（在线人数、倒计时、角色台词、路径、面板标题…）
    description = trimPageNoise(description);

    // 去掉「蒙德·初识天地 · 第 N 关 + 标题」这类前缀，只留题干。
    // 标题可能重复出现两次（页面 h2 一次、题干开头一次），所以最多剥 3 轮。
    if (title) {
      for (let round = 0; round < 3; round++) {
        const at = description.indexOf(title);
        if (at === -1 || at > 60) break;
        description = description.slice(at + title.length);
      }
    }
    description = description.replace(/^[\s·、,，:：\-—]+/, '').trim();

    if (!title && !description) {
      throw new Error('未能提取到题目内容，请确认题目已渲染完成');
    }
    return { title: title, description: description };
  }

  /* =================== 6. DeepSeek API =================== */

  function ensureApiKey(force) {
    let key = gmGet(CFG.KEY_STORE, '');
    if (key && !force) return key;

    const input = window.prompt(
      '请输入 DeepSeek API Key（sk- 开头）。\n只保存在本机油猴存储中，不会硬编码进脚本。',
      key || ''
    );
    if (!input) throw new Error('未设置 API Key，已取消');
    key = norm(input);
    if (!key) throw new Error('未设置 API Key，已取消');
    gmSet(CFG.KEY_STORE, key);
    log('API Key 已保存到本机');
    return key;
  }

  function gmPost(url, headers, data) {
    return new Promise((resolve, reject) => {
      if (typeof GM_xmlhttpRequest !== 'function') {
        reject(new Error('GM_xmlhttpRequest 不可用：请检查元数据里的 @grant GM_xmlhttpRequest'));
        return;
      }
      try {
        GM_xmlhttpRequest({
          method: 'POST',
          url: url,
          headers: headers,
          data: data,
          timeout: CFG.REQUEST_TIMEOUT,
          onload: function (res) {
            resolve({
              status: res.status,
              text: res.responseText || '',
              json: safeJson(res.responseText || ''),
            });
          },
          onerror: function () {
            reject(new Error('网络请求失败（GM_xmlhttpRequest onerror，可能是网络不通或被拦截）'));
          },
          ontimeout: function () {
            reject(new Error('请求超时（' + Math.round(CFG.REQUEST_TIMEOUT / 1000) + 's）'));
          },
          onabort: function () {
            reject(new Error('请求被中止'));
          },
        });
      } catch (e) {
        reject(e);
      }
    });
  }

  // fmt 由调用方传入（改动四）：'space' / 'nospace' / 'auto'；auto 不追加约束
  async function callDeepSeek(problem, fmt) {
    const mode = fmt || 'auto';
    const formatLine = mode === 'auto' ? '' : '\n\n' + formatPromptLine(mode);

    const payload = JSON.stringify({
      model: CFG.MODEL,
      temperature: CFG.TEMPERATURE,
      max_tokens: CFG.MAX_TOKENS,
      stream: false,
      messages: [
        { role: 'system', content: SYS_PROMPT },
        {
          role: 'user',
          content:
            '【题目标题】\n' + (problem.title || '（未识别到标题）') +
            '\n\n【题目描述】\n' + (problem.description || '（未识别到描述）') +
            '\n\n请输出可直接提交的完整 C 语言代码（只输出代码）。' + formatLine,
        },
      ],
    });

    let key = ensureApiKey(false);

    for (let attempt = 0; attempt < 2; attempt++) {
      const res = await gmPost(
        CFG.API_URL,
        {
          'Content-Type': 'application/json',
          Authorization: 'Bearer ' + key,
        },
        payload
      );

      if (res.status === 401) {
        gmSet(CFG.KEY_STORE, '');
        log('API Key 无效或已过期，请重新输入');
        key = ensureApiKey(true);
        continue;
      }

      if (res.status < 200 || res.status >= 300) {
        const msg =
          (res.json && res.json.error && res.json.error.message) ||
          ('HTTP ' + res.status + ' ' + (res.text || '').slice(0, 200));
        throw new Error('DeepSeek 接口错误：' + msg);
      }

      const content =
        res.json &&
        res.json.choices &&
        res.json.choices[0] &&
        res.json.choices[0].message &&
        res.json.choices[0].message.content;

      if (!content) throw new Error('DeepSeek 返回内容为空');
      return content;
    }

    throw new Error('鉴权失败：请检查 DeepSeek API Key');
  }

  /* =================== 7. 代码清洗 =================== */

  function sanitizeCode(raw) {
    let s = String(raw == null ? '' : raw).replace(/\r\n/g, '\n');

    // 去掉 ```c / ```cpp / ``` 这类围栏标记
    s = s.replace(/```[a-zA-Z0-9_+#.-]*/g, '');
    s = s.trim();

    // 保险：若 #include 之前还残留了解释文字，从第一个 #include 开始截取
    const inc = s.search(/^[ \t]*#[ \t]*include/m);
    if (inc > 0) s = s.slice(inc);

    // 保险：最后一个 } 之后如果还有“以上就是代码”之类的文字，砍掉
    const lastBrace = s.lastIndexOf('}');
    if (lastBrace > -1 && lastBrace < s.length - 1) s = s.slice(0, lastBrace + 1);

    return s.trim();
  }

  /* =================== 7.5 输出格式（改动二/三） =================== */

  function formatLabel(fmt) {
    return fmt === 'space' ? '逗号后带空格' : '逗号后无空格';
  }

  // 写入 DeepSeek prompt 的格式硬约束（改动四）；auto 不调用本函数
  function formatPromptLine(fmt) {
    if (fmt === 'space') {
      return '逗号后必须恰好一个空格，必须写成 printf("你好, %d!\\n", n)';
    }
    return '所有 printf 输出中逗号后严禁空格，必须写成 printf("你好,%d!\\n", n)';
  }

  // 切换 printf 字符串字面量内部的逗号格式（改动三）：
  // 只处理双引号字符串内部的 ", " ↔ ","，函数参数分隔符等逻辑逗号不受影响。
  function toggleCommaInPrintf(code) {
    const src = String(code || '');
    const hasSpaced = /"[^"\n]*, [^"\n]*"/.test(src);
    let changed = 0;
    const out = src.replace(/"(?:[^"\\\n]|\\.)*"/g, (lit) => {
      const inner = lit.slice(1, -1);
      let next;
      if (hasSpaced) {
        next = inner.replace(/, /g, ',');
      } else {
        next = inner.replace(/,(?! )/g, ', ');
      }
      if (next !== inner) changed++;
      return '"' + next + '"';
    });
    return { code: out, changed: changed, toSpace: !hasSpaced };
  }

  /* =================== 8. 写入编辑器（三级回退） =================== */

  /* ---- 三级回退写入 ----
   * 实测：页面 input 监听会把 isTrusted=false 的程序化整段赋值回滚清空
   * （代码闪现一下即消失，站点弹「输入区为空」确认框）。
   * 第 1 级：execCommand insertText，生成的 input 事件可信，且必须在用户点击的
   *         同步调用栈内执行（前面不能有任何 await）；
   * 第 2 级：逐字符模拟真实键盘输入，每字符 8~20ms 随机间隔；
   * 第 3 级：ClipboardEvent paste 注入兜底。
   * 每级写完延迟 500ms 回读，值不存活就降级；全部失败由调用方中止提交。
   */

  // 原生 value setter：绕过页面可能改写的实例 setter
  function nativeSetter() {
    try {
      const d = Object.getOwnPropertyDescriptor(HTMLTextAreaElement.prototype, 'value');
      return (d && d.set) || null;
    } catch (e) {
      return null;
    }
  }

  function setNativeValue(box, val) {
    const s = nativeSetter();
    if (s) s.call(box, val);
    else box.value = val;
  }

  // 比对时忽略首尾空白与 \r\n / \n 差异
  function sameCode(a, b) {
    const norm = (s) => String(s == null ? '' : s).replace(/\r\n/g, '\n').trim();
    return norm(a) === norm(b);
  }

  // 写入前清空：原生 setter 置空 + input 事件 + 等 100ms
  async function clearBox(box) {
    setNativeValue(box, '');
    box.dispatchEvent(new Event('input', { bubbles: true }));
    await sleep(100);
  }

  // 第 1 级：execCommand 插入文本（同步调用栈内执行，事件 isTrusted=true）
  function writeLevel1(box, code) {
    try {
      box.focus();
      box.select();
      document.execCommand('selectAll', false, null);
      document.execCommand('delete', false, null);
      return document.execCommand('insertText', false, code) === true;
    } catch (e) {
      return false;
    }
  }

  // 派发带完整键信息的键盘事件（keyCode/which 用 defineProperty 补只读属性）
  function fireKey(box, type, key, code, keyCode) {
    let ev = null;
    try {
      ev = new KeyboardEvent(type, {
        key: key,
        code: code,
        bubbles: true,
        cancelable: true,
      });
      Object.defineProperty(ev, 'keyCode', { get: () => keyCode });
      Object.defineProperty(ev, 'which', { get: () => keyCode });
    } catch (e) {
      ev = null;
    }
    if (ev) box.dispatchEvent(ev);
  }

  function fireInputChar(box, ch) {
    let ev = null;
    try {
      ev = new InputEvent('input', {
        data: ch,
        inputType: 'insertText',
        bubbles: true,
      });
    } catch (e) {
      ev = null;
    }
    if (!ev) ev = new Event('input', { bubbles: true });
    box.dispatchEvent(ev);
  }

  // 第 2 级：逐字符模拟真实键盘输入（核心方案）
  async function writeLevel2(box, code) {
    const chars = Array.from(code);
    const total = chars.length;
    const step = Math.max(1, Math.floor(total / 10)); // 约每 10% 更新一次日志
    // 每字符间隔由面板滑块控制（5~30ms，默认 10ms），加 ±20% 抖动更像真人
    const baseMs = Math.max(CFG.SPEED_MIN, Math.min(CFG.SPEED_MAX, state.typeMs || CFG.SPEED_DEFAULT));

    for (let i = 0; i < total; i++) {
      const ch = chars[i];
      // 换行用 Enter 键事件，Tab 用 Tab 键事件，其余用字符本身
      const isEnter = ch === '\n';
      const isTab = ch === '\t';
      const key = isEnter ? 'Enter' : (isTab ? 'Tab' : ch);
      const keyCode = isEnter ? 13 : (isTab ? 9 : ch.charCodeAt(0));

      fireKey(box, 'keydown', key, key, keyCode);
      fireKey(box, 'keypress', key, key, keyCode);

      // 原生 setter 把该字符追加到当前值末尾，再派发 insertText 输入事件
      setNativeValue(box, box.value + ch);
      fireInputChar(box, ch);

      fireKey(box, 'keyup', key, key, keyCode);

      if ((i + 1) % step === 0 || i === total - 1) {
        setStatus('正在逐字输入… ' + (i + 1) + '/' + total + ' 字符', 'busy');
        log('逐字输入进度 ' + (i + 1) + '/' + total);
      }

      // 间隔 = 滑块值 ±20% 抖动（预估耗时按滑块值计算）
      const jitter = Math.round(baseMs * 0.2 * (Math.random() * 2 - 1));
      await sleep(Math.max(1, baseMs + jitter));
    }

    // 整段写完补一次 blur 和 change
    box.dispatchEvent(new Event('blur', { bubbles: true }));
    box.dispatchEvent(new Event('change', { bubbles: true }));
    return true;
  }

  // 第 3 级：粘贴事件注入（兜底）
  function writeLevel3(box, code) {
    try {
      const dt = new DataTransfer();
      dt.setData('text/plain', code);
      const ev = new ClipboardEvent('paste', {
        clipboardData: dt,
        bubbles: true,
        cancelable: true,
      });
      // 部分浏览器构造时不接受 clipboardData，这里兜底挂上
      if (!ev.clipboardData) {
        Object.defineProperty(ev, 'clipboardData', { value: dt });
      }
      box.dispatchEvent(ev);
      return true;
    } catch (e) {
      return false;
    }
  }

  // 回退编排：每级写完 500ms 回读，不存活就降级；返回 {level, ms} 或 null
  // 快速模式开：先试第 1 级 execCommand 整写，失败降级逐字（改动四）；
  // 快速模式关（默认）：强制逐字键盘，粘贴注入仅作最后兜底。
  async function writeWithFallback(box, code) {
    const t0 = Date.now();
    const levels = [];
    if (state.fastMode) {
      levels.push({ name: '第 1 级 execCommand', run: () => writeLevel1(box, code), typed: false });
    }
    levels.push({ name: '第 2 级 逐字键盘', run: () => writeLevel2(box, code), typed: true });
    levels.push({ name: '第 3 级 粘贴注入', run: () => writeLevel3(box, code), typed: true });

    for (let i = 0; i < levels.length; i++) {
      const lv = levels[i];
      log('尝试' + lv.name + '写入…');
      setStatus('正在写入（' + lv.name + '）…', 'busy');

      let ok = false;
      try {
        ok = await lv.run();
      } catch (e) {
        log(lv.name + '执行异常：' + errMsg(e));
        ok = false;
      }

      await sleep(500); // 每级写入后延迟 500ms 回读校验
      const cur = box.value || '';
      if (ok && cur.length > 0 && sameCode(cur, code)) {
        const ms = Date.now() - t0;
        log('✅ ' + lv.name + '写入成功，耗时 ' + (ms / 1000).toFixed(1) + 's');
        setStatus('✅ ' + lv.name + '写入成功（' + (ms / 1000).toFixed(1) + 's）', 'ok');
        return { level: i + 1, ms: ms, typed: lv.typed };
      }
      log(lv.name + '回读不存活（当前 ' + cur.length + ' 字符），降级下一级');

      // 降级前重新清空，避免残留半截内容
      await clearBox(box);
    }
    return null;
  }

  /* =================== 9. 结果检测 =================== */

  function collectTexts(re, limit) {
    const out = [];
    if (!document.body) return out;
    const walker = document.createTreeWalker(document.body, NodeFilter.SHOW_TEXT, null);
    let node;
    while ((node = walker.nextNode())) {
      const raw = node.nodeValue;
      if (!raw || raw.length > 500) continue;
      if (!re.test(raw)) continue;
      const p = node.parentElement;
      if (!p || (panel && panel.contains(p))) continue;
      if (!p.getClientRects().length) continue;
      const s = raw.replace(/\s+/g, ' ').trim();
      if (s && out.indexOf(s) === -1) out.push(s);
      if (out.length >= (limit || 20)) break;
    }
    return out;
  }

  function snapshot() {
    return {
      perfect: collectTexts(PERFECT_RE),
      score: collectTexts(SCORE_RE),
      readonly: collectTexts(READONLY_RE),
      fail: collectTexts(FAIL_RE),
    };
  }

  // 终态检测：页面出现「试炼已结束 / 只读归档 / 已归档」说明本题已无法再作答
  function isTrialEnded() {
    const re = /试炼已结束|只读归档|已归档/;
    if (collectTexts(re, 3).length > 0) return true;
    // 兜底：collectTexts 对节点长度/可见性有限制，可能漏检，直接扫可见文本
    try {
      const t = (document.body && document.body.innerText) || '';
      if (re.test(t)) return true;
    } catch (e) { /* ignore */ }
    return false;
  }

  function hasNew(before, now) {
    if (!now || !now.length) return false;
    if (now.length > before.length) return true;
    for (let i = 0; i < now.length; i++) {
      if (before.indexOf(now[i]) === -1) return true;
    }
    return false;
  }

  function pickNew(before, now) {
    for (let i = 0; i < now.length; i++) {
      if (before.indexOf(now[i]) === -1) return now[i];
    }
    return now[0] || '';
  }

  function detectOutcome(before) {
    const now = {
      perfect: collectTexts(PERFECT_RE),
      score: collectTexts(SCORE_RE),
      readonly: collectTexts(READONLY_RE),
      fail: collectTexts(FAIL_RE),
    };

    if (hasNew(before.perfect, now.perfect)) {
      const main = pickNew(before.perfect, now.perfect);
      const extra = pickNew(before.score, now.score);
      const merged = extra && main.indexOf(extra) === -1 ? main + ' · ' + extra : main;
      return { ok: true, text: merged };
    }
    if (hasNew(before.score, now.score)) {
      return { ok: true, text: pickNew(before.score, now.score) };
    }
    if (hasNew(before.fail, now.fail)) {
      return { ok: false, text: pickNew(before.fail, now.fail) };
    }
    return null;
  }

  // 只读归档 / 编辑器锁定：只能证明“提交成功”，不能证明“通过”，
  // 所以单独作为软信号，拿到后再等一会儿看有没有分数。
  function detectSoftLock(before) {
    const now = { readonly: collectTexts(READONLY_RE) };
    if (hasNew(before.readonly, now.readonly)) {
      return { ok: true, text: '已提交（只读归档）' };
    }
    const ta = findTextarea();
    if (ta && isLockedInput(ta)) {
      return { ok: true, text: '已提交（编辑器已锁定）' };
    }
    return null;
  }

  /* ---- 改动五：判题详情提取（独立路径，不复用 collectTexts 的 500 字符上限） ---- */

  // 按标签定位相邻文本块：优先标签节点的下一个兄弟元素（React 常见结构），
  // 否则取父块文本去掉标签前缀；返回原始多行文本，不做长度截断。
  function extractLabeledText(labels) {
    if (!document.body) return '';
    const walker = document.createTreeWalker(document.body, NodeFilter.SHOW_TEXT, null);
    let node;
    while ((node = walker.nextNode())) {
      const raw = (node.nodeValue || '').trim();
      if (!raw || raw.length > 40) continue; // 标签本身很短，输出块不受此限
      const hit = labels.find((l) => raw === l || raw === l + '：' || raw === l + ':');
      if (!hit) continue;
      const p = node.parentElement;
      if (!p || (panel && panel.contains(p))) continue;
      if (!p.getClientRects().length) continue;

      const sib = p.nextElementSibling;
      if (sib && !(panel && panel.contains(sib))) {
        // 保留块内换行原貌，仅去首尾空白（innerText 对末尾换行不可靠，不强求）
        const t = (sib.innerText || sib.textContent || '').trim();
        if (t) return t;
      }
      const gp = p.parentElement;
      if (gp && !(panel && panel.contains(gp))) {
        let t = (gp.innerText || gp.textContent || '').trim();
        const at = t.indexOf(raw);
        if (at === 0) t = t.slice(raw.length).replace(/^[:：\s]+/, '');
        if (t) return t;
      }
    }
    return '';
  }

  // 逐字符 diff：指出第一个不同字符位置及两侧内容（\n 显示为 ⏎ 便于看换行差异）
  function diffOutputs(expected, actual) {
    const a = String(expected == null ? '' : expected);
    const b = String(actual == null ? '' : actual);
    const n = Math.min(a.length, b.length);
    let i = 0;
    while (i < n && a[i] === b[i]) i++;
    if (i === n && a.length === b.length) return '期望与实际输出逐字符一致';
    const vis = (s) => s.replace(/\n/g, '⏎').replace(/\t/g, '→');
    return '第一个不同字符在第 ' + (i + 1) + ' 位：期望[' + vis(a.slice(i, i + 24)) +
      '] 实际[' + vis(b.slice(i, i + 24)) + ']（期望 ' + a.length + ' 字符 / 实际 ' + b.length + ' 字符）';
  }

  // 「检测判题结果」按钮（改动一）：手动提交后按一下才抓结果记数，熔断仅由它驱动
  async function stepCheckResult() {
    const before = state.lastSnapshot || snapshot();
    setStatus('正在检测判题结果…', 'busy');

    let outcome = null;
    const start = Date.now();
    while (Date.now() - start < CFG.CHECK_TIMEOUT) {
      outcome = detectOutcome(before);
      if (outcome) break;
      await sleep(CFG.POLL_MS);
    }
    if (!outcome) {
      // 无新结果文案时，用「只读归档/锁定」软信号判断是否已提交
      const soft = detectSoftLock(before);
      if (soft) {
        const fails = collectTexts(FAIL_RE);
        outcome = fails.length ? { ok: false, text: fails[0] } : soft;
      }
    }
    if (!outcome) {
      log('未检测到新的判题结果：请先手动点击「交付试炼」，看到结果后再按本按钮');
      setStatus('未检测到判题结果（先手动提交再检测）', 'warn');
      return false;
    }

    handleOutcome(outcome);
    state.lastSnapshot = snapshot(); // 记数后刷新基线，避免重复计同一次结果
    return true;
  }

  // 判题结果处理（改动五：失败时提取期望/实际输出并逐字符 diff）
  function handleOutcome(outcome) {
    if (!outcome.ok) {
      const tripped = recordFailure(outcome.text);
      if (!tripped) setStatus('判题未通过：' + outcome.text, 'err');
      log('⚠️ 判题结果：' + outcome.text);

      try {
        const expected = extractLabeledText(['期望输出', '标准输出', '预期输出']);
        const actual = extractLabeledText(['实际输出', '你的输出']);
        if (expected && actual) {
          log('判题详情 · ' + diffOutputs(expected, actual));
          log('期望输出全文：' + expected.replace(/\n/g, '⏎'));
          log('实际输出全文：' + actual.replace(/\n/g, '⏎'));
        } else {
          log('请核对输出格式是否与题目用例逐字符一致：空格/标点/换行');
        }
      } catch (e) {
        log('请核对输出格式是否与题目用例逐字符一致：空格/标点/换行');
      }
      log('提示：可点「切换逗号格式」换一种格式后重新「填入代码」；若页面已显示「只读归档/试炼已结束」，本题无法再交');
      return;
    }

    state.failures = 0;
    updateFailLabel();
    setStatus('✅ ' + outcome.text, 'ok');
    log('🎉 判题通过：' + outcome.text);
  }

  /* =================== 10. 三个动作 =================== */

  async function stepRead() {
    setStatus('正在读取题目…', 'busy');

    const problem = extractProblem();
    state.problem = problem;

    const composed = [
      problem.title ? '【标题】' + problem.title : '',
      problem.description || '（未识别到描述）',
    ].filter(Boolean).join('\n\n');

    problemBox.value = composed;

    log('读取成功：' + (problem.title || '(无标题)') + '，正文 ' + problem.description.length + ' 字');
    setStatus('已读取题目，请核对', 'ok');
    return problem;
  }

  async function stepGenerate() {
    if (!state.problem || !problemBox.value.trim()) {
      log('尚未读取题目，先自动读取一次');
      await stepRead();
    }

    setStatus('正在调用 DeepSeek 生成代码…', 'busy');
    log('调用 ' + CFG.MODEL + '（temperature=' + CFG.TEMPERATURE + '）…');

    // 改动四：下拉当前值传入 callDeepSeek；auto 不追加，沿用 SYS_PROMPT 兜底
    const raw = await callDeepSeek(state.problem, state.formatMode);
    const code = sanitizeCode(raw);

    if (!code) throw new Error('模型返回为空');
    if (!/^[ \t]*#/m.test(code)) log('⚠️ 返回内容不是以 # 开头，可能不是完整程序，请核对');

    state.code = code;
    codeBox.value = code;
    // 打印题目「例如…」示例行，便于人工核对空格/标点与生成代码是否逐字符一致
    const exampleLine = (state.problem.description || '')
      .split('\n')
      .find((l) => l.includes('例如'));
    if (exampleLine) log('题目示例行：' + exampleLine.trim().slice(0, 80));
    updateSpeedEstimate();
    updateToggleCommaUI();
    state.lastFormat = state.formatMode === 'auto' ? '' : state.formatMode;
    log('本次输出格式：' + (state.lastFormat ? formatLabel(state.lastFormat) : '自动判断（沿用系统提示词兜底）'));
    log('代码已生成（' + code.length + ' 字符），点「填入代码」写入手写框');
    setStatus('已生成代码，点「填入代码」写入', 'ok');
    return code;
  }

  // 提醒去手动提交（改动一）：提示音 + 面板边框闪烁，由「提交前确认」勾选控制
  function beep() {
    try {
      const AC = window.AudioContext || window.webkitAudioContext;
      if (!AC) return;
      const ctx = new AC();
      const osc = ctx.createOscillator();
      const gain = ctx.createGain();
      osc.type = 'sine';
      osc.frequency.value = 880;
      gain.gain.value = 0.08;
      osc.connect(gain);
      gain.connect(ctx.destination);
      osc.start();
      setTimeout(() => {
        try { osc.stop(); ctx.close(); } catch (e) { /* ignore */ }
      }, 200);
    } catch (e) { /* ignore */ }
  }

  function flashPanel() {
    if (!panel) return;
    let n = 0;
    const timer = setInterval(() => {
      n++;
      panel.style.borderColor = n % 2 ? '#4ade80' : 'rgba(120,150,200,.35)';
      panel.style.boxShadow = n % 2 ? '0 0 24px rgba(74,222,128,.8)' : '0 16px 40px rgba(0,0,0,.5)';
      if (n >= 6) {
        clearInterval(timer);
        panel.style.borderColor = 'rgba(120,150,200,.35)';
        panel.style.boxShadow = '0 16px 40px rgba(0,0,0,.5)';
      }
    }, 300);
  }

  function remindManualSubmit() {
    beep();
    flashPanel();
  }

  // 切换逗号格式（改动三）：只改 printf 字符串字面量内部逗号，代码已生成才可用
  function updateToggleCommaUI() {
    if (!btnToggleComma) return;
    const has = !!((codeBox && codeBox.value || '').trim() || state.code);
    btnToggleComma.disabled = !has;
    btnToggleComma.style.opacity = has ? '1' : '0.5';
    btnToggleComma.style.cursor = has ? 'pointer' : 'not-allowed';
  }

  function onToggleComma() {
    const cur = (codeBox.value || '').trim() || state.code;
    if (!cur) {
      setStatus('请先生成代码，再切换逗号格式', 'warn');
      return;
    }
    const res = toggleCommaInPrintf(cur);
    if (!res.changed) {
      log('未找到可切换的字符串内逗号（printf 字面量里没有逗号）');
      setStatus('没有可切换的逗号', 'warn');
      return;
    }
    state.code = res.code;
    codeBox.value = res.code;
    state.lastFormat = res.toSpace ? 'space' : 'nospace';
    updateSpeedEstimate();
    log('已切换 ' + res.changed + ' 处字符串内逗号 → ' + formatLabel(state.lastFormat));
    setStatus('格式已切换，请重新点「填入代码」', 'ok');
  }

  // 速度滑块旁的当前值与预估耗时（改动四：预估 = 代码长度 × 间隔）
  function updateSpeedEstimate() {
    if (!speedValEl) return;
    const len = ((codeBox && codeBox.value) || state.code || '').length;
    const est = len ? '，预估耗时 ≈ ' + (len * state.typeMs / 1000).toFixed(1) + 's' : '';
    speedValEl.textContent = state.typeMs + 'ms' + est;
  }

  // 半自动填入（改动一）：写入手写框 + 终校验通过后即停止，绝不代点「交付试炼」
  async function stepFillCode() {
    const ta = findTextareaStrict();

    if (isLockedInput(ta)) {
      console.warn('[C助手] 本题已提交，请进入下一关');
      log('编辑器为只读/禁用，已中止（本题已提交，请进入下一关）');
      setStatus('本题已提交，请进入下一关', 'warn');
      return false;
    }

    // 终态门禁：试炼已结束/答案已归档时，写入只会产生无效动作
    if (isTrialEnded()) {
      log('检测到「试炼已结束/只读归档」，本题已无法再作答，已中止写入');
      setStatus('本题试炼已结束（只读归档），请刷新页面或进入下一关', 'warn');
      return false;
    }

    // 优先用预览框里（可能被手动改过/切换过逗号格式）的内容
    let code = (codeBox.value || '').trim();
    if (!code && state.code) {
      code = state.code.trim();
      log('预览框为空，改用内存中缓存的代码（' + code.length + ' 字符）');
    }
    if (!code) throw new Error('代码为空，请先点「生成代码」');

    // 完整代码打到控制台，方便事后核对
    console.log('%c[C助手] 即将填入的完整代码：', 'color:#60a5fa;font-weight:bold');
    console.log(code);

    // 填入前快照：供「检测判题结果」按钮比对新增结果（改动一）
    state.lastSnapshot = snapshot();

    // 写入前先清空输入框：原生 setter 置空 + input + 等 100ms（保留）
    await clearBox(ta);

    // 快速模式开：先试 execCommand 整写再降级；关：强制逐字（改动四）
    const wr = await writeWithFallback(ta, code);
    if (!wr) {
      throw new Error('写入被回滚，请改用手动粘贴（各级写入均不存活）');
    }

    // 全部写完 800ms 后终校验（忽略首尾空白与 \r\n 差异）（保留）
    await sleep(800);
    if (!sameCode(ta.value, code)) {
      throw new Error('写入被回滚，请改用手动粘贴（终校验不一致，当前 ' + (ta.value || '').length + ' 字符）');
    }
    log('终校验通过（' + code.length + ' 字符）');

    // 写入完成即停止：绿色提示 + 本次格式 + 层级耗时（改动一/二/四）
    const fmtText = state.lastFormat ? formatLabel(state.lastFormat) : '未指定（可重新生成）';
    log('本次输出格式：' + fmtText);
    log('✅ 代码已填入（第 ' + wr.level + ' 级写入，耗时 ' + (wr.ms / 1000).toFixed(1) + 's），请检查后手动点击「交付试炼」提交');
    setStatus('✅ 代码已填入，请检查后手动点击「交付试炼」提交', 'ok');

    // 「提交前确认」勾选 = 写入完成后响铃 + 闪烁提醒去提交（改动一）
    if (state.confirmBeforeSubmit) remindManualSubmit();

    log('手动提交并看到结果后，点「检测判题结果」按钮抓取详情与记数');
    return true;
  }

  /* =================== 11. 熔断 =================== */

  function updateFailLabel() {
    if (!failEl) return;
    failEl.textContent = '连续失败 ' + state.failures + '/' + CFG.MAX_CONSECUTIVE_FAIL;
    failEl.style.color = state.failures > 0 ? '#f87171' : '#6b7280';
  }

  function recordFailure(reason) {
    state.failures++;
    updateFailLabel();
    log('❌ 提交失败（连续 ' + state.failures + '/' + CFG.MAX_CONSECUTIVE_FAIL + '）：' + reason);

    if (state.failures >= CFG.MAX_CONSECUTIVE_FAIL) {
      if (panel) panel.style.borderColor = '#f87171';
      setStatus('⛔ 已熔断：连续 ' + CFG.MAX_CONSECUTIVE_FAIL + ' 次提交失败', 'err');
      log('⛔ 熔断触发：连续 ' + CFG.MAX_CONSECUTIVE_FAIL + ' 次提交失败，请人工介入检查页面。');
      log('   → 处理完问题后，点状态栏的「重置熔断」再继续。');
      try {
        window.alert('C 练习助手：连续 ' + CFG.MAX_CONSECUTIVE_FAIL + ' 次提交失败，已停止。请人工检查页面后再继续。');
      } catch (e) { /* ignore */ }
      return true;
    }
    return false;
  }

  function resetBreaker() {
    state.failures = 0;
    updateFailLabel();
    if (panel) panel.style.borderColor = 'rgba(120,150,200,.35)';
    setStatus('熔断计数已重置', 'ok');
    log('熔断计数已手动重置');
  }

  /* =================== 12. 面板 =================== */

  function setStatus(text, kind) {
    if (!statusEl) return;
    statusEl.textContent = text;
    const colors = {
      ok: '#4ade80',
      err: '#f87171',
      warn: '#fbbf24',
      busy: '#60a5fa',
      info: '#9aa4b2',
    };
    statusEl.style.color = colors[kind] || colors.info;
  }

  function log(msg) {
    const line = document.createElement('div');
    let time = '';
    try {
      time = new Date().toLocaleTimeString('zh-CN', { hour12: false });
    } catch (e) {
      time = '';
    }
    line.textContent = '[' + time + '] ' + msg;
    if (logEl) {
      logEl.appendChild(line);
      while (logEl.childElementCount > 120) logEl.removeChild(logEl.firstChild);
      logEl.scrollTop = logEl.scrollHeight;
    }
    try {
      console.log('[C助手] ' + msg);
    } catch (e) { /* ignore */ }
  }

  function setBusyUI(busy) {
    [btnRead, btnGen, btnFill, btnCheckResult].forEach((b) => {
      if (!b) return;
      b.disabled = busy;
      b.style.opacity = busy ? '0.55' : '1';
      b.style.cursor = busy ? 'not-allowed' : 'pointer';
    });
  }

  function mkButton(label, bg, border) {
    const b = make(
      'button',
      {
        flex: '1 1 0',
        padding: '8px 4px',
        fontSize: '12px',
        fontWeight: '600',
        color: '#eef2f8',
        background: bg,
        border: '1px solid ' + border,
        borderRadius: '8px',
        cursor: 'pointer',
        transition: 'filter .15s',
        whiteSpace: 'nowrap',
      },
      { type: 'button', text: label }
    );
    b.addEventListener('mouseenter', () => { b.style.filter = 'brightness(1.15)'; });
    b.addEventListener('mouseleave', () => { b.style.filter = 'none'; });
    return b;
  }

  function mkCheck(label, checked, onChange) {
    const wrap = make('label', {
      display: 'inline-flex',
      alignItems: 'center',
      gap: '6px',
      cursor: 'pointer',
      userSelect: 'none',
      color: '#c3cad6',
      fontSize: '12px',
    });
    const input = make('input', { width: '14px', height: '14px', cursor: 'pointer', accentColor: '#3b82f6' });
    input.type = 'checkbox';
    input.checked = !!checked;
    input.addEventListener('change', () => onChange(input.checked));
    const span = make('span', null, { text: label });
    wrap.appendChild(input);
    wrap.appendChild(span);

    Object.defineProperty(wrap, 'checked', {
      get() { return input.checked; },
      set(v) { input.checked = !!v; },
      configurable: true,
    });
    return wrap;
  }

  // 下拉工厂（改动二）：内联样式与面板一致，返回 {row, select}
  function mkSelect(labelText, options, value, onChange) {
    const row = make('div', {
      display: 'flex',
      alignItems: 'center',
      gap: '8px',
      marginTop: '8px',
    });
    row.appendChild(make('span', { fontSize: '12px', color: '#c3cad6', whiteSpace: 'nowrap' }, { text: labelText }));
    const sel = make('select', {
      flex: '1 1 auto',
      padding: '4px 6px',
      fontSize: '12px',
      color: '#e6e9ef',
      background: '#0f141b',
      border: '1px solid rgba(120,150,200,.25)',
      borderRadius: '6px',
      outline: 'none',
      cursor: 'pointer',
    });
    options.forEach((opt) => {
      sel.appendChild(make('option', null, { value: opt[0], text: opt[1] }));
    });
    sel.value = value;
    sel.addEventListener('change', () => onChange(sel.value));
    row.appendChild(sel);
    return { row: row, select: sel };
  }

  // 滑块工厂（改动二）：返回 {row, input, valEl}，valEl 显示当前值与预估耗时
  function mkSlider(labelText, min, max, value, onInput) {
    const row = make('div', {
      display: 'flex',
      alignItems: 'center',
      gap: '8px',
      marginTop: '8px',
    });
    row.appendChild(make('span', { fontSize: '12px', color: '#c3cad6', whiteSpace: 'nowrap' }, { text: labelText }));
    const input = make('input', { flex: '1 1 auto', accentColor: '#3b82f6', cursor: 'pointer' });
    input.type = 'range';
    input.min = String(min);
    input.max = String(max);
    input.step = '1';
    input.value = String(value);
    const valEl = make('span', { fontSize: '11px', color: '#9aa4b2', whiteSpace: 'nowrap' }, { text: '' });
    input.addEventListener('input', () => onInput(parseInt(input.value, 10)));
    row.appendChild(input);
    row.appendChild(valEl);
    return { row: row, input: input, valEl: valEl };
  }

  function mkSectionLabel(text) {
    return make('div', {
      margin: '10px 0 4px',
      fontSize: '11px',
      fontWeight: '700',
      letterSpacing: '0.5px',
      color: '#7d8aa0',
      textTransform: 'uppercase',
    }, { text: text });
  }

  function buildPanel() {
    panel = make(
      'div',
      {
        position: 'fixed',
        top: '12px',
        right: '12px',
        zIndex: '2147483000',
        width: '388px',
        maxWidth: '94vw',
        maxHeight: '88vh',
        overflowY: 'auto',
        overflowX: 'hidden',
        background: 'rgba(18,22,29,.97)',
        color: '#e6e9ef',
        border: '1px solid rgba(120,150,200,.35)',
        borderRadius: '12px',
        boxShadow: '0 16px 40px rgba(0,0,0,.5)',
        fontFamily: '-apple-system,BlinkMacSystemFont,"Segoe UI","PingFang SC","Microsoft YaHei",sans-serif',
        fontSize: '12px',
        lineHeight: '1.55',
        textAlign: 'left',
        boxSizing: 'border-box',
        padding: '10px 12px 12px',
        isolation: 'isolate',
      },
      { id: 'c-helper-panel', 'data-gustc-helper': '1' }
    );

    /* —— 头部：标题 + 折叠 + 关闭，可拖动 —— */
    const header = make('div', {
      display: 'flex',
      alignItems: 'center',
      gap: '8px',
      cursor: 'move',
      userSelect: 'none',
      paddingBottom: '8px',
      borderBottom: '1px solid rgba(120,150,200,.18)',
    });

    const dot = make('span', {
      width: '8px',
      height: '8px',
      borderRadius: '50%',
      background: '#4ade80',
      boxShadow: '0 0 8px #4ade80',
      flex: '0 0 auto',
    });

    const hTitle = make('span', { fontWeight: '700', fontSize: '13px', color: '#93c5fd' }, { text: 'C 练习助手 v' + VERSION });
    const hSpacer = make('span', { flex: '1 1 auto' });

    foldBtn = make('button', {
      padding: '2px 8px',
      fontSize: '11px',
      color: '#c3cad6',
      background: 'transparent',
      border: '1px solid rgba(120,150,200,.35)',
      borderRadius: '6px',
      cursor: 'pointer',
    }, { type: 'button', text: '折叠' });

    const closeBtn = make('button', {
      padding: '2px 7px',
      fontSize: '13px',
      lineHeight: '1',
      color: '#c3cad6',
      background: 'transparent',
      border: '1px solid rgba(120,150,200,.35)',
      borderRadius: '6px',
      cursor: 'pointer',
    }, { type: 'button', text: '×' });

    header.appendChild(dot);
    header.appendChild(hTitle);
    header.appendChild(hSpacer);
    header.appendChild(foldBtn);
    header.appendChild(closeBtn);

    /* —— 主体 —— */
    bodyWrap = make('div');

    const btnRow = make('div', { display: 'flex', gap: '6px', marginTop: '10px' });
    btnRead = mkButton('读取题目', '#2b3648', '#3b465c');
    btnGen = mkButton('生成代码', '#1d4ed8', '#3b82f6');
    btnFill = mkButton('填入代码', '#15803d', '#22c55e');
    btnRow.appendChild(btnRead);
    btnRow.appendChild(btnGen);
    btnRow.appendChild(btnFill);

    // 「提交前确认」保留，语义改为：写入完成后响铃 + 闪烁提醒去手动提交（改动一）
    confirmToggle = mkCheck('提交前确认', state.confirmBeforeSubmit, (v) => {
      state.confirmBeforeSubmit = v;
      gmSet(CFG.CONFIRM_STORE, v);
      log('提交前确认：' + (v ? '开启（填入完成后响铃 + 闪烁提醒去提交）' : '关闭（填入完成后不提醒）'));
    });

    // 快速模式开关（改动四）：开=先试 execCommand 整写再降级；关=强制逐字
    fastToggle = mkCheck('快速模式', state.fastMode, (v) => {
      state.fastMode = v;
      gmSet(CFG.FAST_STORE, v);
      log('快速模式：' + (v ? '开启（先试 execCommand 整写，失败降级逐字）' : '关闭（强制逐字输入）'));
    });

    const toggleRow = make('div', {
      display: 'flex',
      alignItems: 'center',
      gap: '12px',
      marginTop: '8px',
      flexWrap: 'wrap',
    });
    toggleRow.appendChild(confirmToggle);
    toggleRow.appendChild(fastToggle);

    // 输出格式下拉（改动二，mkSelect 工厂）：自动判断 / 逗号后带空格 / 逗号后不带空格
    const fmtCtl = mkSelect('输出格式', [
      ['auto', '自动判断（默认）'],
      ['space', '逗号后带空格'],
      ['nospace', '逗号后不带空格'],
    ], state.formatMode, (v) => {
      state.formatMode = v;
      gmSet(CFG.FORMAT_STORE, v);
      log('输出格式选择：' + (v === 'auto' ? '自动判断' : formatLabel(v)) + '（下次生成生效）');
    });
    const formatRow = fmtCtl.row;
    formatSelect = fmtCtl.select;

    // 输入速度滑块（改动二/四，mkSlider 工厂）：5~30ms，默认 10ms，旁显预估耗时
    const speedCtl = mkSlider('输入速度', CFG.SPEED_MIN, CFG.SPEED_MAX, state.typeMs, (v) => {
      state.typeMs = isNaN(v) ? CFG.SPEED_DEFAULT : Math.max(CFG.SPEED_MIN, Math.min(CFG.SPEED_MAX, v));
      gmSet(CFG.SPEED_STORE, state.typeMs);
      updateSpeedEstimate();
    });
    const speedRow = speedCtl.row;
    speedInput = speedCtl.input;
    speedValEl = speedCtl.valEl;

    // 切换逗号格式按钮（改动三）：代码已生成才可用
    const commaRow = make('div', { marginTop: '8px' });
    btnToggleComma = make('button', {
      width: '100%',
      padding: '6px 8px',
      fontSize: '12px',
      fontWeight: '600',
      color: '#eef2f8',
      background: '#3b3648',
      border: '1px solid #5b465c',
      borderRadius: '8px',
      cursor: 'pointer',
    }, { type: 'button', text: '切换逗号格式（仅 printf 字符串内）' });
    btnToggleComma.addEventListener('click', onToggleComma);
    commaRow.appendChild(btnToggleComma);

    // 检测判题结果按钮（改动一/五）：手动提交后按一下才抓结果记数
    const checkRow = make('div', { marginTop: '8px' });
    btnCheckResult = make('button', {
      width: '100%',
      padding: '6px 8px',
      fontSize: '12px',
      fontWeight: '600',
      color: '#eef2f8',
      background: '#1e3a5f',
      border: '1px solid #3b82f6',
      borderRadius: '8px',
      cursor: 'pointer',
    }, { type: 'button', text: '检测判题结果（手动提交后点）' });
    checkRow.appendChild(btnCheckResult);

    const statusRow = make('div', {
      display: 'flex',
      alignItems: 'flex-start',
      gap: '8px',
      marginTop: '10px',
      padding: '7px 9px',
      background: 'rgba(255,255,255,.04)',
      border: '1px solid rgba(120,150,200,.18)',
      borderRadius: '8px',
    });

    statusEl = make('div', {
      flex: '1 1 auto',
      fontSize: '12px',
      color: '#9aa4b2',
      wordBreak: 'break-word',
    }, { text: '就绪' });

    const resetBtn = make('button', {
      flex: '0 0 auto',
      padding: '2px 6px',
      fontSize: '10px',
      color: '#9aa4b2',
      background: 'transparent',
      border: '1px solid rgba(120,150,200,.28)',
      borderRadius: '5px',
      cursor: 'pointer',
    }, { type: 'button', text: '重置熔断' });

    statusRow.appendChild(statusEl);
    statusRow.appendChild(resetBtn);

    failEl = make('div', {
      marginTop: '4px',
      fontSize: '10px',
      color: '#6b7280',
      textAlign: 'right',
    }, { text: '连续失败 0/' + CFG.MAX_CONSECUTIVE_FAIL });

    // 题目文本框
    const problemLabel = mkSectionLabel('题目（可编辑）');
    problemBox = make(
      'textarea',
      {
        width: '100%',
        height: '110px',
        boxSizing: 'border-box',
        resize: 'vertical',
        padding: '7px 8px',
        fontSize: '11.5px',
        lineHeight: '1.5',
        color: '#c3cad6',
        background: '#0f141b',
        border: '1px solid rgba(120,150,200,.22)',
        borderRadius: '6px',
        outline: 'none',
        whiteSpace: 'pre-wrap',
      },
      { spellcheck: 'false', wrap: 'soft', placeholder: '点「读取题目」后，标题与描述会显示在这里' }
    );

    // 代码预览
    const codeLabel = mkSectionLabel('代码预览（可编辑）');
    codeBox = make(
      'textarea',
      {
        width: '100%',
        height: '190px',
        boxSizing: 'border-box',
        resize: 'vertical',
        padding: '8px',
        fontSize: '11.5px',
        lineHeight: '1.5',
        fontFamily: 'ui-monospace,SFMono-Regular,Menlo,Consolas,monospace',
        color: '#d6e2f0',
        background: '#0d1117',
        border: '1px solid rgba(120,150,200,.25)',
        borderRadius: '6px',
        outline: 'none',
      },
      { spellcheck: 'false', wrap: 'off', placeholder: '生成的代码会出现在这里，可以手动修改后再填入' }
    );
    codeBox.addEventListener('input', () => {
      updateToggleCommaUI();
      updateSpeedEstimate();
    });

    // 日志
    const logLabel = mkSectionLabel('日志');
    logEl = make('div', {
      height: '84px',
      overflowY: 'auto',
      fontSize: '10.5px',
      lineHeight: '1.5',
      color: '#8b95a7',
      background: 'rgba(0,0,0,.35)',
      border: '1px solid rgba(120,150,200,.16)',
      borderRadius: '6px',
      padding: '6px 8px',
      wordBreak: 'break-word',
    });

    bodyWrap.appendChild(btnRow);
    bodyWrap.appendChild(toggleRow);
    bodyWrap.appendChild(formatRow);
    bodyWrap.appendChild(speedRow);
    bodyWrap.appendChild(commaRow);
    bodyWrap.appendChild(checkRow);
    bodyWrap.appendChild(statusRow);
    bodyWrap.appendChild(failEl);
    bodyWrap.appendChild(problemLabel);
    bodyWrap.appendChild(problemBox);
    bodyWrap.appendChild(codeLabel);
    bodyWrap.appendChild(codeBox);
    bodyWrap.appendChild(logLabel);
    bodyWrap.appendChild(logEl);

    panel.appendChild(header);
    panel.appendChild(bodyWrap);

    /* —— 事件 —— */
    btnRead.addEventListener('click', () => {
      runExclusive(stepRead);
    });
    btnGen.addEventListener('click', () => {
      runExclusive(stepGenerate);
    });
    btnFill.addEventListener('click', () => {
      runExclusive(stepFillCode);
    });
    resetBtn.addEventListener('click', resetBreaker);
    btnCheckResult.addEventListener('click', () => {
      runExclusive(stepCheckResult);
    });

    updateSpeedEstimate();
    updateToggleCommaUI();

    // 折叠 / 展开（默认展开）
    foldBtn.addEventListener('click', () => {
      state.collapsed = !state.collapsed;
      bodyWrap.style.display = state.collapsed ? 'none' : 'block';
      panel.style.width = state.collapsed ? 'auto' : '388px';
      foldBtn.textContent = state.collapsed ? '展开' : '折叠';
    });

    closeBtn.addEventListener('click', () => {
      panel.style.display = 'none';
    });

    // 阻止事件冒泡到页面，避免触发表单/快捷键
    ['pointerdown', 'mousedown', 'click', 'keydown', 'keyup', 'keypress'].forEach((evt) => {
      panel.addEventListener(evt, (e) => { e.stopPropagation(); });
    });

    // 拖动
    let drag = null;
    header.addEventListener('pointerdown', (e) => {
      if (e.target && e.target.closest && e.target.closest('button')) return;
      const r = panel.getBoundingClientRect();
      drag = { dx: e.clientX - r.left, dy: e.clientY - r.top };
      panel.style.right = 'auto';
      panel.style.left = r.left + 'px';
      panel.style.top = r.top + 'px';
      try { header.setPointerCapture(e.pointerId); } catch (err) { /* ignore */ }
    });
    header.addEventListener('pointermove', (e) => {
      if (!drag) return;
      panel.style.left = Math.max(0, e.clientX - drag.dx) + 'px';
      panel.style.top = Math.max(0, e.clientY - drag.dy) + 'px';
    });
    header.addEventListener('pointerup', () => { drag = null; });
    header.addEventListener('pointercancel', () => { drag = null; });

    document.body.appendChild(panel);
  }

  /* =================== 13. 执行包装 =================== */

  async function runExclusive(fn) {
    if (state.busy) {
      setStatus('正在处理中，请稍候…', 'warn');
      return;
    }
    state.busy = true;
    setBusyUI(true);
    try {
      await fn();
    } catch (e) {
      const m = errMsg(e);
      log('❌ ' + m);
      setStatus(m, 'err');
    } finally {
      state.busy = false;
      setBusyUI(false);
    }
  }

  /* =================== 14. 菜单 =================== */

  function registerMenus() {
    if (typeof GM_registerMenuCommand !== 'function') {
      try { console.warn('[C助手] GM_registerMenuCommand 不可用，右键菜单未注册'); } catch (e) { /* ignore */ }
      return;
    }
    try {
      GM_registerMenuCommand('显示 / 隐藏面板', () => {
        if (!panel) return;
        panel.style.display = panel.style.display === 'none' ? '' : 'none';
      });
      GM_registerMenuCommand('重置 DeepSeek API Key', () => {
        gmSet(CFG.KEY_STORE, '');
        log('API Key 已清除，下次生成时会重新询问');
        setStatus('API Key 已清除', 'warn');
      });
      GM_registerMenuCommand('重置熔断计数', resetBreaker);
    } catch (e) {
      /* 某些环境不支持菜单命令，忽略 */
    }
  }

  /* =================== 15. 编辑器探测（MutationObserver，不轮询） =================== */

  function noteTextarea(ta) {
    if (ta === state.ta) return;

    const isFirst = !state.ta;
    state.ta = ta;
    state.problem = null;
    state.lastSnapshot = null; // 新题目：旧快照作废

    if (isFirst) {
      log('已找到手写代码框');
      if (!state.busy) setStatus('就绪：已找到手写代码框', 'ok');
    } else if (!state.busy && !isLockedInput(ta)) {
      log('答题区域已更新（可能是新题目）');
      setStatus('就绪：检测到新题目，请重新读取', 'ok');
    }
  }

  function watchEditor() {
    let timer = null;

    const check = () => {
      const ta = findTextarea();
      if (ta && ta !== state.ta) noteTextarea(ta);
      else if (!ta && state.ta) {
        state.ta = null;
      }
    };

    const schedule = () => {
      if (timer) return;
      timer = setTimeout(() => {
        timer = null;
        check();
      }, 400);
    };

    try {
      const mo = new MutationObserver(schedule);
      mo.observe(document.body, {
        childList: true,
        subtree: true,
        attributes: true,
        attributeFilter: ['class', 'style', 'hidden', 'readonly', 'disabled'],
      });
    } catch (e) {
      // 极老环境没有 MutationObserver，退化为低频兜底
      setInterval(check, 2000);
    }

    check();
    if (!state.ta) {
      [600, 1500, 3000].forEach((delay) => setTimeout(check, delay));
    }
  }

  /* ======================= 16. 启动 ======================= */

  function init() {
    if (!document.body) {
      setTimeout(init, 150);
      return;
    }

    state.confirmBeforeSubmit = gmGet(CFG.CONFIRM_STORE, true) !== false;
    const savedFmt = gmGet(CFG.FORMAT_STORE, 'auto');
    state.formatMode = (savedFmt === 'space' || savedFmt === 'nospace') ? savedFmt : 'auto';
    const savedMs = parseInt(gmGet(CFG.SPEED_STORE, CFG.SPEED_DEFAULT), 10);
    state.typeMs = isNaN(savedMs) ? CFG.SPEED_DEFAULT : Math.max(CFG.SPEED_MIN, Math.min(CFG.SPEED_MAX, savedMs));
    state.fastMode = gmGet(CFG.FAST_STORE, false) === true;

    buildPanel();
    registerMenus();
    updateFailLabel();

    try {
      log('脚本已注入（v' + VERSION + '）');
    } catch (e) { /* ignore */ }

    watchEditor();

    if (!state.ta) {
      setStatus('等待答题区域加载…（若一直找不到，请看控制台的 textarea 数量）', 'info');
    }
  }

  init();
})();

/* =================== v3.0.0 变更清单 ===================
 * 改动一（半自动，stepFillCode / buildPanel / stepCheckResult）：
 *   改：「填入并提交」按钮文案 → 「填入代码」；事件改接 stepFillCode。
 *   删：提交前随机延迟块（delay 循环）；btn.click() 自动点击「交付试炼」及"已点击"日志；
 *       站点弹窗自动确认 tryModalConfirm；填入后被动监测 startManualWatch。
 *   留：写入前清空 → 写入 → 800ms 终校验 → 提交前即时校验（空框/不一致/终态）整条安全网；
 *       waitForOutcome 时代的 detectOutcome / detectSoftLock / recordFailure / 连续失败计数。
 *   加：写入+终校验通过后即停，绿色状态「✅ 代码已填入，请检查后手动点击「交付试炼」提交」；
 *       「提交前确认」语义 = 写入完成后响铃一次 + 面板高亮闪烁；
 *       独立按钮「检测判题结果」：手动提交后按一下才抓结果记数，熔断仅由它驱动；
 *       填入前快照存 state.lastSnapshot 供比对，新题目时作废。
 * 改动二（buildPanel + mkSelect / mkSlider 工厂）：
 *   加：「输出格式」下拉（自动判断默认/带空格/不带空格）、「输入速度」滑块 5~30ms 默认 10ms
 *       （旁显 当前值 + 预估耗时 ≈ 代码长度 × 间隔），均 gmSet 持久化（CFG 新增
 *       FORMAT_STORE / SPEED_STORE / FAST_STORE）；控件插在 toggleRow 之后、状态栏之前。
 *   加：「快速模式」开关（默认关=强制逐字；开=先试第 1 级 execCommand 再降级）。
 * 改动三（onToggleComma / toggleCommaInPrintf）：
 *   加：「切换逗号格式」按钮，仅预览框非空可用；只替换双引号字符串字面量内部 ", " ↔ ","，
 *       函数参数分隔符不受影响；切换后更新预览并提示「格式已切换，请重新点「填入代码」」。
 * 改动四（callDeepSeek(problem, fmt) / formatPromptLine / stepGenerate）：
 *   改：下拉当前值作为参数传入 callDeepSeek；user content 末尾追加硬约束——
 *       不带空格：「所有 printf 输出中逗号后严禁空格，必须写成 printf("你好,%d!\n", n)」；
 *       带空格：「逗号后必须恰好一个空格，必须写成 printf("你好, %d!\n", n)」；
 *       自动判断：不追加，沿用 SYS_PROMPT 兜底（SYS_PROMPT 原格式行未动）。
 * 改动五（extractLabeledText / diffOutputs / handleOutcome / stepCheckResult）：
 *   加：按「期望输出/标准输出/实际输出/你的输出」标签定位相邻文本块的独立提取路径
 *       （不限长度，不复用 collectTexts 的 500 字符上限）；逐字符 diff 打印第一个不同
 *       字符位置与两侧内容（\n 显示为 ⏎）；提取不到提示「请核对输出格式是否与题目用例
 *       逐字符一致：空格/标点/换行」，try/catch 兜底不崩溃。
 * 只读边界（未动一字）：writeLevel2 逐字引擎及配套 nativeSetter / setNativeValue /
 *   sameCode / clearBox / fireKey / fireInputChar；唯一豁免为间隔行改读滑块基准值 ±20% 抖动。
 *   writeWithFallback 三级回退编排保留（第 1/3 级不删，快速模式用第 1 级）。
 * 其余原样保留：题目读取/清洗、DeepSeek 重试与 401 换 key、面板拖动/折叠/关闭、
 *   watchEditor 探测、重复挂载判断、油猴菜单、GM_ 降级包装。
 * ======================================================= */
