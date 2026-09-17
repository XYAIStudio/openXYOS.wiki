# openXYOS Wiki

This Wiki is a **pointer**, not the source of truth.

Authoritative documentation is reviewed in git under [`docs/`](https://github.com/XYAIStudio/openXYOS/tree/main/docs). Please read and send corrections there.

本 Wiki 是口。权威文档在仓 [`docs/`](https://github.com/XYAIStudio/openXYOS/tree/main/docs) 中，请在那里阅和修。

---

## Start here / 从这里开始

1. [README (简体中)](https://github.com/XYAIStudio/openXYOS/blob/main/README.md) · [README (English)](https://github.com/XYAIStudio/openXYOS/blob/main/README.en.md)
2. [Community guide / 区指南](https://github.com/XYAIStudio/openXYOS/blob/main/docs/community/README.md) — 去哪提、五分钟启动、新贡献
3. Local run: `npm ci` → copy `.env.example` to `.env` → `npm run dev` → `http://localhost:5174` (API `http://localhost:3000/api`)
4. [Contributing](https://github.com/XYAIStudio/openXYOS/blob/main/CONTRIBUTING.md) · [Code of conduct](https://github.com/XYAIStudio/openXYOS/blob/main/CODE_OF_CONDUCT.md) · [Security](https://github.com/XYAIStudio/openXYOS/blob/main/SECURITY.md)

Current status: **community release candidate** (openXYOS **0.6.3**). Suitable for local development and evaluation — **not** claimed production-ready.

当状：**社发布候版**（openXYOS **0.6.3**）。适合本地发与评**尚未称可直接用于生产**

---

## FAQ for new developers / 新发者问答

These Q&A threads have maintainer-accepted answers. Prefer reading them before opening a new question.

帖子已有维者采纳答，提请先阅读：

| Topic / 主题 | Discussion |
| --- | --- |
| openXYOS vs XYOS · 12 modules | [#6](https://github.com/XYAIStudio/openXYOS/discussions/6) |
| Local install pitfalls / 本地启动坑 | [#7](https://github.com/XYAIStudio/openXYOS/discussions/7) |
| Module secondary development / 模块二开 | [#8](https://github.com/XYAIStudio/openXYOS/discussions/8) |
| Agent Studio → org onboarding / 智体组织 | [#9](https://github.com/XYAIStudio/openXYOS/discussions/9) |
| Production & open-source boundary / 生产与开源界 | [#10](https://github.com/XYAIStudio/openXYOS/discussions/10) |
| Issues vs Discussions · first contributions | [#11](https://github.com/XYAIStudio/openXYOS/discussions/11) |
| Open newbie corner / 自由提问 | [#2](https://github.com/XYAIStudio/openXYOS/discussions/2) |

Still stuck?  [Start a Q&A](https://github.com/XYAIStudio/openXYOS/discussions/new?category=q-a)

---

## Ask the community / 向社区提问

Do **not** use Issues for install or how-to questions.

安装与用问走 Discussions，不要 Issue。

- [Welcome / 欢](https://github.com/XYAIStudio/openXYOS/discussions/1)
- [Roadmap ideas / 路线图](https://github.com/XYAIStudio/openXYOS/discussions/3)
- [Share an idea](https://github.com/XYAIStudio/openXYOS/discussions/new?category=ideas)
- [Show and tell](https://github.com/XYAIStudio/openXYOS/discussions/new?category=show-and-tell)
- Bugs / actionable features → [Issues](https://github.com/XYAIStudio/openXYOS/issues/new/choose)
- Vulnerabilities → [private reporting](https://docs.github.com/en/code-security/security-advisories/working-with-repository-security-advisories/privately-reporting-a-security-vulnerability)

---

## What you get in the public edition / 公开版能速览

Signed-in surface is **12 modules**: Workspace, Announcements, Organization, HumanAI Resources, Skills, Collaboration, Agent Studio, Tasks, Knowledge, Reflection, Governance, Settings.

登公开为述 **12 个模块**工作台与系统设置常不可关）。权威契：

- [`backend/open-module-catalog.ts`](https://github.com/XYAIStudio/openXYOS/blob/main/backend/open-module-catalog.ts)
- [`frontend/src/open-modules.ts`](https://github.com/XYAIStudio/openXYOS/blob/main/frontend/src/open-modules.ts)
- Router: [`OpenApp.tsx`](https://github.com/XYAIStudio/openXYOS/blob/main/frontend/src/OpenApp.tsx)

`docs/archive/` holds quarantined commercial/historical material — **not** the public feature list.

---

## Key docs / 关键文档

- [Install language index](https://github.com/XYAIStudio/openXYOS/blob/main/docs/i18n/README.md)
- [Operation guide (zh-CN)](https://github.com/XYAIStudio/openXYOS/blob/main/docs/guides/operation-guide.zh-CN.md)  [en](https://github.com/XYAIStudio/openXYOS/blob/main/docs/guides/operation-guide.en.md)
- [Architecture](https://github.com/XYAIStudio/openXYOS/blob/main/docs/architecture.md)
- [Module development](https://github.com/XYAIStudio/openXYOS/blob/main/docs/module-development.md)
- [Open-source scope](https://github.com/XYAIStudio/openXYOS/blob/main/docs/open-source-scope.md)
- [Localization policy](https://github.com/XYAIStudio/openXYOS/blob/main/docs/i18n/POLICY.md)
- [Governance / release gate](https://github.com/XYAIStudio/openXYOS/tree/main/docs/governance)
- [Changelog (community)](https://github.com/XYAIStudio/openXYOS/blob/main/CHANGELOG.md)

Site: [openxyos.cnxy.tech](https://openxyos.cnxy.tech/)