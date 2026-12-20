# 开发接力状态

> 仅保存恢复开发所需的最小状态。架构见 [`ARCHITECTURE.md`](ARCHITECTURE.md)，决策见 [`DECISIONS.md`](DECISIONS.md)，阶段计划见 [`CURRENT_PLAN.md`](CURRENT_PLAN.md)。

- **Last Updated**：2026-12-20 16:40 GMT+8
- **Current Branch**：`dev`
- **Remote**：远端名以各机 `git remote -v` 为准；本机为 `origin`，指向 `https://github.com/miozen/nexnav.git`（原 `miozen/Navix` 已就地重命名）
- **HEAD / Last Commit**：以 `git rev-parse HEAD` 为准（本次 NexNav 家族化升级提交后同步推送 `origin/dev` 并通过 PR 合并至 `origin/main`）
- **Local vs Remote**：提交推送并合并 PR 后，本地 `dev` / `main` 与 `origin/dev` / `origin/main` 保持完全同步
- **Working Tree**：提交后保持工作区干净
- **Current Phase**：P0 ～ P3 全部完成；D-017 NexNav 家族化品牌及 UI 升级已完成验收并合并至 `main`
- **Current Task**：无进行中开发任务；待核验 Cloudflare Workers 生产部署与线上显示
- **Last Completed**：
  - GitHub 仓库 `miozen/Navix` 已就地重命名为 `miozen/nexnav`，本地 `origin` 已更新并验证连通。
  - 新增 `public/favicon.svg`（Nex 体系一极客切角光轨 + 双色指南针菱形，`#818CF8` / `#2DD4BF`）并同源生成多尺寸 `public/favicon.ico`（16/32/64px），左上角设置按钮改用无外框网站标识，暗黑模式外部站点图标增加柔白底托。
  - 完成 `public/index.html`、`public/assets/js/core/i18n.js`、`public/assets/css/app.css`、`tests/smoke.test.mjs`、`wrangler.jsonc`（仅注释）、`README.md`、`AGENTS.md` 与核心文档的增量更新。
  - 本地隔离预览完成视觉与交互验收（0 报错），自动化测试 43/43 全部通过。
- **Validation Performed**：
  - `node --test tests/*.test.mjs`：43/43 全部通过
  - 全量 `src/` 与 `public/assets/js/` 语法检查 `node --check` 通过
  - `git diff --check` 通过
  - 本地隔离预览（Mock KV）完成方案 A 标识、无外框左上角标识按钮、暗黑模式图标柔白底托、桌面深/浅色、设置面板、登录弹窗、搜索引擎切换、390×844 移动端响应式验证
- **Validation Pending**：
  - 在 Cloudflare Workers 后台核验 GitHub 仓库重命名为 `miozen/nexnav` 后的 Git 集成绑定与生产部署结果
- **Known Issues / Blockers**：
  - 为保护既有生产 Worker、自定义域名与 `SESSION_SECRET` 不中断，`wrangler.jsonc` 暂保留服务名 `navix` / `navix-preview` 与原 KV ID（`e20a2207b12549a7abe68eb7ce272b24`）。
  - 管理员密码：内置默认 `navix666`，首次登录必须改密，改密后写入 KV `admin_auth`；旧密码 `admin888` 不得复用（D-015）。
  - 版本检测仅为尽力而为提示；会话失效受 KV 最终一致性影响。
  - 回退目标必须是已修复漏洞的 `main` 提交，不得回退到 Pages 旧版。
- **Exact Next Action**：
  1. 在 Cloudflare Workers 后台确认 GitHub 仓库 `miozen/nexnav` 自动部署已触发并成功上线。
  2. 访问线上生产地址抽查新标识、深浅色主题、设置面板与既有配置兼容性。
- **Cross-machine Ready**：`YES`（以 `origin/dev` 或 `origin/main` 为接力点；其他开发机需执行 `git remote set-url origin https://github.com/miozen/nexnav.git`）

## 稳定恢复清单

新电脑或新会话按以下顺序恢复：

```bash
# 远端名以 git remote -v 为准（本机 origin，部分机器 navix）
git fetch origin
git checkout dev
git pull --ff-only origin dev
git status --short --branch
git rev-parse HEAD
```

然后依次读取：`AGENTS.md` → `docs/ARCHITECTURE.md` → `docs/DECISIONS.md` → `docs/CURRENT_PLAN.md` → `docs/HANDOFF.md`，并以源码与 `git` 状态复核。不要依赖历史聊天记录恢复项目状态。
