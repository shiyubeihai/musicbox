# 旋转八音盒 · Music Box

转一转，听听老曲子——一只放在缓缓旋转的银河里的八音盒。纯前端、单文件、可离线安装。

A tiny music box spinning in a slow galaxy. Pure front end, single file, installable and offline-ready.

[中文](#中文) · [English](#english)

线上地址 / Live: `https://<你的用户名>.github.io/musicbox/`

---

## 中文

### 是什么

一个只在浏览器里跑的小玩具：金色唱盘上钉着一圈圈音钉，转到音梳就响。没有后端、没有外部依赖、不请求任何外部文件——八音盒和扬琴是 Web Audio 现场合成，钢琴和竖琴的采样内嵌在页面里，断网照样用。

唱盘后面是一整片慢慢旋转的银河：两条主旋臂、两条细旋臂、暖色银心和会闪的星。

### 曲目（预设 27 首）

| 曲目 | 时长 | 说明 |
|---|---|---|
| 甜蜜蜜 | 1:49 | 1=♭E 2/4，前奏 + 主歌 + 副歌 + 尾奏（倚音省略）；已升八度（♭B4–C6） |
| 鲁冰花 | 2:05 | 1=♭B 4/4 ♩=70，单遍：前奏（童声啊）+ 主歌两段 + 合唱 + 女独 + 副歌 + 尾奏（倚音、三连音近似） |
| 绿袖子 | 0:39 | A 小调 |
| 小星星 | 0:29 | 完整版：六句旋律 + 低音声部 |
| 欢乐颂 | 0:17 | |
| 红河谷 | 1:46 | 1=F 4/4 ♩=72，加拿大民歌，一拍弱起；两段词唱两遍（一遍仅 0:53） |
| 斯卡布罗集市 | 1:37 | 1=F 3/4，前奏 + 两段词 + 尾奏 |
| 友谊地久天长 | 1:22 | Everyone Piano「原神风物之诗琴」五线谱，C 大调 4/4 ♩=100，取旋律声部；单页 17 小节重复两遍（一遍 0:41） |
| 喀秋莎 | 0:18 | 1=G 2/4，主歌 + 副歌 + 结束句 |
| 天涯歌女 | 2:52 | 1=♭B 4/4 ♩=60，电影《马路天使》插曲；前奏 + 主歌三段词 + 括号内间奏；附点十六分/三十二分按 32 分格精确记谱（倚音、波音省略） |
| 我的祖国 | 1:01 | 1=F，主歌 → 副歌 → 尾声 |
| 大海啊故乡 | 1:28 | 1=F 3/4，含前奏 |
| 弹起我心爱的土琵琶 | 1:35 | 1=G 4/4，中段原谱按 2 拍分小节，已归一为 4/4 |
| 长城谣 | 2:25 | 1=F 4/4 ♩=76，电影《关山万里》主题曲；两段词：前奏 + 主歌 + 1 房 + 间奏 + 主歌 + 3 房收尾（原谱三段词带 2 房会到 3:15） |
| 春庭雪 | 1:48 | 1=A 4/4，前奏 + 主歌 + 副歌 + 尾声（三连音近似为十六分） |
| 东风破 | 2:36 | 1=G 4/4，主歌 + 副歌 + 结尾转 1=♭A |
| 燕无歇 | 1:46 | 1=♭A 4/4，主歌 + 副歌两段 + 间奏 |
| 寂寞沙洲冷 | 1:32 | 1=G 4/4 ♩=60，周传雄；乐队总谱式简谱只取旋律行：前奏 + 主歌 + 副歌 + 结束句；单遍 |
| 沧海映雪歌 | 2:14 | 1=C 4/4（引月兮；原曲 石进《夜之钢琴曲八》），整体提八度（A4–C6）；单遍 |
| 逍遥叹 | 1:58 | 1=E 4/4，单遍（主歌 + 副歌 + 尾句，省前奏与间奏） |
| 纵此生 | 1:11 | 1=♭A 4/4，单遍 |
| 歌声与微笑 | 1:30 | 原 1=D 4/4，主歌 + 副歌；重排：升 5 个半音（D4–A5），整曲两遍，第二遍叠低八度影子声部 |
| 世界赠予我的 | 2:00 | 1=♭B，精简版：前奏 + 主歌 + 副歌 + 结尾 + 尾句 |
| 贝加尔湖畔 | 1:55 | 1=F 4/4，前奏 + 主歌 + 副歌 + 尾声（省间奏） |
| 最美好的前途 | 0:55 | 1=D，含三连音；连播/随机时放完自动再放一遍（约 1:50） |
| 干杯朋友 | 2:22 | 1=D 4/4，杨海潮词曲、田震演唱；主歌 16 小节 × 两段词 + 高八度间奏 8 小节 + 结尾「干杯 朋友」5 小节 |
| 国际歌 | 1:24 | 1=♭B，前奏 + 主歌 + 副歌 + 尾声 |

### 怎么玩

- **开始**后唱盘自动转；点曲目切换
- **专辑**：曲目上方一行「全部专辑 / 甜蜜蜜 / 东方红 / 千百度 / 纵此生」，点了只显示该专辑的曲子；连播跨专辑时专辑行自动跟着走，随机只在当前专辑内；选择会记住
- **四张专辑**（共 36 首，未入盒的会自动出现在专辑里）：① 甜蜜蜜（甜蜜蜜、鲁冰花、月儿明风儿静、绿袖子、小星星、欢乐颂、红河谷、斯卡布罗集市、友谊地久天长）② 东方红（喀秋莎、天涯歌女、我的祖国、大海啊故乡、弹起我心爱的土琵琶、沂蒙山小调、康定情歌、东方红、长城谣、少年壮志不言愁、历史的天空）③ 千百度（千百度、春庭雪、东风破、燕无歇、寂寞沙洲冷、沧海映雪歌、逍遥叹）④ 纵此生（纵此生、歌声与微笑、世界赠予我的、如愿、贝加尔湖畔、最美好的前途、西楼儿女、干杯朋友、国际歌）；连播按这个顺序走完四张再从头开始
- **❚❚ / ▶** 暂停、继续；**■** 停止并回到本曲开头
- **播放顺序**（三选一）：**连播**（默认）一曲播完接下一首，最后一首播完绕回第一首（「最美好的前途」例外：放完自动加播一遍再往下）；**随机** 播完后随机换一首，不会连着放同一首；**单曲** 本曲循环
- **速度**滑块 70%–130%：唱盘、银河和闪烁的星一起变快/变慢
- **声**：静音开关
- **音色**：八音盒（合成音梳）· 钢琴 · 扬琴 · 竖琴 · 手风琴，随时可切换；暂停时仍可拖盘手摇
- **拖动唱盘**可以手转（暂停时也能手摇），银河会跟着同向转动一点

### 音色与素材来源

| 音色 | 实现 | 来源 |
|---|---|---|
| 八音盒 | Web Audio 合成：正弦基音 + 2f 正弦 + 3f 三角波泛音，4ms 起音、指数衰减 | 无外部素材 |
| 钢琴 | 三角钢琴多采样，每 3 个半音一个根音（C3–A5，12 个），其余移调播放；采样 44.1kHz 单声道 AAC 内嵌 | **Salamander Grand Piano V3（Yamaha C5）**，Alexander Holm，CC-BY 3.0 |
| 扬琴 | 击弦模态合成：钢弦谐波（含轻微不谐和）、双弦差频、竹槌短促敲击；开始后在后台生成 12 个根音，不占文件体积 | 无外部素材 |
| 竖琴 | 竖琴多采样，10 个根音（C3–G5），移调播放 | **tonejs-instruments**（harp） |
| 手风琴 | 自由簧合成：12 个整数泛音 + 主副双簧（约 ±1.6 音分，慢拍颤，“俄式/中式干调”）+ 起音气流噪声；按谱面时值起音 28ms、保持、收音 90ms | 无外部素材 |

钢琴、竖琴采样均裁剪到 2.7–3.3 秒并做 RMS 归一化，以 base64 形式内嵌在 `index.html` 中（整页约 0.7MB），断网可用。

### 手机上安装（PWA）

必须用 `https://` 地址打开，直接用文件双击打开（`file://`）装不了。

- **iPhone / iPad**：Safari 打开 → 分享按钮 → 「添加到主屏幕」
- **Android**：Chrome 打开 → 右上角菜单 → 「安装应用」或「添加到主屏幕」

装好后从主屏幕图标进入，是独立窗口，没有地址栏；断网也能用（曲谱、图标、缓存都在本地）。

### 目录结构

```
musicbox/
├── index.html            八音盒本体（单文件，无外部依赖）
├── manifest.json         PWA 清单
├── sw.js                 离线缓存（改 index.html 后把 VERSION 加一）
├── icons/
│   ├── favicon.svg       站点图标（矢量）
│   ├── icon-192.png
│   ├── icon-512.png
│   ├── icon-maskable-512.png
│   └── apple-touch-icon.png
├── README.md
├── .nojekyll             关闭 GitHub Pages 的 Jekyll 处理
└── .gitignore
```

### 本地预览

```bash
cd musicbox
bun -e 'Bun.serve({port:8080,fetch(req){const p=new URL(req.url).pathname;const f=p==="/"?"/index.html":p;return new Response(Bun.file("."+f));}})'
# 浏览器打开 http://localhost:8080/
```

### 更新提醒

- 改了 `index.html` 之后：`sw.js` 里的 `VERSION` 加一（如 `1.0.1`），否则已安装的手机还在用旧缓存。
- 桌面正本：`~/Desktop/旋转八音盒.html`，与 `musicbox/index.html` 保持一致（只需复制覆盖）。
- 加新曲子：在 `index.html` 的 `TUNES` 数组里加一条 `makeTune('曲名', 每步毫秒, ['音名:步数 …'])`，芯片按钮会自动生成。

---

## English

### What it is

A small browser toy: a golden pinned drum turns past a steel comb and the pins make the notes. No backend, no external dependencies, no network requests — the music box and yangqin are synthesised live with Web Audio, while the piano and harp samples are embedded in the page; it works offline.

Behind the drum sits a slowly turning galaxy: two bright spiral arms, two thin ones, a warm core and twinkling stars.

### Tunes (27 preset)

Sweet Honey · Lu Bing Hua · Twinkle Twinkle Little Star · Ode to Joy · Greensleeves · Red River Valley · Great Wall Ballad · My Motherland · Oh Sea, My Hometown · Auld Lang Syne · Cheers, My Friend · The Internationale · What the World Gave Me · The Brightest Future · Katyusha · The Wandering Songstress · Yan Wu Xie · Ji Mo Sha Zhou Leng · Cang Hai Ying Xue Ge · Dong Feng Po · Singing and Smiling · Playing My Beloved Pipa · Zong Ci Sheng · Xiao Yao Tan.

### Controls

- **Start**, then tap a tune chip to switch
- **❚❚ / ▶** pause and resume; **■** stop and rewind to the start of the tune
- **Play order** (pick one): **连播** (auto-next, default) — the next tune starts when one ends, wrapping after the last; **随机** — a random other tune is picked; **单曲** — the current tune repeats
- **速度** slider 70%–130% speeds up the drum, the galaxy and the twinkle together
- **声** toggles mute
- **音色** (timbre): music box (synth comb) · grand piano · yangqin (hammered dulcimer) · harp · accordion (free-reed synth, dry double reed), switchable any time
- **Timbre & credits**: piano samples are Salamander Grand Piano V3 (Yamaha C5, Alexander Holm, CC-BY 3.0), 12 roots C3–A5 mono AAC embedded in the page; harp samples from tonejs-instruments (10 roots C3–G5); yangqin is a modal strike-model of hammered steel strings (slightly inharmonic partials, detuned double courses, short mallet knock) generated in the background after start; the music box is pure synthesis. No external files are fetched at runtime.
- **Drag the drum** to hand-crank it (works while paused too); the galaxy turns along a little

### Install on a phone (PWA)

Needs an `https://` URL; opening the file directly (`file://`) cannot be installed.

- **iPhone / iPad**: open in Safari → Share → Add to Home Screen
- **Android**: open in Chrome → menu → Install app / Add to Home screen

Once installed it opens in its own window with no address bar, and stays usable offline.

### Files

```
musicbox/
├── index.html            the music box itself (single file, no external deps)
├── manifest.json         PWA manifest
├── sw.js                 offline cache (bump VERSION whenever index.html changes)
├── icons/                favicon.svg · icon-192 · icon-512 · icon-maskable-512 · apple-touch-icon
├── README.md
├── .nojekyll             disable Jekyll on GitHub Pages
└── .gitignore
```

### Notes for updates

- After editing `index.html`, bump `VERSION` in `sw.js` (e.g. `1.0.1`), or installed phones keep the old cache.
- The desktop master is `~/Desktop/旋转八音盒.html`; copy it over `musicbox/index.html` to publish.
- To add a tune, append one `makeTune('Name', msPerStep, ['C5:2 D5:2 …'])` entry to `TUNES` in `index.html`; the chips are generated automatically.
