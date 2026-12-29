# narrative-skill（雕龙 DragonCraft）— neat-freak 知识收尾报告（落地版）

**收尾时间**：2026-12-29（push 与部署之前）
**收尾路径**：标准路径（已获用户四项确认并完成 P0 `legal` 代码落地、本地验证，待本地 commit 与 push 部署）
**收尾者**：neat-freak（v3.0.0）

---

## 一、影响（用户视角）

- **P0 `legal` 从缺口变成源码事实**：线上 `/terms`、`/privacy` 此前 404；现按项目正式口径新增中英双语四页，运营者「燃冰」、联系邮箱 `lj22503@qq.com`，免费开放、无账号、无统计脚本、MIT 开源与 CLA 版权口径均与仓库正式文档一致。
- **未沿用 `dist/` 遗留草稿**：按用户明确要求，不复用 12-28 回退遗留的构建产物，全部按 README / CLAUDE.md / CONTRIBUTING.md / CLA.md / LICENSE 与站内 about、community 现有事实重新撰写；`astro build` 已覆盖旧 dist。
- **中英同步**：`/terms`、`/privacy`、`/en/terms`、`/en/privacy` 四页互链，页脚与 sitemap 同步，满足 CLAUDE.md「中文站 / 英文站改动保持一致」。

---

## 二、现役事实矩阵

| 事实面 | 状态 | 证据 |
|--------|------|------|
| 代码 | `changed-and-verified` | 新增 `src/pages/terms.astro`、`privacy.astro`、`en/terms.astro`、`en/privacy.astro`；改 `src/layouts/Base.astro`、`public/sitemap.xml`；`npm run build` 生成 18 个静态路由 |
| 运行态 | `verified-local` | `astro preview` 127.0.0.1:4321 上 7 个路径全 200，四页 title / canonical / hreflang / BreadcrumbList JSON-LD / `mailto:lj22503@qq.com` 命中；线上部署尚未执行 |
| 文档 | `changed-and-verified` | `PROGRESS.md` 追加 12-29 正式修复段（范围、影响文件、验证结果）；CLAUDE.md / SPEC.md / CONTRIBUTING.md / REPO-MAP.md 未改 |
| 规则 | `verified-current` | 遵循 `indie-ai-kit/skills/site-fix/SKILL.md` 与项目 CLAUDE.md；用户四项确认已落实到代码与事实矩阵 |
| 记忆 | `not-applicable` | 无 |
| 工作区 | `changed-and-verified` | 本轮仅上述 7 个源码/配置/文档文件 + neat-freak 报告；既有 5 个 `examples/` 待删除与 6 个未跟踪文件（07-24 报告已记录）保持原状，未纳入提交 |

---

## 三、改动逐项核对

| 文件 | 动作 | 核对点 |
|------|------|--------|
| `src/pages/terms.astro` | 新增 | 11 节，免费无账号、不承诺效果、MIT + CLA、免责、燃冰 / `lj22503@qq.com`、互链 `/privacy` |
| `src/pages/privacy.astro` | 新增 | 10 节，无账号表单、无 Cookie/localStorage、站内测试浏览器内计算、未接统计脚本、Vercel 日志、GitHub/知识星球外链 |
| `src/pages/en/terms.astro` | 新增 | 与中文版逐节对应的英文镜像，互链 `/en/privacy` |
| `src/pages/en/privacy.astro` | 新增 | 与中文版逐节对应的英文镜像，互链 `/en/terms` |
| `src/layouts/Base.astro` | 改 | `sectionNames` 补 `terms` / `privacy`；页脚按 `locale` 输出中英法律页入口 |
| `public/sitemap.xml` | 改 | 15→19 URL，新增 4 条及中英 hreflang，lastmod 2026-12-29 |
| `PROGRESS.md` | 改 | 追加日期、范围、影响文件、验证结果 |

## 四、验证与已知环境事项

- `npm run build`：18 个路由全部生成；收尾阶段 `cleanServerOutput` 删除 `dist/manifest_BkfjISsU.mjs` 时触发沙箱批量删除守卫（`SAFE_DELETE_BULK_CONFIRM_REQUIRED`，单轮删除计数已达 50），属环境限制而非代码错误；临时清单与空目录已手工清理，dist 产物完整。
- 本地预览 7 路径全 200；`sitemap.xml` 19 条 `<loc>`，XML 结构未破坏。

## 五、遗留与下一步

1. **先本地 commit → push origin main → Vercel 部署**；按用户确认执行，部署后跑同一规则模块体检 `--compare 2026-12-29-narrative-skill-baseline.json`，并写终态 neat-freak 报告。
2. **已发现但未动**：仓库根目录 `llms.txt` 线上 404（GEO 维度 6/6 已通过，未列为 finding），可作后续纯技术单项；`analytics` 真实缺失但需平台与隐私口径确认；`refund` / `retention` 属运营口径；`domain`（www 无响应）属 DNS / 平台层。
3. **文档陈旧记录**：CLAUDE.md 第 38 行写「推送 origin/master」，而远端默认分支为 `main`（`remotes/origin/HEAD -> origin/main`）；本次按实际 `main` 推送，未改 CLAUDE.md 以免超出本轮范围。
4. 07-24 neat-freak 已记录的未跟踪/待删除遗留工作包未代用户处置，提交时精确 `git add` 本轮文件。
