---
isTimeLine: true
title: Vite 8.4 来了：不重写一行配置，但把安全模型整个换掉了
date: '2026-12-03 14:48:09'
tags:
  - Vue
  - Vue3
  - vite
  - 工程化
  - 打包工具
categories:
  - 前端
  - 工程化
---

# Vite 8.4 来了：不重写一行配置，但把安全模型整个换掉了

![Vite 8.4 封面](https://static.xxytime.top/file/2026/12/03/file_1841cb205ca34c67.png)

> 发布日期：2026 年 11 月 26 日 ｜ 版本：vite@8.4.0（同日 create-vite 9.4.0）

先给结论：**这是一次「工具级」更新，不是「迁移级」更新。**

不用重写配置，不用改业务代码，没有 API 被删。Vite 团队自己在发布说明里把它定位成 tooling release —— 修的是那些你骂过但一直没修的小毛病，外加一件大事：**开发服务器的文件访问模型，从「黑名单」正式转向「白名单」。**

想先看重点的，这张表就够了 👇

| 方向      | 变化                                             | 影响面                 |
| ------- | ---------------------------------------------- | ------------------- |
| 🛡️ 安全  | 新增 `server.fs.strict: 'extended'`，可开启允许列表模式    | 所有跑 dev server 的人   |
| 🌐 规范跟进 | 动态 import 失败可由浏览器重试，Vite 同步改进 preload 助手       | 弱网、CDN 抖动场景         |
| 🎨 CSS  | `url()` 支持 subpath imports                     | 用 `#internal/*` 的项目 |
| 📦 构建产物 | worker chunk 进入 manifest，manifest 在构建环境可用      | 自研 SSR / 预加载逻辑      |
| 🧩 WASM | 支持 source phase import，直取 `WebAssembly.Module` | 用 wasm 的项目          |
| 🐛 修复   | 启动失败不关服务器、CSS 重复内联、HTML 入口副作用丢失                | 踩过坑的人               |
| ⚡ 性能    | 跳过未触及的 chunk、不配 terser 就不加载 terser             | 大项目构建               |

---

## 一、安全模型换血：黑名单的时代结束了 🛡️

这是 8.4 唯一一个「有战略意义」的改动，值得单独讲。

### 以前的机制为什么不够用

`server.fs` 是 Vite 从 2.7 就有的安全特性：当你的 dev server 可能被攻击者摸到时，阻止敏感文件被读走。

但它一直是**黑名单（block-list）思路** —— 你和 Vite 一起去列「哪些文件不能读」。

这在早期是合理的，因为 Vite 的核心特性之一就是**隐式入口点**：你不需要显式声明所有文件，import 到就算数。要维护一张「允许清单」几乎不可能。

代价是：黑名单天生只能打补丁。文件系统的怪癖、HTTP 解析的边界、编码差异……每发现一种绕过方式就补一次。官方的原话是「随着攻击数量增加」，这条路走不下去了。

### 8.4 的做法

新增了一个配置值：

```ts
// vite.config.ts
export default defineConfig({
  server: {
    fs: {
      strict: 'extended',
      allow: [],          // 关键：清空手动白名单
    },
  },
})
```

两个一起用，就切到了**允许列表模式**：只有入口点引用到的文件（含传递引用）才允许被访问。

同时「登记」的范围也扩了 —— 以前只登记 `import` 进来的模块，现在还包括：

- CSS 里 `url()` 引用的资源
- HTML 里对安全模块的引用
- 插件加载的模块（在 `strict: 'extended'` 下生效）

### 插件作者请注意 ⚠️

如果你的插件会生成一个模块，而这个模块通过**非 import 方式**引用了某个资源，用户就会被这条规则挡住。8.4 给了出口：

```ts
this.environment.addSafeModule(path)
```

顺带一提，`safeModulePaths` 现在是**按环境隔离**的，不再全局共享。多环境（client / ssr / worker）的项目要留意这个语义变化。

> 📌 官方路线图：**下个大版本默认切到允许列表**。现在不动，将来会被动。

![黑名单与白名单模型对比](https://static.xxytime.top/file/2026/12/03/file_6c1fc26124c14ece.png)

---

## 二、动态 import 失败，现在可以重试了 🌐

这条改动的源头不是 Vite，是 HTML 规范。

今年 7 月规范更新：浏览器允许对**动态 import 失败的模块请求重新发起抓取**。已实现的浏览器：

- Chrome 156+
- Firefox 155+
- Safari Technology Preview 252

Vite 8.4 把 preload 助手同步改好了 —— 关键细节是：动态 import 重新执行时，**那个 chunk 的 CSS 也会重新拉一次**。

```ts
export const onClick = async () => {
  // 以前：第一次 fetch 失败后，再点多少次都报错
  // 现在：只要第二次点击时 fetch 成功，import 就成功
  const Success = await import('./Success.ts')
  render(Success)
}
```

**这条为什么实用？**

真实场景里，chunk 加载失败极少是代码问题，几乎都是网络问题：

- 用户在地铁里，信号断了 3 秒
- 灰度发布瞬间，旧的 chunk 被清掉了
- CDN 边缘节点抖动

以前这些情况的结局是「请刷新页面」。现在，用户再点一次可能就好了。对 C 端产品，这是实打实的体验差异。

另外构建期也补了一刀：**CSS 预加载失败现在会重试**，不会因为一次抖动就让整个构建挂掉。

---

## 三、CSS 的 `url()` 终于支持 subpath imports 🎨

Vite 支持 subpath imports（`package.json` 里的 `imports` 字段，比如 `#internal/utils`）有一阵子了，但 CSS 的 `url()` 一直是例外。

原因是冲突：`url(#foo)` 在 CSS 里是**指向文档内元素的 hash 引用**（SVG filter、渐变经常这么写），和 `#internal/xxx` 长得一模一样，没法一眼区分。

8.4 的处理很务实：**先按 subpath import 解析，解析失败就当作原始 hash URL 处理。**

顺带官方给了一条建议，值得抄走：

> 优先用 subpath imports，而不是 `resolve.alias` 或 `tsconfig` 的 paths —— 因为前两者是 Vite 独有的约定，而 subpath imports 是 **Node.js 和 TypeScript 都原生支持**的标准。

换句话说：别再往 `vite.config.ts` 里堆 alias 了，`package.json` 里写 `imports` 更长寿。

---

## 四、顺手修掉的那些「细小但烦人」🐛

这一节是 8.4 最没有新闻性、但最容易被感知的部分。

**① 同一个项目被启动了两次，现在会告诉你**

```text
Found another Vite dev process for this project at http://localhost:5173/ (PID 12345).
Pass --bypass-lock to bypass this check.
```

以前你只会看到端口被占、或者两个进程抢 HMR，然后开始怀疑人生。现在直接告诉你 PID。真要并行跑，加 `--bypass-lock`。

**② 插件报错会带插件名**

十几个插件的项目里，一个 hook 抛错，堆栈里全是框架内部帧。现在错误信息会直接标明是哪个插件 —— 包括 module hook。

**③ 启动失败不再留下半死的服务器**

对应 #23965。以前启动过程中出错，服务器对象没关掉，端口和 watcher 都还挂着；CI 或自动化脚本反复启停时，残留进程会越积越多。

**④ 三个构建期的老 bug**

- `cssCodeSplit: false` 时，内联公共 chunk 的 CSS 会**重复输出**两遍 → 已去重
- HTML 入口脚本被别的 importer 先加载时，**副作用会丢** → 已修复（多入口页面踩过）
- 依赖优化器的 lockfile 哈希算不准 → 现在能检测到被 patch 过的依赖在原地被改，该失效就失效，不会再给你端上一份过期的预构建产物

---

## 五、WASM：source phase import 🧩

以前 Vite 有自己的 `.wasm?init` 约定。8.4 跟上了 JavaScript 规范的**源码阶段导入**：

```ts
import source mod from './mod.wasm'
const instance = await WebAssembly.instantiate(mod, {
  './imports.js': { someFunc: () => {} },
})
```

拿到的 `mod` 就是 `WebAssembly.Module` 本身，同步可用，不用再等 Vite 的异步包装。

TypeScript 7.1（当前 beta）会支持这个语法。官方表态：**TS 7.1 稳定后，推荐用它替代 Vite 专有的 `?init`。**

预览服务器现在也能提供压缩后的 wasm 文件 —— 以前这里是绕过 gzip 的。

---

## 六、构建产物更完整了 📦

三条和 manifest 相关的变化，对自研 SSR、自研预加载的人来说是刚需：

1. **worker chunk 进入 manifest** —— 以前自己遍历 manifest 找 worker 资源，只能靠猜
2. **构建环境上可以直接访问 manifest** —— 不用再读文件
3. **`cssCodeSplit: false` 时公共 chunk 的 CSS 去重**

其余产物优化：

- 跳过生成**空的 CSS 文件**（少一堆 0 字节产物）
- 纯 CSS chunk 的 import 按相对路径匹配
- SSR 场景下默认**不外部化 CSS**
- `css.devSourcemap` → 迁移到 `dev.sourcemap.css`（配置更名，旧的会告警）

---

## 七、性能和开发体验 ⚡

**性能**（都不大，但每次构建都省一点）：

| 改动                            | 效果                   |
| ----------------------------- | -------------------- |
| sourcemap 先 reprobe 而不是重读     | 生成 map 的项目构建更快       |
| preload 改写改为平移现有 sourcemap    | 不再重新遍历一遍             |
| 未触及的 chunk 跳过 import-analysis | 增量构建受益               |
| 没配 terser 就完全跳过 terser 插件     | 纯 esbuild 项目省掉一笔启动开销 |
| 某些模式下跳过二进制处理                  | 输出更精简                |

**开发体验**：

- `--configLoader` 从实验转为**稳定特性**
- `--configLoader=runner` 标记**废弃**（不是移除，但该排期切换了）
- 第一个 profile 文件名不再带 `-0` 后缀
- SSR 支持 bundled dev mode
- module runner 的堆栈对齐到 V8

---

## 八、所以，对你到底有什么用？🎯

按角色分，答案不一样：

### 🧑‍💻 普通业务开发

**几乎无感，但有两个隐性收益。**

一个是弱网/灰度场景下动态 import 能自愈了，用户少刷新一次页面；另一个是 CI 里不再因为一次 CSS 预加载抖动就整构建失败。

如果你手上项目是「装完就不管」的那种，那真的可以先不动。

### 🧩 组件库 / 插件作者

**这一版你必须看。**

`addSafeModule` 是下个大版本默认切白名单的垫脚石。你的插件如果通过非 import 方式引用资源，现在不调用它，将来用户开了白名单模式就会报错 —— 而那时候用户会来找你，不是找 Vite。

顺手也建议把 `safeModulePaths` 按环境隔离这个新语义过一遍。

### 🛡️ 安全敏感团队

**这是升级的最强理由。**

内网服务、远程办公环境、或者不幸把 dev server 暴露在公网上的项目 —— 黑名单模型对你们来说一直是悬着的。8.4 给了你一个可以主动打开的白名单开关，而且现在就能开。

### ⚙️ DevOps / 工程效率

重复进程检测 + 启动失败自动关服，这两条直接消掉一类「端口占用」的玄学问题。

---

## 九、优点和局限，都说清楚 ⚖️

**优点**

- ✅ **迁移成本几乎为零**：不用改配置结构，不用改业务代码
- ✅ **安全模型领先半步**：白名单是正确方向，而且给了过渡期
- ✅ **跟规范走得快**：HTML 规范 7 月改，11 月版本就跟进了
- ✅ **修复的都是真痛点**：不是纸上功能，是 issue 区里躺了很久的那些

**局限**

- ⚠️ **白名单要手动开、还要试错**：`allow: []` 意味着一旦有隐式引用没被登记，dev server 直接 404。第一次开建议单独拉个分支跑几天
- ⚠️ **生态还没跟上**：`addSafeModule` 需要插件作者主动适配，现在大多数插件没动
- ⚠️ **文档分散**：好几个改动（比如 manifest 暴露、CSS 去重）只在 changelog 里有一行，容易漏
- ⚠️ **两个弃用项要记**：`css.devSourcemap`、`--configLoader=runner`

---

## 十、升级步骤：五分钟 🚀

```bash
# 1. 升到最新补丁版（8.4.x 已有 8.4.1）
pnpm add -D vite@8.4
```

然后做四处检索：

```bash
# 2. 配置项更名
grep -r "css.devSourcemap" .

# 3. 废弃的 CLI 参数
grep -r "configLoader=runner" .

# 4. manifest 消费方（会突然多出 worker chunk）
grep -rn "manifest.json" src/ scripts/
```

最后一步是可选的，但强烈建议：

```ts
// 5. 在白名单模式下跑一周，看有没有 404
server: {
  fs: { strict: 'extended', allow: [] },
}
```

有 404 就说明有隐式引用没被登记 —— 这正是下个大版本会强制暴露的问题，早发现比晚发现好。

---

## 最后一句

Vite 8.0 那一次是**架构级**的：esbuild + Rollup 双打包器统一成 Rust 写的 Rolldown，构建快 10–30 倍，那是自 Vite 2 以来最大的一次变动。

Vite 8.4 是**收尾级**的：把安全模型从前端工具链最薄弱的一环，变成可以主动加固的一环；把浏览器规范的新能力接进来；把 issue 区里那些「影响不大但很烦」的东西一次性清掉。

前者决定 Vite 能跑多快，后者决定 Vite 能跑多久。

**升。但白名单先别急着开默认 —— 给自己留一周时间试错。**
