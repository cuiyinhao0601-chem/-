# 化学可视化 · 项目入口

单文件、零外链、可离线打开的中文教学化学可视化。所有页面都是**一个 HTML 文件**，双击即可用，不依赖网络与构建产物。

> **两种载体，同一套体验，功能完全对等：**
> - **[化学可视化.exe](化学可视化.exe)**（1.97 MB，Windows x64）—— 原生窗口，双击即用
> - **[聚合.html](聚合.html)**（1.69 MB）—— **真单文件 HTML 版**，内嵌全部 7 个页面，双击即用
>
> 两者都是侧栏切换 + 7 页保活秒开 + 实时性能条 + 隐藏页暂停，且都完全离线。

---

## 〇、整合版（exe 与 HTML 单文件，推荐）

| | [化学可视化.exe](化学可视化.exe) | [聚合.html](聚合.html) |
|---|---|---|
| 体积 | 2.30 MB | 1.69 MB |
| 载体 | 原生窗口（WebView2 / Edge Chromium 内核） | 浏览器双击打开 |
| 页面来源 | 内嵌资源 → 虚拟主机 `https://chemvis.app/` | 内嵌 base64 → `iframe.srcdoc` |
| 依赖 | .NET Framework 4.8 + WebView2 Runtime（Win10/11 基本自带） | 任意现代浏览器，**无任何依赖** |
| 单文件 | ✅ 拷到任何目录都能跑 | ✅ 不需要任何同目录文件 |

**共同功能**（已逐项实测对等）：

- **侧栏 7 场景 / 4 分组**（原子结构 / 分子轨道 / 反应机理 / 光谱与框架）+ **搜索过滤**
- **7 页保活秒切**：切回旧页 **不重新加载**，相机角度、点数档位、轨道选择等状态全部保留（实测 ~120 ms 内就绪）
- **隐藏页暂停**：包装 `requestAnimationFrame`，切走的页面停止渲染循环 → 保活不吃 CPU
- **实时性能条**：帧率 / 点数 / 渲染路径（离屏光栅化 vs 原生 fillRect）/ stride
- 快捷键 `Ctrl+1…7` 切换、`F5` 刷新、`F11` 全屏（`Esc` 退出）；exe 另有 `F12` 开发者工具
- **设置弹窗**（顶栏「设置」）：**主题配色**（极光 / 暖阳 / 深海，只影响静态底色渐变，无动画）、
  **帧率上限**（120 / 60）。所有选项即时生效并记忆在本机
- **全屏与非全屏主题一致**：全屏保留一圈主题画框，底色渐变与舞台色随配色切换，不会变成纯黑
- 「浏览器打开 / 新窗口打开」把当前页作为独立单文件页打开

**为什么 HTML 版也能有这些功能**：`srcdoc` iframe **继承父文档 origin**，所以 `file://` 双击打开时
父子仍然同源（实测无需任何浏览器标志），shell 能读到页面内的 `ChemPerf.stats` 并调用暂停钩子。
早期用相对路径 iframe 的版本在 `file://` 下跨域，会丢掉性能条与暂停——现已解决。

**架构与效率**（实测，见 [检查结果.md](检查结果.md)）：

- 采用**单 WebView2 + 同源 iframe**，而不是「每页一个 WebView2」。
  后者 7 页要 **13 个进程 / 949 MB**；前者 **7 个进程 / 549 MB**，**内存降 42%**，切换仍是秒开。
- 启动到首页可见 **~680 ms**；页面资源**增量释放**（内容未变则不写盘）。
- 浏览器参数调优：限制渲染进程数与 JS 堆、关闭 TranslateUI / MediaRouter / BackForwardCache 等无用特性。
- exe 命令行：`--tour N` 轮播演示（每 N 秒切换）、`--keep N` 保活页数、`--browser [id]` 转系统浏览器、`--extract-only` 只释放文件。

**重新构建与验证**：

```bash
node tools/desktop/build-shell.mjs      # 由同一模板生成 exe 的 shell.html 与单文件 聚合.html
node tools/desktop/build-desktop.mjs    # 用系统自带 csc.exe 编译 exe（无需安装任何 SDK）
node tools/desktop/verify-desktop.mjs   # 真实启动 exe：保活/秒切/暂停/搜索/逐页渲染
node tools/desktop/verify-portal.mjs    # HTML 版同样检查（NOFLAG=1 模拟双击打开）
node tools/desktop/verify-aura.mjs      # 动态光感：默认关闭/独立变化/配色/降级/全屏
node tools/desktop/measure-exe.mjs      # 启动耗时与进程树内存实测
```

