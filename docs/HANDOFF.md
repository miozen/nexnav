# 开发接力状态

> 仅保存恢复开发所需的最小状态。架构见 [`ARCHITECTURE.md`](ARCHITECTURE.md)，决策见 [`DECISIONS.md`](DECISIONS.md)，阶段计划见 [`CURRENT_PLAN.md`](CURRENT_PLAN.md)。

- **Last Updated**：2026-12-20 20:59 GMT+8
- **Current Branch**：`dev`
- **Remote**：远端名以各机 `git remote -v` 为准；本机为 `origin`，指向 `https://github.com/miozen/nexnav.git`（原 `miozen/Navix` 已就地重命名）
- **HEAD / Last Commit**：以 `git rev-parse HEAD` 为准（本轮 `wrangler.jsonc` 命名统一提交后同步推送 `origin/dev` 并通过 PR 合并至 `origin/main`）
- **Local vs Remote**：提交推送并合并 PR 后，本地 `dev` / `main` 与 `origin/dev` / `origin/main` 保持完全同步
- **Working Tree**：提交后保持工作区干净
- **Current Phase**：P0 ～ P3 全部完成；D-017 NexNav 家族化改造与项目内部命名统一已完成
- **Current Task**：无进行中开发任务；待用户在 Cloudflare 控制台手动将生产 Worker 重命名为 `nexnav` 并核验生产部署
- **Last Completed**：
  - 将 `wrangler.jsonc` 中生产 Worker `name` 由 `navix` 统一为 `nexnav`，`env.preview.name` 由 `navix-preview` 统一为 `nexnav-preview`；完整保留既有 KV Namespace ID、`NAV_DB` 绑定与环境变量不变。
  - 增量更新 `README.md`、`docs/DECISIONS.md`（D-017）、`docs/CURRENT_PLAN.md`、`docs/HANDOFF.md`。
- **Validation Performed**：
  - 已逐行静态核验 `wrangler.jsonc` JSONC 结构与 KV/ASSETS/vars 绑定无误（未改动业务源码与测试文件）
  - `node --test tests/*.test.mjs`：43/43 全部通过
  - `git diff --check`：通过
- **Validation Pending**：
  - 用户在 Cloudflare 控制台手动将生产 Worker 重命名为 `nexnav` 并核验 Git 集成与生产部署
- **Known Issues / Blockers**：
  - 生产 KV Namespace 名称仍为既有 `Navix`（ID `e20a2207b12549a7abe68eb7ce272b24`，绑定 `NAV_DB`），按约束保留不变。
  - 管理员密码：内置默认 `navix666`，首次登录必须改密，改密后写入 KV `admin_auth`；旧密码 `admin888` 不得复用（D-015）。
  - 版本检测仅为尽力而为提示；会话失效受 KV 最终一致性影响。
  - 回退目标必须是已修复漏洞的 `main` 提交，不得回退到 Pages 旧版。
- **Exact Next Action**：
  1. 在 Cloudflare 控制台手动将现有 Worker 服务重命名为 `nexnav`（确保与 `wrangler.jsonc` 的 `"name": "nexnav"` 一致，且绑定 `miozen/nexnav` 仓库）。
  2. 核验 `main` 合并后生产自动部署成功及线上显示正常。
- **Cross-machine Ready**：`YES`（提交推送后以 `origin/dev` 或 `origin/main` 为接力点）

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
