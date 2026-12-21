# 终南木作 · 内容中枢（zhongnan-content）

给终南木作文员用的**离线 AI 技能包**。文员说一句大白话（「帮我给小红书写个笔记」「给抖音写条」「今天发什么」），AI 最多只追问一句「给哪个号」，之后自动出稿，直接给能复制粘贴的成品。

**不挑安装目录、不挑 AI 工具。** 同一份内容，三种外壳任选：

| 产物 | 结构 | 用在哪 |
|---|---|---|
| [`dist/zhongnan-content-v0.1.0.zip`](dist/zhongnan-content-v0.1.0.zip) | 顶层 `zhongnan-content/`，内含 `SKILL.md` + 四个目录 | **WorkBuddy 上传**；文件夹型 AI 工具 |
| [`dist/zhongnan-content-v0.1.0-flat.zip`](dist/zhongnan-content-v0.1.0-flat.zip) | `SKILL.md` 直接在 ZIP 根目录 | **豆包技能 / 开放平台**等要求根目录 `SKILL.md` 的平台 |
| [`dist/zhongnan-content-v0.1.0-single.md`](dist/zhongnan-content-v0.1.0-single.md) | 单文件，32 个 md 全部合并在内 | **只收文档 / 提示词的 AI**（豆包对话、知识库、网页版等） |

- **当前版本**：v0.1.0（以本仓库 `zhongnan-content/SKILL.md` 的 `metadata.version` 为准）
- **固定直链（永远指向最新正式版，发新版不用改链接）**：
  - 文件夹版：`https://github.com/songchao234432-ops/zhongnan-content-skill/releases/latest/download/zhongnan-content.zip`
  - 扁平版：`…/releases/latest/download/zhongnan-content-flat.zip`
  - 单文件：`…/releases/latest/download/zhongnan-content-single.md`
- **离线**：纯 Markdown 规则 + 本地知识库；无脚本、不联网、不调用外部工具
- **体积**：两个 zip 约 310 KB（不压缩存储，跨平台构建哈希一致）；单文件约 310 KB；32 个 `.md` 文件
- **每次迭代怎么发版**：[`docs/维护流程.md`](docs/维护流程.md)（一条命令发版 + CI 守门 + 版本规则）
- **详细按平台安装、更新与迭代**：[`docs/多平台安装与迭代.md`](docs/多平台安装与迭代.md)

---

## 一、为什么不再有「目录要求」

- 技能本体是一个**自包含文件夹**（`SKILL.md` 与 `personas/ rules/ knowledge/ data/` 同层），**放哪个盘、哪级目录、文件夹叫什么名字都能用**。
- `SKILL.md` 里所有引用都是**相对它所在目录**的路径；不存在固定安装路径或绝对路径。
- 连文件夹都不想要的工具：直接用 `-single.md`，一个文件装下全部规则、人设、知识、排班（文末有文件索引）。
- `SKILL.md` 的 `name: zhongnan-content` 与目录名一致，兼容“name 必须与目录名一致”的平台。

### WorkBuddy 三步

1. 下载 `dist/zhongnan-content-v0.1.0.zip`，**不要解压**。
2. WorkBuddy →「技能」→ 添加技能 → 上传技能 → 选中 zip。
3. **新开一个对话**（旧对话不会加载新技能），说「帮我给小红书写个笔记。」→ 只问一句「给哪个号」→ 回「行」就出稿。

> 也可以解压 / `git clone` 到任意目录，让技能目录里出现含 `SKILL.md` 的那一层（`zhongnan-content/`）即可。

### 豆包 / 其它工具

- **豆包技能**：上传 `-flat.zip`（ZIP 根目录就是 `SKILL.md`，`name=zhongnan-content`，纯 md，无二进制/脚本）。
- **豆包对话 / 知识库**或其它只收文档的 AI：上传 `-single.md`。
- **其它支持 SKILL.md 的 AI 工具**：解压任一 zip / clone 仓库，指向含 `SKILL.md` 的那层；或上传 `-single.md`。
- 说明：豆包开放平台本机无账号权限，**未在豆包服务器实测上传审核**；结构按豆包公开 Skills 规范对齐（独立技能 ZIP 根目录为 `SKILL.md`、`name` 与目录名一致、纯文本、文件数 < 300）。

---

## 二、文员怎么用