> 宿主钩子只有一份源码 [tools/desktop/page-hook.js](tools/desktop/page-hook.js)：
> 构建 exe 时注入 C# 常量，构建 HTML 版时内嵌进页面副本，**两边不会漂移**。

---

## 一、交付页面（根目录，直接打开）

| 页面 | 内容 | 电子云 |
|---|---|---|
| [类氢杂化.html](类氢杂化.html) | 类氢原子轨道（1s–6d）任意权重组合、O_h 对称性分解、二维剖面、径向概率 | ✅ 20k–**300k** 点 |
| [类氢杂化-多轨道版.html](类氢杂化-多轨道版.html) | 同上 + **同屏多轨道**：sp / sp² / sp³ 杂化轨道同时显示 | ✅ 20k–**300k** 点 |
| [分子轨道与化学键.html](分子轨道与化学键.html) | **5 个场景**：H₂ σ/σ\*（LCAO）、苯 π（Hückel 6×6）、水孤对与成键对（VSEPR/sp³）、**共轭与芳香性**（乙烯/丁二烯/己三烯/环丁二烯/苯，4n+2 判据）、**配体场 d 轨道分裂**（O_h/T_d/D_4h，d⁰–d¹⁰ 高低自旋） | ✅ 6k–120k 点 |
| [分子结构与亲核取代.html](分子结构与亲核取代.html) | SN2 / SN1 实时电子云、前线轨道 FMO、手性翻转、放大与全屏演示 | ✅ 8k–20k 点 |
| [非经典碳正离子与超共轭.html](非经典碳正离子与超共轭.html) | 2-降冰片基正离子三中心二电子模型、σ→p 超共轭、耦合 λ 扫描 | ✅ 3k–**60k** 点 |
| [分子运动与光谱.html](分子运动与光谱.html) | 分子运动与光谱（曲线/直方图，无点云） | — |
| [化学可视化框架.html](化学可视化框架.html) | **可复用框架 SDK**：相机/3D 图元/控件/播放/图表 + 两个最小示例 + 接入说明 | ✅ |

> 所有电子云页面都标注了模型局限：定性教学模型，非从头算 / 非 DFT / 非真实电荷。

---

## 二、目录结构

```
化学可视化/
├─ 化学可视化.exe           ★ 整合版：原生窗口，单文件装下全部 7 页（1.97 MB）
├─ 聚合.html               ★ 整合版：真单文件 HTML，内嵌全部 7 页（1.69 MB）
├─ *.html                  7 个独立交付页面（各自双击即用）
├─ README.md               本文件
├─ 性能优化组件说明.md      性能组件 API、实测数据、接线与维护约定
├─ 检查结果.md              各轮检查与验证记录
└─ tools/                  全部源码与工具（不影响页面离线使用）
   ├─ chem-perf-kit.js     ★ 性能组件单一来源（window.ChemPerf）
   ├─ apply-perf.mjs       ★ 把组件幂等注入 5 个页面
   ├─ mo-scene.js          分子轨道页场景源码
   ├─ build-mo.mjs         由框架 prefix + mo-scene.js 生成分子轨道页
   ├─ build_nonclassical.py 由框架 prefix + 场景生成非经典页（需 Python）
   ├─ test-perf.mjs        回归：接线/语法/像素一致性/降采样/组件单测
   ├─ e2e-check.mjs        真页面：headless Edge + CDP，6 页全检
   ├─ verify-worker.mjs    Worker 采样等价性 + 主线程阻塞 + 新档位
   ├─ bench-v2.mjs         渲染路径基准（fillRect vs 离屏）
   ├─ bench-pages.mjs      整页拖拽 A/B（改造前 vs 改造后）
   ├─ desktop/             整合版（exe + HTML 单文件）
   │  ├─ shell-template.html   ★ 共用 UI/逻辑模板（侧栏/保活/暂停/性能条）
   │  ├─ page-hook.js          ★ 共用宿主钩子（rAF 暂停 + 帧率 + 快捷键转交）
   │  ├─ build-shell.mjs       生成 exe 的 shell.html 与单文件 聚合.html
   │  ├─ ChemVisDesktop.cs     WinForms + WebView2 宿主（C# 5）
   │  ├─ build-desktop.mjs     调系统 csc.exe 编译并内嵌资源
   │  ├─ verify-desktop.mjs    真实启动 exe 逐项验证
   │  ├─ verify-portal.mjs     HTML 版逐项验证（NOFLAG=1 模拟双击）
   │  ├─ verify-aura.mjs       动态光感行为与降级验证
   │  ├─ make-icon.py          从源图生成 app.ico 与 favicon
   │  ├─ measure-exe.mjs       启动耗时与进程树内存实测
   │  └─ sdk/                  微软签名可再发行的 WebView2 DLL ×3
   ├─ baseline/            改造前的原始页面备份（A/B 与还原用）
   └─ results/             基准原始数据 perf-*.json
```

