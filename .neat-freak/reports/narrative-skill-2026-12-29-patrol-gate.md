# narrative-skill（雕龙 DragonCraft）— neat-freak 知识收尾报告

**收尾时间**：2026-12-29
**收尾路径**：轻量路径（站点巡检命中确认闸门；本轮未改代码、未部署、未 push，仅核对工作区与沉淀事实）
**收尾者**：neat-freak（v3.0.0）

---

## 一、影响（用户视角）

- **P0 `legal` 确认为真实缺口**：线上 `/terms`、`/privacy` 均 404；`src/pages/` 无对应页面，`src/layouts/Base.astro` 页脚无入口，`public/sitemap.xml` 无条目。
- **发现可直接复用的本地草稿**：被 `.gitignore` 忽略的 `dist/terms/index.html`、`dist/privacy/index.html`（2026-12-28 13:53 构建产物）含完整中文用户协议与隐私政策，运营者「燃冰」、邮箱 `lj22503@qq.com`，且与雕龙真实内容一致；`dist/sitemap.xml` 含两页条目。该草稿来自 12-28 误做后回退的构建，**下一次 `astro build` 会清空 dist**，若确认采用需先还原 `src` 源码。
- **重复确认闸门而非重复误做**：12-28 的用户 4 条反馈已澄清归属 `mangofolio forge`，不属于本项目；本轮按纪律停下，不替用户填法律主体与联系邮箱。

---

## 二、现役事实矩阵

| 事实面 | 状态 | 证据 |
|--------|------|------|
| 代码 | `verified-current` | HEAD `648bec1`；Astro 4 静态站，`src/pages/` 中英各 7 页，本轮未改动任何源码 |
| 运行态 | `changed-and-verified` | 线上 `https://diaolong.mangofolio.com/` 200；体检 56 分 / 10/18（P0 1、P1 3、P2 3）；`/terms`、`/privacy` 404，`/robots.txt`、`/sitemap.xml`、`/about` 200 |
| 文档 | `verified-current` | CLAUDE.md / PROGRESS.md / SPEC.md / REPO-MAP.md / README 中英文；本轮追加 PROGRESS 巡检闸门记录 |
| 规则 | `verified-current` | 站点巡检遵循 `indie-ai-kit/skills/site-fix/SKILL.md`：一次只闭环一项、涉法律主体与联系邮箱必须停下确认 |
| 记忆 | `not-applicable` | 无 |
| 工作区 | `changed-and-verified` | 既有 5 个 `examples/` 删除待提交 + 6 个未跟踪文件（含 2 份 SEO 文档、草稿与图片）保持原状未动；本轮仅新增 neat-freak 报告与 PROGRESS 追加段落 |

---

## 三、关键发现

### 3.1 误判与商业决策排除

| finding | 判定 | 证据 |
|---------|------|------|
| `money-path`（P1） | 既有商业决策，非技术缺口 | 站点免费开放、不设注册登录与在线收款（README、`dist/terms/index.html` §1） |
| `analytics`（P1） | 真实缺口，但不在本仓库直接修 | `src/`、`public/`、`dist/` 均无统计脚本特征；`dist/privacy/index.html` 明确写「当前未接入访问统计、广告或第三方追踪脚本」，补统计需同步改隐私口径并确认平台与授权 |
| `refund`（P1） | 闸门 | 无收款入口；退款权益口径与法律文本同属需确认范围 |
| `domain`（P2） | 不在本仓库修 | `www.diaolong.mangofolio.com` 无响应，属 DNS / 托管平台绑定 |
| `retention`（P2） | 闸门 | 站点刻意不设注册登录与表单，留资方式属运营决策 |
| `content`（P2） | 待内容规划 | 无 `/blog`、`/docs`、`/changelog`；仓库根目录 `llms.txt` 在线上 404，可后续作为纯技术项单独处理 |

### 3.2 本地法律草稿的确切位置与局限

- `dist/terms/index.html`（11940 B）标题「用户协议 | 雕龙 DragonCraft」，10 节，生效日期 2026-12-28；
- `dist/privacy/index.html`（10335 B）标题「隐私政策 | 雕龙 DragonCraft」，9 节，生效日期 2026-12-28；
- `dist/sitemap.xml` 第 110 / 116 行含 `/terms/`、`/privacy/`；
- **局限**：`dist/` 被 `.gitignore` 忽略，不是受版本控制的正式源码；需用户确认后方可还原为 `src/pages/*.astro` 并同步页脚与 sitemap。

---

## 四、工作区核对

- 分支 `main`，HEAD `648bec1`，远端 `git@github.com:lj22503/diaolong-skill.git`；未 push、未部署。
- 既有未跟踪/待删除文件为 07-24 neat-freak 报告已记录的遗留工作包，本轮不代用户处置。
- 本轮无代码改动，未运行 `astro build`（会清空 `dist/` 内待核对的法律草稿）。

## 五、待用户确认（P0 `legal`）

1. 是否确认运营者署名「燃冰」、联系邮箱 `lj22503@qq.com` 用于雕龙的 `/terms`、`/privacy`？
2. 是否采用 `dist/` 中 2026-12-28 中文法律草稿作为基线，还原为 `src/pages/terms.astro`、`src/pages/privacy.astro` 并同步 Base.astro 页脚与 `public/sitemap.xml`？
3. 是否需要英文镜像页 `/en/terms`、`/en/privacy`？
4. 确认后是否允许本地 commit 并 push 触发 Vercel 部署（部署后才做线上复查与终态 neat-freak）？