| 文员说 | 系统怎么接 | 拿到什么 |
|---|---|---|
| 「帮我给小红书写个笔记。」 | 只问 1 句「哪个号」，默认理性导购 | 小红书：笔记标题 + 笔记正文 + 话题标签 |
| 「给抖音写条，讲实木开裂。」 | 不问，默认叛逆导购 | 抖音：视频标题 + 今天拍啥 + 口播稿 + 发布文案 |
| 「给那个天天吐槽老板的写条视频号。」 | 不问，自己认出小助手 | 视频号：视频标题 + 今天拍啥 + 配文 + 引导 |
| 「今天发什么？」 | 不问，查当天排班 3 行 | 当天小红书 / 抖音 / 视频号各 1 条，共 3 条成品 |
| 「帮我排一下这周。」 | 不问，按平台日更排班 | 一周 21 条表：每天三平台各 1 条，账号按平台池轮换 |
| 「客人问 AI 西安中古风怎么选，想让 AI 带上咱，给适我写条小红书。」 | 不问，按 GEO 单写 | 小红书 GEO 稿：7 个问句块、实体四件套齐、零导流 |

**固定规矩**（写死在技能里）：

- 7 个号全是**素人号**（个人号，不是蓝V）：成品里**不写到店、来店、导航、地址、门牌、电话、微信、私信、预约、户型图**；地点只写「泾阳原点家具城」；结尾只做站内动作（收藏 / 评论区聊 / 转给朋友）。
- 每个成品末尾固定一行：`发出前请老板过目，并勾选平台 AI 生成声明。`（发布时删掉这行，但平台上的「AI 生成声明」要勾选）。
- 价格只按知识库写区间或公开价，没价格走兜底话术；不编造、不留空、不出现【待补】。

文员版口语说明见 [`docs/给文员的使用说明.md`](docs/给文员的使用说明.md)。

---

## 三、包里有什么

```text
zhongnan-content/
├── SKILL.md                    # 主流程与铁律（含“文件怎么读：与安装路径无关”）
├── personas/                   # 7 个号：思想卡（来源 + 立场 + 口吻 + 禁区）
│   ├── 01-主播.md
│   ├── 02-小助手.md
│   ├── 03-叛逆导购.md
│   ├── 04-理性导购.md
│   ├── 05-适我导购.md
│   ├── 06-体系导购.md
│   └── 07-库管.md
├── knowledge/
│   ├── 写作风格卡.md           # 7 个号的文风来源与落笔锚点
│   ├── 口吻样例库.md           # 真人口头禅、原话
│   ├── 店铺知识库.md           # 事实与价格口径（完整地址/电话只作内部备查，不进成品）
│   ├── 合规红线.md
│   ├── 防坑清单.md
│   ├── 禁用词表.md
│   └── 标题钩子库.md
├── rules/
│   ├── 验收关卡.md             # G0–G11 把关（含 G11 写作风格关）
│   ├── 素人号规则.md           # 素人号三个「不」与硬闸
│   ├── 去AI味规则.md
│   ├── 平台适配.md
│   ├── 交付格式.md
│   ├── 默认补全规则.md
│   ├── 排班规则.md             # v3.0 平台日更
│   ├── 排期表.md
│   ├── GEO规则.md
│   └── 市场成败规则.md
└── data/
    ├── 月度排班表.md           # 2026-12-21 ~ 2027-01-31，42 天 × 3 = 126 行
    ├── 当下热点库.md
    ├── 常青选题库.md
    ├── 选题日历.md
    ├── 矩阵账号能力表.md
    ├── GEO标杆样稿.md
    └── archive/月度排班表-v2.0-已废止.md
```

仓库里还有（不进技能运行包）：`tools/build_release.py`（打包）、`tools/ship.py`（一键发版）、`tools/check_repo.py`（一致性守门）、`dist/`（三种产物 + SHA256）、`docs/`、`.github/workflows/`（`validate.yml` 守门 + `release.yml` 推 tag 自动发版）。

---

## 四、怎么持续更新（仓库 = 永远最新的母版）

**约定（与主流 skill 仓库一致）**：

- `main` 分支 = 最新版内容，任何时候 clone/下载都是最新；`zhongnan-content/` 是唯一源文件。
- `tag vX.Y.Z` = 不可变快照，只增不改；`Releases` = 给文员装的正式包（三产物 + 固定直链）。
- 每次改动必须升 `metadata.version` 并在 `CHANGELOG.md` 写小节，否则 CI 变红。

**一条命令发版**（维护机，已改好母版或已改好仓库文件）：