---

## 三、性能要点（详见 [性能优化组件说明.md](性能优化组件说明.md)）

两条实测结论决定了整套设计：

1. **渲染**：Chromium 里逐点 `ctx.fillRect` 在 **≤2 万点/帧反而更快**，**≥2.4 万点会跳崖式劣化 10 倍**。
   所以 `drawCloud` 按点数（阈值 21000）**自动双路径**：小点数走原生 fillRect，大点数走
   `ChemPerf.drawCloudFast`（离屏像素缓冲 + 脏矩形，每帧只 2 次 canvas API 调用）。
2. **采样**：网格场 + CDF 抽样原本在主线程，120k 点会**阻塞主线程约 200ms**。
   现已迁入**内联 Blob Worker**（零外链前提下），主线程最长 rAF 间隔降到 **33ms**，
   且输出与同步实现**逐元素完全一致（Δmax = 0）**。

叠加交互期 LOD（拖拽 stride 2–3，松手 140ms 自动高清重绘）后：

| 页面 | 改造前 | 改造后 |
|---|---|---|
| 类氢杂化 @120k 拖拽 | 152–172 ms/帧（≈6 fps） | **26 ms/帧（≈38 fps）** |
| 类氢杂化 @300k 拖拽 | 不支持该档位 | **26 ms/帧（≈38 fps）** |
| 非经典 @60k λ 扫描主线程忙时 | 82.9 ms（p95 104.9） | **6.8 ms（p95 9.7）** |
| 分子轨道页 @120k 拖拽 | — | **17.6–20.1 ms/帧（50–57 fps）** |

---

## 四、如何维护

```bash
# 改完性能组件后，刷新 5 个页面里的内联副本（幂等，已注入会跳过）
# 若要强制重注入：先从 tools/baseline/ 还原对应页面，再执行
node tools/apply-perf.mjs

# 重新生成分子轨道页（可逐字节重现）
node tools/build-mo.mjs

# 验证三件套
node tools/test-perf.mjs       # 回归（mock Canvas 像素一致性 + 接线）
node tools/e2e-check.mjs       # 真页面（headless Edge + CDP，6 页）
node tools/verify-worker.mjs   # Worker 采样等价性 + 主线程阻塞 + 新档位

# 基准
node tools/bench-v2.mjs        # 渲染路径基准
node tools/bench-pages.mjs     # 整页拖拽 A/B
```

**约定**

- 页面里的 `ChemPerf` 副本由 `apply-perf.mjs` 生成，块首带 `@perf-injected` 标记，**不要手改**。
  组件唯一来源是 `tools/chem-perf-kit.js`。
- 交付页面必须保持**零外链单文件**：不得出现 http(s) 外链或相对路径依赖。
- `build_nonclassical.py` 与 `build-mo.mjs` 都取框架页 `Demo scene 1` 之前的切片作 prefix，
  因此**自动继承**已注入的性能组件；重新生成不会丢优化。
- 浏览器基准需要本机装有 Edge 或 Chrome；脚本会自动探测路径。
- 阈值 `PERF_FAST_FROM = 21000` 定义在 `tools/apply-perf.mjs`。若浏览器批量提交上限变化，
  用 `bench-v2.mjs` 重测跳崖点后再改。

---

## 五、已知局限

- 所有电子云均为**定性教学模型**（键级加权 / Hückel / LCAO / 杂化近似），不是从头算电子密度；
  能量、布居、电荷 likewise 定性。各页「模型说明」面板内有逐条声明。
- 基准环境为 headless + 软件光栅化（**偏保守**）；带 GPU 的真实浏览器数值会不同，但方向一致。
- 离屏路径把点块吸附到整数像素，与原始小数坐标 `fillRect` 有 ≤1px 位移（点云级别不可见）。
- 拖拽期 `stride>1` 按 `√stride` 补偿亮度，总墨量约为全量的 0.71（轻微变暗），松手即恢复。
- 二维剖面（`sliceImage` / `drawSlice`）仍在主线程计算，有缓存；尚未 Worker 化。