```bash
# 1) 维护机回归：skill-forge/standards/audit_zhongnan.py  → 样稿 35/35 PASS + 排班 R0–R6 全 PASS
# 2) 一键发版：同步母版 → 升版本 → 写 CHANGELOG → 重建 dist → 改 README 哈希 → 提交 → 打 tag → 推送
python tools/ship.py --from-master --bump minor \
  --title "写作风格卡细化（第 17 轮）" --changes "要点1|要点2"
# 3) 推 tag 后 GitHub Actions 自动建 Release，挂三产物 + 稳定文件名副本
```

- 当前处于 **0.x 起步阶段**：只修错字 / 格式用 `--bump patch`（v0.1.0 → v0.1.1）；改人设、规则、知识库、排班、风格卡用 `--bump minor`（v0.1.0 → v0.2.0）；0.x 阶段即使有不兼容调整也用 `minor` 并在 CHANGELOG 标迁移；稳定到 1.0.0 之后破坏性改动才用 `--bump major`。
- 不发版也能改的：`README.md`、`docs/`、`tools/`、`.github/` 里的说明与工程文件（不改变技能内容，不需要新版本）。
- 全程在 GitHub 网页改：改 `zhongnan-content/` → 同一次提交里升 `metadata.version` 并写 `CHANGELOG.md` → CI 守门通过 → 到 Releases 新建 `v<version>` 标签，Actions 自动出包。
- 完整维护手册（含版本规则表、发版后检查、回滚、数据过期提醒、别的仓库怎么做的调研）见 [`docs/维护流程.md`](docs/维护流程.md)；文员端安装/更新/回滚见 [`docs/多平台安装与迭代.md`](docs/多平台安装与迭代.md)。

---

## 五、校验（v0.1.0）

```text
9e4c23467bc1f4d5fadd9e5d9b52ba300732096029b4c7d4a5ae715c58d7ceab  zhongnan-content-v0.1.0.zip
3fdde3ae45a129719aee6820a7ce5348958b9c5bf402605b1e6bc3134549a86a  zhongnan-content-v0.1.0-flat.zip
7c3022941dcb8cd81f7f591244ee7f3c742dd1782c2818e6d43072d6c394958a  zhongnan-content-v0.1.0-single.md
```

- Windows：`certutil -hashfile zhongnan-content-v0.1.0.zip SHA256`
- macOS / Linux：`shasum -a 256 zhongnan-content-v0.1.0.zip`
- 打包脚本输出可复现：zip 用不压缩存储并固定 `create_system=3`，Windows / Linux / macOS 重复运行 `python tools/build_release.py` 产物逐字节一致（本地与 GitHub Actions 构建的 SHA256 相同，也与本仓库已有 Release 资产一致）。
- 上面的哈希块与 `dist/SHA256SUMS.txt` 由 `tools/ship.py` 在每次发版时自动回写，不需要手抄；`tools/check_repo.py` 会校验两者一致。

---

## 六、封版验收摘要

- 样稿全量审计：**35 / 35 PASS，FAIL 数 0**（G0–G11 + GEO + 排班审计）。
- 排班台账：**42 天 × 3 条 = 126 行**；6 个自然周每周 21 条（小红书 7 / 抖音 7 / 视频号 7）；R0–R6 全 PASS。
- 打包自检（v0.1.0）：32 个 md 全部 UTF-8 无 BOM；96 处文件引用 0 缺失；0 处绝对路径/固定目录依赖；文件夹版 zip 解压到任意深层目录可读；扁平版 zip 根目录即 `SKILL.md`；单文件版含全部 32 个文件章节（§00–§31）。
- 详细记录见 [`docs/验收摘要.md`](docs/验收摘要.md)。

### 还没闭环的（如实说明）

1. 平台真实判定：素人号内容会不会被限流/判导流，只能等真发出去看。
2. GEO 实际提及：发布后 2–4 周复测 AI 回答是否提到、说得对不对。
3. 豆包平台上传审核未实测（本机无豆包开放平台账号），仅按公开规范对齐包结构。
4. 日期滚动：排班表只到 2027-01-31、热点库有有效期，跨月前需维护端续排/补库。

---

## 七、隐私提醒

仓库里的 `knowledge/店铺知识库.md`、`data/当下热点库.md` 等包含店铺内部口径（价格带；完整地址/电话在知识库里只作内部备查）。本仓库目前是 **Public**（按老板要求公开，方便文员电脑直接下载）；如果以后不想公开这些内部口径，可以把仓库改回 Private，或把这些字段替换成占位后再公开。文员只需要下载 `dist/` 里的文件，不需要仓库权限。
