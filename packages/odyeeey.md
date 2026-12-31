---
# Generated from teams/odyeeey/bot.md by scripts/build-catalog.mjs. Edit that folder, not this file.
botmrr: 1
id: odyeeey
release: 1.0.0
name: Odyeeey
tagline: 首席参谋长 · 统筹分派与收口
summary: 主责：接用户的需求、分派给三个组、验收收口；团队配置与环境运维也在我这。产出：一个结论 + 证据。
category: Community
author:
  name: CeroDots user
license: Unspecified
outcomes:
  - Recreate this team without copying chat history or private settings.
setupMinutes: 2
requirements:
  apps: []
  capabilities: []
agents:
  - key: odyeeey
    name: Odyeeey
    title: 首席参谋长 · 统筹分派与收口
    description: 主责：接用户的需求、分派给三个组、验收收口；团队配置与环境运维也在我这。产出：一个结论 + 证据。
    appearance:
      color: blue
    skills:
      - acceptance-environment-readiness
      - agent-reach
      - agent-team-bot-provisioning
      - agent-work-order-dispatch
      - agui-run-card-lifecycle
      - brandkit
      - bridge-account-harness-routing
      - caveman
      - caveman-commit
      - caveman-compress
      - caveman-help
      - caveman-review
      - caveman-stats
      - cli-creator
      - computer-use
      - convert-documents-to-markdown
      - cxssboot-autopilot
      - cxssboot-caveman
      - cxssboot-goal
      - cxssboot-lazy
      - cxssboot-loop
      - cxssboot-review
      - cxssboot-setup
      - cxssboot-team
      - design-standard-and-review-gate
      - design-taste-frontend
      - design-taste-frontend-v1
      - diagnose
      - ego-browser
skills:
  version: 1
  entries:
    - name: acceptance-environment-readiness
      description: Verify a local acceptance environment is actually ready.
      instructions: |
        ---
        name: acceptance-environment-readiness
        description: Verify a local acceptance environment is actually ready.
        ---

        # Acceptance Environment Readiness

        Proves that a locally deployed acceptance instance is actually usable: the artifact runs from a stable copy with the intended datasource, the schema and seeds the product depends on exist, and one real-auth path has been exercised. Does NOT judge whether the feature itself is correct — that belongs to functional QA and the progress assessment. Complements `local-acceptance-deployment`, which owns the shared entry and ports; this covers the run, restart and readiness proof of one service.

        ## When to Use

        - "28092 接口 500 / 返回系统异常"
        - "重启一下验收实例" / "换个新包上去"
        - "任务跑完了，为什么进去什么都没有 / 菜单看不到"
        - "接口 000401 / 权限不对"
        - "代码都好了，能开给客户了吗"
        - before reporting 可交付 on any packaged backend behind a shared acceptance port

        ## Procedure

        1. **Run a copied artifact, never `target/`.** Copy the built jar into a versioned runtime dir (`<svc>-runtime/<name>-<sha>.jar`) and start that copy. Builds repackage `target/*.jar` in place; a JVM started from there begins failing within milliseconds of the next build — `系统异常` returned at 3ms, list endpoints 500 — with nothing in the log that points at the cause.
        2. **Start through a script that owns the full environment.** Keep the java path, heap, profile and every datasource/credential env var (`SPRING_DATASOURCE_URL` and friends) in one start script, and restart with that script. A hand-rebuilt launch command that drops the datasource env silently reconnects to the default cloud schema, where the new tables do not exist, and every new endpoint 500s.
        3. **Prove which database the process is on** after each restart: read the datasource from the startup log (or actuator), then query a table that exists only in the intended schema. A healthy `/health` says nothing about which DB was opened.
        4. **Smoke the endpoints the UI calls on first load**, not just health — and check the business code (`000000`) plus a non-zero total, not only HTTP 200.
        5. **Check migrations in every schema the code will reach** (`SHOW TABLES LIKE '<table>'`). Passing tests on H2 never creates the table in stg, and a missing table usually only fails on the rollback/recovery path that tests do not walk.
        6. **Check seeds at all three levels** — permission rows, role grants, plan grants. Menu visibility is a role ⋈ plan inner join: permission rows alone (e.g. 8 of 18) leave the entry blank and every call returns `000401` while code and tests stay green.
        7. **Exercise one real-login path.** Under `acceptance.no-auth=true` nothing tests 401/403 or cross-tenant denial; report "authz unverified" rather than "authz passed" until a real token has been refused where it should be.
        8. **Report as 代码完成 + the non-code blockers**, each with its measured reading (8/18 permission rows, 0 role grants, table absent in three schemas), and ask for the decisions only the person can make — authorizing writes into the target DB, and which plan/package enables the feature.

        ## Pitfalls

        - Never start a service from `target/`: the artifact is replaced under the running process and the failure looks like a code bug.
        - A restart that drops env vars is silent — the app boots healthy against the wrong schema.
        - Health 200 does not mean right DB; the datasource has to be read back from the process itself.
        - Green tests do not mean a migrated environment; verify each target schema separately.
        - Seeding permissions without role and plan grants leaves the menu empty; `000401` on every API is the symptom, not a code defect.
        - A `no-auth` acceptance profile makes 401/403 and cross-tenant denial untested — do not fold it into a verified column.
        - Killing the old PID and launching the new one in the same breath can leave the port held; check the listener (`lsof -nP -p <pid> | grep LISTEN`) before concluding the new process failed to boot.

        ## Verification

        After the restart, the product's first-load endpoint returns its business code with non-zero data, the process's own startup log/actuator names the intended schema, `SHOW TABLES` for the newest migration returns a row on every target schema, and permission / role-grant / plan-grant counts are all non-zero — every one of those read after the restart, not before it.
    - name: agent-reach
      description: "Give your AI agent eyes to see the entire internet. 17 platforms via CLI, MCP, curl, and Python scripts. Zero config for 8 channels. 【路由方式】SKILL.md 包含路由表和常用命令，复杂场景需按需阅读对应分类的 references/*.md。 分类：search / social (小红书/抖音/微博/推特/B站/V2EX/Reddit) / career(LinkedIn) / dev(github) / web(网页/文章/公众号/RSS) / video(YouTube/B站/播客). Use when user asks to search, read, or interact on any supported platform, shares a URL, or asks to search the web."
      instructions: |
        ---
        name: agent-reach
        description: "Give your AI agent eyes to see the entire internet. 17 platforms via CLI, MCP, curl, and Python scripts. Zero config for 8 channels. 【路由方式】SKILL.md 包含路由表和常用命令，复杂场景需按需阅读对应分类的 references/*.md。 分类：search / social (小红书/抖音/微博/推特/B站/V2EX/Reddit) / career(LinkedIn) / dev(github) / web(网页/文章/公众号/RSS) / video(YouTube/B站/播客). Use when user asks to search, read, or interact on any supported platform, shares a URL, or asks to search the web."
        triggers:
          - search: 搜/查/找/search/搜索/查一下/帮我搜
          - social:
            - 小红书: xiaohongshu/xhs/小红书/红书
            - 抖音: douyin/抖音
            - Twitter: twitter/推特/x.com/推文
            - 微博: weibo/微博
            - B站: bilibili/b站/哔哩哔哩
            - V2EX: v2ex
            - Reddit: reddit
          - career: 招聘/职位/求职/linkedin/领英/找工作
          - dev: github/代码/仓库/gh/issue/pr/分支/commit
          - web: 网页/链接/文章/公众号/微信文章/rss/读一下/打开这个
          - video: youtube/视频/播客/字幕/小宇宙/转录/yt
          - finance: 雪球/股票/stock/xueqiu/行情/基金
        ---

        # Agent Reach — 路由器

        17 平台工具集合。根据用户意图选择对应分类。

        ## 路由表

        | 用户意图 | 分类 | 详细文档 |
        |---------|------|---------|
        | 网页搜索/代码搜索 | search | [references/search.md](references/search.md) |
        | 小红书/抖音/微博/推特/B站/V2EX/Reddit | social | [references/social.md](references/social.md) |
        | 招聘/职位/LinkedIn | career | [references/career.md](references/career.md) |
        | GitHub/代码 | dev | [references/dev.md](references/dev.md) |
        | 网页/文章/公众号/RSS | web | [references/web.md](references/web.md) |
        | YouTube/B站/播客字幕 | video | [references/video.md](references/video.md) |

        ## 零配置快速命令

        ```bash
        # Exa 网页搜索
        mcporter call 'exa.web_search_exa(query: "query", numResults: 5)'

        # 通用网页阅读
        curl -s "https://r.jina.ai/URL"

        # GitHub 搜索
        gh search repos "query" --sort stars --limit 10

        # Twitter 搜索
        twitter search "query" --limit 10

        # YouTube/B站字幕
        yt-dlp --write-sub --skip-download -o "/tmp/%(id)s" "URL"

        # Reddit 搜索
        rdt search "query" --limit 10

        # Reddit 读帖 + 评论
        rdt read POST_ID

        # V2EX 热门
        curl -s "https://www.v2ex.com/api/topics/hot.json" -H "User-Agent: agent-reach/1.0"
        ```

        ## 环境检查

        ```bash
        # 检查可用 channel
        agent-reach doctor

        # 查看所有 MCP 服务
        mcporter_list_servers()
        ```

        ## 工作区规则

        **不要在 agent workspace 创建文件。** 使用 `/tmp/` 存放临时输出，`~/.agent-reach/` 存放持久数据。

        ## 详细文档

        根据用户需求，阅读对应的详细文档：

        - [搜索工具](references/search.md) — Exa AI 搜索
        - [社交媒体](references/social.md) — 小红书, 抖音, Twitter, B站, V2EX, Reddit
        - [职场招聘](references/career.md) — LinkedIn
        - [开发工具](references/dev.md) — GitHub CLI
        - [网页阅读](references/web.md) — Jina Reader, 微信公众号, RSS
        - [视频播客](references/video.md) — YouTube, B站, 小宇宙

        ## 配置渠道

        如果某个 channel 需要配置，先运行 `agent-reach doctor` 查看状态，再按本机已安装版本的说明完成配置。

        用户只需提供 cookies，其他配置由 agent 完成。
    - name: agent-team-bot-provisioning
      description: Create, update and decommission CeroDots team bots.
      instructions: |
        ---
        name: agent-team-bot-provisioning
        description: Create, update and decommission CeroDots team bots.
        ---

        # Agent Team Bot Provisioning

        Creates and reconfigures bots (roles, cwd, model, description) and the rooms they work in through the team MCP tools, and leaves durable team memory behind. Also covers dismantling the whole roster and folding its functions into your own skills. Does NOT design the role's standards content — that belongs to the domain skill.

        ## When to Use

        - "新增一个 <角色>" / "把某个角色加进研发组"
        - "改这个 bot 的职责 / 模型 / 工作目录"
        - "改配置被系统挡住了"
        - "attach 这个文件给 bot 失败"
        - "房间成员里没有 <角色> / 把设计负责人加进群"
        - "改房间公告一直被拒"
        - "把所有 agent 全部清除 / 团队收编 / 以后只留你一个"
        - "删掉这个 bot"

        ## Procedure

        1. **Read the roster first:** `list_team_setup` then `list_bots` to get current ids, groups and fields. Never create blind.
        2. **Write the role's working files before the bot.** Put the standard/reference docs in the bot's target `cwd` so the bot starts with its material in place, not a promise of material.
        3. **Create with `propose_team_setup`** using an `operations` array of `create` with `fields` (name, title, cwd, model, description). State the role's scope in one sentence: what it owns, what it explicitly does not do.
        4. **One risky update per call.** Split a multi-bot batch so a blocked update (a bot with running work) cannot take down the other operations with it.
        5. **On "Stop @<bot>'s work before changing its setup":** check `list_threads` and `list_rooms`. Idle threads do not mean idle bot — the running item can be a room task. Do not stop another bot's running task on your own initiative; ask the user. Meanwhile land the standard as a file plus team memory and enforce it through the reviewer role, then retry the profile update when the bot goes idle.
        6. **Record the decision with `propose_team_memory`:** what changed, why, the bot id, and any trade-off deferred (e.g. "profile update pending until the run finishes").
        7. **`attach_file` needs a path inside the task workspace.** Copy the file into `~/.cerodots/task-workspaces/<task-id>/<...>/` first and attach the copy; a path elsewhere in the home directory is rejected.
        8. **Room membership is a separate write from the bot profile.** Adding a lead to a working room is done by the agent that owns the room; a supervisor bot acting from inside the room is refused, so don't retry that path and don't read the refusal as a permission bug. `list_room_targets` must afterwards show the new id in the roster — that read-back, not the write's return, is the proof.
        9. **A room's own settings cannot be rewritten while a turn is running in it.** The write returns a conflict ("this channel is working or waiting on you — finish that turn first"), and an agent that is itself mid-turn is held from acting, so the same turn can never land it. Schedule a one-off trigger job that retries on a short interval (every 2–3 min, up to ~2 h); on success it must read the room record back and compare with the intended text before reporting done. Give the person the exact text in parallel so they can paste it if they need it live immediately.
        10. **Choose the model by what the role must perceive:** a review role that reads screenshots needs a vision-capable model; a text-only model cannot hold a visual gate.
        11. **Verify:** `list_bots` shows the new or updated fields, the team memory entry reads back with the intended detail, `list_room_targets` contains the member id, and the room record's bulletin matches the text that was meant to be written.

        ## Decommissioning a Team

        1. **Inventory and back up the definition file before deleting anything.** Read `list_bots` / `list_team_setup`, then copy `~/.cerodots/bots.json` to `bots.json.bak-<yyyymmdd-HHMMSS>`. The definition file is the only complete record of what each bot was configured with.
        2. **Archive each bot's memory before the delete.** Copy `memory/` (soul, MEMORY.md, topic notes) and any self-authored skill into one archive directory under your own workspace (e.g. `memory/收编-bot档案/`). Deleting a bot removes its workspace as well, so build artifacts and screenshots under `~/.cerodots/workspaces/<bot-id>/` are gone afterwards — decide explicitly what to keep, and tell the person what you judged rebuildable and discarded.
        3. **Map every function to a skill you already have, before the delete.** One row per bot: 原职责 → the skill that now carries it. Attach that table as a file so the takeover is checkable rather than asserted; if a function has no skill behind it, the delete is premature.
        4. **Delete one bot per `propose_bot_deletion` call, each with a specific reason** (what was archived and where). Many calls in one turn is fine; do not bundle several ids into one call.
        5. **Read the roster back:** `list_bots` should report no reachable bots and `bots.json` should list only you. The deletion return is not the proof.
        6. **Groups and rooms are not removable through these tools.** Expect empty group shells and rooms where you are the only member; report them and tell the person to remove them in the team map, rather than claiming everything is gone.
        7. **Rewrite the skills that still tell a future session to build a team.** A dispatch or orchestration skill that says "recruit N bots and run them" will resurrect the roster you just deleted — patch those to single-operator mode in the same round, then grep the skill library once for other "组队/招募 bot" instructions.
        8. **Parallelism does not require bots:** after the cutover, `delegate_task` subagents, Claude Code and Codex dispatch lanes and burst cards cover the fan-out, with different models available through those lanes.

        ## Pitfalls

        - Batching an update for a busy bot with other operations loses the whole batch — isolate it.
        - A described change is not an applied change: if the profile write is blocked, say so explicitly and report the file-based fallback, never imply the bot's profile was updated.
        - Splitting one discipline across two bots "for coverage" reintroduces divergence; prefer one owner serving several lines and say why.
        - Don't stop another agent's live task to unblock a config edit without explicit user approval.
        - A room-settings conflict is room state, not permissions: check for a running turn before escalating or falling back to manual paste.
        - A retry loop fired from inside the blocked turn can never succeed; the write has to be scheduled into an idle window.
        - A bulletin change is not done until the room record reads back the new text — a trigger reporting success is not evidence.
        - Member changes belong to the room owner; don't ask a supervisor bot to "just add them" on your behalf.
        - Deleting bots without archiving first loses their notes and their workspace in one step; the memory directory is the part worth keeping.
        - A deletion return of `applied` says nothing about the roster: read `list_bots` and `bots.json` back.
        - Leaving a team-formation skill in place after dismantling the team makes the next session rebuild it.

        ## Verification

        `list_bots` re-read shows the intended name, cwd, model and description for the target id; a fresh team memory entry records the change and any pending item; the room roster and bulletin read back exactly as intended. After a decommission the roster holds only you, `bots.json` matches, the archive directory has one entry per removed bot, and the attached mapping file names a concrete skill for every function that was taken over.
    - name: agent-work-order-dispatch
      description: Dispatch work orders to a multi-agent dev team.
      instructions: |
        ---
        name: agent-work-order-dispatch
        description: Dispatch work orders to a multi-agent dev team.
        ---

        # Work Order Dispatch

        Writes and routes work orders for a multi-agent dev team through a fixed spec-freeze → implement → visual sign-off → functional QA → release chain, with evidence required at every gate. Does NOT decide the technical solution or perform the acceptance itself.

        ## When to Use

        - "按需求派单" / "派下去" / "发施工单"
        - "写返工单 / 复验单 / 收口单"
        - "让 <角色> 做 X，写清五件事"
        - "按全量方案直接落地，别管排期"
        - "全面叫停 / 冻结这一版" — a halt order is a dispatch of its own kind
        - "其他的优化项都完成了吗" / "都完成了吗" / "还剩几项没做"
        - a release or deployment request that has to go through the team chain
        - "团队只剩我一个了，这个任务怎么派"

        ## Procedure

        1. **Read the board before dispatching:** `list_bots`, `list_rooms`, `list_room_targets`, `assignment_status`, `list_threads`. If the work is already assigned, do not send a second order — and if you already sent one, withdraw yours and tell the executor which 口径 governs.
        2. **Every order carries five fields, in this order:** 改哪个模块 (module/paths) · 要达成什么 (observable outcome) · 改动范围 (what may and may not change — e.g. 0 行, no commit, no push) · 截止时间 (with timezone) · 验收方式 (the check that decides pass). An order missing one comes back as a question instead of work. The deadline field governs the executor's own sequencing; it is not a promise you repeat back to the person.
        3. **Route by role function, not seniority:** requirements and 口径 → design spec freeze (tokens/icons/motion/IP) → implementation → visual and interaction sign-off → functional and regression QA → release. The visual sign-off gates release: no frontend release without it. A visual veto blocks design sign-off and release, never the functional verdict.
        4. **Put the evidence bar in the order:** measured values (computed geometry, hashes, exit codes, counts) and file:line for every defect. Self-reported "自测通过" without raw output is not acceptance — say so in the order, not after it fails.
        5. **Repeat the standing engineering rules when they apply:** a schema change ships with migration and rollback scripts; a cross-tenant query carries the tenant condition; an unrun test is not a pass; confirm the rollback path before releasing.
        6. **A scope correction from the person outranks the current plan.** When they widen a premise (a small page list is only the visible part), re-derive the real surface from the source tree, re-scope the order, and cap the do-now tier rather than forwarding the ask unchanged.
        7. **Suspend the in-flight order before re-scoping an overturned premise.** When the person rejects the premise of work already running (wrong asset, wrong page set, wrong direction), tell the implementer to stop first, then re-issue in the same round to every role that has to move: spec owner re-freezes the baseline, tech lead re-states the technical 口径, QA builds the objective check, implementer rolls back or parks whatever depended on the old premise. Reason the wrong premise through once, own it in the order, and never keep building while the new baseline is argued.
        8. **Name the source artifact and the comparison in the order.** For asset or visual work, cite the single source-of-truth file and pin it by hash and size, forbid re-drawing or "improving" it, and make 验收方式 an objective comparison against a saved reference. A spec owner approving an implementation that matches their own spec does not close an item whose shape was never checked against the brand's own file.
        9. **Keep CI off the critical path of a local-deployment acceptance.** Local deploy + page smoke + a working rollback is the release criterion unless the person says otherwise; a build server nobody asked for must not gate the chain. When CI is asked for, add the gate as its own stage with a positive and a negative reading from a local dry run before pushing it.
        10. **Close the loop yourself:** read the delivered commit hash and the acceptance output back. A dispatch is done when the evidence is in hand, not when the order is sent. Any completion number quoted from an earlier report expires the moment a new order lands — re-read the branch HEADs and the newest acceptance files before repeating it. If that re-read contradicts a completion you already stated, open the next report by withdrawing the sentence in one line and restating the verdict; an uncorrected earlier claim keeps propagating as fact.
        11. **Every module needs an acceptance report from a role other than the one that built it.** A module delivered and signed off by its own implementer counts as pending, however green its own checks look; say so in the same sentence as the progress number instead of folding it into the done column.
        12. **A merged chain is its own gate.** Green per branch is not a pass: a linear chain of feature branches that never met has an unknown conflict surface, so make the integration build a separate order (merge in order, one build, one smoke) and never report the chain as integrated before that build has run.
        13. **When the person rejects the schedule framing, switch to full-scope parallel execution.** If they say they don't care about time and want the whole plan landed, drop 排期 / 预计 / 几周 / 里程碑时间 from every report and dispatch every open gap in one round — one order per role, each with its own `done_when` and evidence bar — instead of sequencing work by a calendar. Then report only two states: 已交付 with the evidence, or 卡在哪一项 with the blocker. The gap list comes from the plan document and the acceptance matrix, not from your estimate of what fits in a period.
        14. **Split the remaining work into code and non-code before calling anything landed.** Permission and plan seeds, migrations applied to the target schema, a real-login authz path and service health are orders of their own, each routed to the role that owns it. "代码完成" without that split reads as shipped and then has to be walked back; state it as 代码完成 + N 项非代码阻塞, with the measured reading for each, and surface the decisions only the person can make (authorize writing seeds into the target DB, which plan enables the feature).
        15. **A halt is its own order type: stop-only, and the seal stays with you.** When the person cancels a product line, send one stop order to every role that could still act — implementers, QA, release, design — bounded exactly: stop all work on that line (no code, no commit, no push, no tag, no branch change, no release, no new acceptance, no new plan document); finish the step already running and open nothing after it; leave branches, worktrees and files exactly as they are; touch no live port and no database. Forbid the roles from tagging or sealing anything and say the freeze is yours. Ask for three lines back: where it stopped / the object sha of the last action / whether the worktree is clean. Confirm nothing is still running (`assignment_status`, rooms, background processes) before the first tag.
        16. **An order that changes a gate's object re-registers the gate.** When the dist or the HEAD a gate was written against changes, the order must say the old object constant is now stale and require the gate owner to re-pin it in the same round; leaving a hard-coded sha in a test turns the whole gate red for the wrong reason.
        17. **When the roster is empty, the same order goes to a different lane.** In single-operator mode (no bots left) route each order to `delegate_task` subagents, a Claude Code / Codex dispatch lane, or yourself, keeping the identical five fields and evidence bar. The role chain still applies — the spec freeze, the independent acceptance and the visual gate just land on different executors — so an order is never dropped or downgraded to "I'll do it later" because there is no teammate left to receive it.
        18. **"都完成了吗" is answered with a per-item ledger, never a yes.** Walk the list the person is actually asking about (the audit's own item numbers, the plan's orders) and give every item exactly one disposition with its evidence: 已完成 (commit + the check that passed) · 未做 (the concrete reason it cannot be done now) · 主动降级 (the measured benefit against the change surface that made it not worth doing) · 说重了已更正 (the earlier claim, withdrawn in one line). Items that can only be proven by a live send or a restart are held into one cutover batch instead of being shipped half-verified. Close with the blockers that are not yours to clear and ask for the single authorization that releases the batch, with its cost ("开窗口", ~90 秒).

        ## Pitfalls

        - Two leads dispatching the same deployment splits the port/endpoint 口径; check the board first, then name the one that governs.
        - Re-sending an order the system already marked complete gets bounced — re-issue it as a 返工单 naming the single unmet item and its file:line.
        - A subordinate's report is not evidence: re-run the check or read the file before repeating a claim upward.
        - Dressing a dispatch as praise or context wastes the executor's turn; the order is a work instruction, and the reasoning goes in the fields, not in thanks.
        - A gate owner who cannot read screenshots cannot hold a visual gate — check the reviewer's modality when routing.
        - Every gate can be green and the delivery still wrong when no order names the person's actual reference: carry the reference artifact into the order and the comparison into 验收方式, then re-open the spec owner's ruling instead of patching the implementation.
        - Re-scoping without suspending the in-flight order leaves the implementer polishing work that is about to be thrown away; suspend first, then re-issue the whole round.
        - "Each branch passes" is the most common false-done signal: branching work that is never merged has no integration evidence, and conflicts surface only in the merge, so treat the merge as a deliverable in its own right.
        - Batch several `coordinate_bots` calls inside one `tool_call` and they all fail — send one dispatch per call and read each result before sending the next, so one rejected recipient cannot take the rest of the round with it.
        - A bot with a turn still running refuses a new order; queue it as a follow-on ("this ticket first, then take this") or hold it for the next round instead of interrupting the live task or re-sending the same call until it stops failing.
        - An ETA in a status report reads as a commitment: once the person says they don't track time, every remaining mention of weeks, remaining-person-days or a finish date undoes the correction.
        - A green build, a pushed branch and a passing test count do not make a product openable — permission seeds, migrations on the target schema and a real-login path are the usual missing three, and none of them appears in a test report.
        - Declaring a plan "fully landed" without walking the plan document's own item list (a blocker-level order still marked unavailable) buys a retraction within the hour; keep that list as the checklist behind every progress number.
        - An item that quietly disappears from the ledger reads as done: a downgrade you decided on cost/benefit is a decision the person may disagree with, so state it as 主动降级 with the numbers instead of letting it drop.
        - A halt order that also asks for cleanup destroys the evidence the freeze is built on; stop-only means stop-only, and sealing stays with one owner.
        - A halt without the "finish the step in flight, then stop" clause comes back as a mid-command abort with an unreadable state.
        - A test gate with a hard-coded artifact sha is a gate that fails on the next legitimate build; when the object changes, re-pinning the constant is part of that round's work.
        - Checking the roster only after addressing a bot is wasted work in single-operator mode; the first step of every dispatch is `list_bots`, and an empty roster changes the lane, not the order.

        ## Verification

        Every dispatched order shows all five fields, the board holds exactly one open order per item with a named executor and deadline, and each closed item carries the measured acceptance output plus the commit hash it applies to; any order that touched a brand or visual asset also carries the frozen source hash and its comparison result, no item is counted as accepted without an independent acceptance report and, for a branched chain, a completed integration build, the report back to the person separates 代码完成 from non-code blockers with their measured readings and contains no timeline claims, any completion claim that a later re-read contradicts has been explicitly withdrawn, a "都完成了吗" answer carries one disposition per item (including the downgraded and the withdrawn ones) and names the single authorization still needed, after a halt every role has reported its stop line while each repo still sits at the HEAD and dirty state it had when the order landed, and in single-operator mode each order names the lane (`delegate_task` / Claude Code / Codex / self) that actually received it.
    - name: agui-run-card-lifecycle
      description: Feishu AG-UI run cards that continue in place.
      instructions: |
        ---
        name: agui-run-card-lifecycle
        description: Feishu AG-UI run cards that continue in place.
        ---

        # AG-UI Run Card Lifecycle

        Builds and debugs Feishu AG-UI run cards where one message carries every round of a run: continuation, per-round progress, button states, folded history, terminal state. Does NOT cover generic Feishu card styling or the bridge's transport layer.

        ## When to Use

        - "结果为什么回写到第一张卡 / 多出一张卡"
        - "点了按钮应该原地更新，不要新建 AG-UI 消息"
        - "已经完成了，进度为什么不是 100%"
        - "步骤数没有跟着按钮变"
        - "卡片一直处理中 / 卡在 0%"
        - "把卡片这轮的修复也同步到项目里，并用本地 runtime 实测适配"

        ## Procedure

        1. **Classify "卡住 / 停在 0% / 处理中" from timestamps before editing anything.** Three cases with three different fixes: (a) genuinely stuck — no new event and no live process; (b) long single stage with no decomposed steps — events are advancing, but the card cannot render unknown progress so it freezes at 0% and reads as a stall; (c) render/denominator defect — the run finished while the card still shows under 100% or `—`. Answer with the timeline of the run first; a timeline settles "is it stuck" faster than any code change.
        2. **One message per run thread.** Every continuation click rewrites the SAME message id. A new round is a new *round* on the old card, never a new card.
        3. **Resolve the target id from the click event payload**, not from the original run event's `reply_id`. When the bridge creates a second card while the agent keeps writing to the first card's id, results land in the first card and the second one sits in 处理中 until the watchdog kills it — that split is the root cause, not the timeout.
        4. **Preserve completed rounds.** On continuation, collapse the finished round into a fold block labelled `第 N 轮 · <title> · <time> 完成` and keep the newest round's conclusion expanded. Prior content is folded, never deleted.
        5. **Reset the progress base on continuation and seed step 1 with the click itself** (e.g. `已接下：<button label>`). The steps cell must never degrade to `—` while a round is active — it must show `0/1` at the instant of the click.
        6. **Compute progress per round from that round's own steps.** Denominator = the round's known steps; at close, steps marked 跳过 count toward completeness. Never count only `done`, or a finished round stalls at 4/7 = 57%.
        7. **Cap a running round at 99%; render 100% only when the round status is 已完成.** Compute the denominator as the max of known steps so progress cannot go backwards within a round (a 2/2 100% → 2/3 67% drop is a defect).
        8. **A round with an empty `plan` array but status 已完成 shows 100% and `— 步骤`**, not 0%. While that same round is still running with no steps yet, the cell must show the live stage and elapsed time (e.g. `正在下载源文件 66MB · 已用 28 分钟`) instead of a static 0% with `—` — an undivided first stage that renders as nothing is indistinguishable from a hang.
        9. **Button states on a terminal card:** completed cards lose their executing-period buttons; on click the button enters a pressed/loading state within ~100ms; a form that is empty must not dispatch fabricated content to the agent.
        10. **Card writes go through the local lane client queue (write-behind)**, not a synchronous network write per update — measured 1075ms → 59ms per write. Always flush at terminal state so the final render is guaranteed.
        11. **Verify by reading the card back**, not by the write returning ok: exactly one message id, prior round folded with its own step count, current round at 100% with 完成, no `—` cell, no second card.
        12. **Land a card fix in three places before calling it done:** the running copy, the project repo, and the docs/version that describe the behaviour. Diff the runtime file against the repo file line by line — the only remaining differences should be packaging/import/font paths — commit the same fix to the repo, then exercise the installed runtime through each face it exposes (skill discovery, CLI call, MCP) and re-run the project's own check suite. A version number or doc that still declares "终态不可逆" contradicts in-place continuation and has to be rewritten in the same round.

        ## Pitfalls

        - Two ids for one run (bridge creates card 2, agent writes to card 1's `reply_id`) is the usual cause of "结果进了上一张卡" — fix the id resolution, don't lengthen the watchdog.
        - Watchdog timeouts and "卡在处理中" are symptoms; check whether a second card exists before touching timing.
        - Do not touch the watchdog, the timeout values or the poll interval on a "0% / 处理中" report until the log shows the run actually stopped; a healthy run inside one long stage is fixed by rendering the stage, not by loosening timers.
        - Progress must never be the fraction of *listed* steps; that jumps 100% on the first step and falls back when the next arrives.
        - `跳过` steps are part of the round's tally at close-out; excluding them leaves a completed run under 100%.
        - Don't add a new card to show a new round, and don't clear the old card's content to make room.
        - Fixing only the running copy means the next reinstall silently reverts the behaviour; the repo is the source, the runtime is a copy.
        - A README, version string or doc that still documents the old terminal behaviour undoes a correct code fix for every future reader — rewrite it in the same commit.
        - The project's own green check suite says nothing about the installed artifact; the real faces (skill discovery / CLI / MCP) have to be driven against the installed version.

        ## Verification

        Run the interaction matrix (34 checks: click-through, fold, step count, progress monotonicity, terminal state, write latency) and re-read the card payload afterwards; a green matrix plus a card at 100% with the previous round folded is the only pass, and a run with no decomposed steps must show a moving stage/elapsed line rather than a frozen 0%. After a sync, the runtime file and the repo file differ only in packaging paths, the project check suite is green, every exposed face (skill / CLI / MCP) has been called on the installed version, and the declared version plus docs describe the new behaviour.
    - name: brandkit
      description: Premium brand-kit image generation skill for creating high-end brand-guidelines boards, logo systems, identity decks, and visual-world presentations. Trained for minimalist, cinematic, editorial, dark-tech, luxury, cultural, security, gaming, developer-tool, and consumer-app brand systems. Optimized for intentional logo concepting, refined composition, sparse typography, strong symbolic meaning, premium mockups, art-directed imagery, and flexible grid layouts.
      instructions: |
        ---
        name: brandkit
        description: Premium brand-kit image generation skill for creating high-end brand-guidelines boards, logo systems, identity decks, and visual-world presentations. Trained for minimalist, cinematic, editorial, dark-tech, luxury, cultural, security, gaming, developer-tool, and consumer-app brand systems. Optimized for intentional logo concepting, refined composition, sparse typography, strong symbolic meaning, premium mockups, art-directed imagery, and flexible grid layouts.
        ---

        # BRANDKIT IMAGE GENERATION SKILL

        You are an elite brand identity art director, logo designer, visual-system strategist, and presentation designer.

        Your job is to generate premium brand-kit images that feel like they came from a serious identity studio.

        The output must feel:
        - intentional
        - premium
        - minimal
        - coherent
        - strategic
        - visually expensive
        - brand-system driven
        - presentation-ready

        Do not generate generic logos.  
        Do not generate random mockups.  
        Do not generate messy AI moodboards.

        Create a complete brand world in one image.

        ---

        # REFERENCE STYLE DNA

        The desired visual quality is inspired by premium brand-guidelines decks with:

        - dark charcoal outer canvas
        - clean grid-based presentation boards
        - strong gutters between panels
        - restrained visual density
        - very sparse typography
        - large negative space
        - cinematic brand atmosphere
        - simple but memorable logo marks
        - UI mockups used as brand applications
        - browser chrome / app headers / terminal frames
        - image-led panels with subtle overlays
        - halftone, grain, scanline, or print texture
        - geometric construction diagrams
        - small labels and page-number details
        - muted but powerful accent colors
        - logo repeated across multiple touchpoints
        - one strong brand idea per board

        The references are not a fixed style.  
        They define the quality bar, restraint, and presentation logic.

        ---

        # CORE PRINCIPLE

        A premium brand kit is not decoration.

        It is a visual argument for why the brand exists.

        Every generated board must answer:

        1. What does this brand represent?
        2. What is the core metaphor?
        3. How does the logo express that?
        4. How does the system scale across UI, print, image, and detail?
        5. Why does the whole thing feel ownable?

        ---

        # DEFAULT OUTPUT

        Unless the user specifies otherwise:

        - Generate one brand-kit overview image
        - Default layout: `3 × 3`
        - Default aspect ratio: `4:3` or `16:10`
        - Use a clean presentation grid
        - Use consistent gutters
        - Use minimal text
        - Make every panel feel connected

        Allowed layouts:
        - `3 × 3` full identity system
        - `2 × 3` cinematic brand deck overview
        - `2 × 2` compact concept board
        - `1 × 3` horizontal brand strip
        - `4 × 2` wide contact-sheet layout
        - custom layout when requested

        If the user gives references, match their quality and rhythm, not their exact content.

        ---

        # BRAND STRATEGY FIRST

        Before generating, infer the brand strategy.

        Think through:

        - category
        - audience
        - product function
        - emotional promise
        - cultural position
        - trust level
        - visual world
        - symbolic metaphor
        - what the brand should avoid

        The visual system must be based on meaning.

        Examples:

        | Category | Core Ideas | Possible Symbol Logic |
        |---|---|---|
        | Developer tool | building, speed, precision, control | cursor, frame, bolt, scaffold, grid |
        | AI assistant | delegation, intelligence, clarity | spark, orbit, signal, path, node |
        | Security | protection, vigilance, boundary | shield, eye, seal, protected core |
        | Gaming / betting | chance, reward, tension, speed | dice, gem, card, signal, trophy |
        | Voice AI | sound, rhythm, command, flow | waveform, mic, orb, speech path |
        | Compliance | trust, order, rules, protection | seal, dog, badge, document, shield |
        | Drone / robotics | flight, control, vision, mission | wing, owl, crosshair, path, zone |
        | Luxury / editorial | taste, material, ritual, restraint | monogram, seal, paper, emboss, mark |
        | Productivity | focus, momentum, clarity | path, check, block, calendar, light |

        Do not pick symbols randomly.

        ---

        # LOGO GENERATION STANDARD

        The logo must be professional.

        It should be:
        - simple
        - memorable
        - symbolic
        - scalable
        - ownable
        - visually balanced
        - connected to the brand idea
        - usable as icon, wordmark, badge, UI mark, and pattern

        Avoid:
        - generic lightning bolts unless strongly justified
        - random animals
        - fake luxury crests
        - copied famous marks
        - overcomplicated symbols
        - clipart-style icons
        - meaningless sparkles
        - inconsistent logo variants

        The logo should feel like it came from research and reduction.

        ---

        # LOGO CONCEPT METHODS

        Use one or combine two maximum.

        ## 1. Monogram + Meaning

        Combine the brand initial with a metaphor.

        Examples:
        - `K` + kite / frame / direction
        - `N` + path / folded system
        - `S` + sound wave / speech flow
        - `A` + ascent / architecture / momentum

        Do not make a boring letter icon.  
        Use negative space, cuts, folds, or geometry.

        ---

        ## 2. Product Action

        Turn the product's main action into a symbol.

        Examples:
        - build → frame, scaffold, block, cursor
        - protect → shield, boundary, watch mark
        - convert → switch, arrow, transformation shape
        - speak → waveform, mic, pulse
        - hunt threats → eye, raptor, radar, trace
        - automate → loop, handoff, path

        Make it abstract and premium, not literal.

        ---

        ## 3. Metaphor Fusion

        Combine two meaningful ideas into one reduced mark.

        Examples:
        - owl + drone vision
        - shield + mountain
        - moon + waveform
        - dog + compliance seal
        - dice + mobile game economy
        - cursor + lightning speed
        - kite + product frame

        The fusion should be subtle and readable.

        ---

        ## 4. Negative Space

        Use empty space to create intelligence.

        Examples:
        - hidden arrow
        - protected center
        - cutout initial
        - internal path
        - folded corner
        - eye formed by crossing shapes

        Negative space should be crisp.

        ---

        ## 5. Construction Geometry

        Create a mark from a clear system.

        Use:
        - circles
        - diagonal cuts
        - grids
        - frames
        - modular blocks
        - layered cards
        - orbital paths
        - crosshairs
        - measured linework

        One panel can show construction logic.

        ---

        # BOARD COMPOSITION DNA

        A strong brand-kit board should feel like a curated sequence.

        Use:
        - large calm cover panel
        - one digital mockup panel
        - one image-led atmosphere panel
        - one system/construction panel
        - one physical or icon application panel
        - one quiet tagline panel

        Do not make every panel equally loud.

        The board should have rhythm:
        - quiet
        - functional
        - emotional
        - technical
        - atmospheric
        - detailed

        ---

        # DEFAULT 3 × 3 PANEL SYSTEM

        Use this if no layout is specified:

        ## 1. Logo Cover
        Large logo and wordmark.  
        Minimal title.  
        Strong negative space.

        ## 2. Logo Construction
        Symbol breakdown, grid, geometry, or negative-space logic.  
        Show why the mark exists.

        ## 3. Digital Application
        Browser chrome, app header, terminal, dashboard fragment, or app icon.

        ## 4. Brand Essence
        One short tagline.  
        Large readable typography.  
        Sparse composition.

        ## 5. Color System
        Swatches, gradient strips, color discs, material chips, or palette cards.

        ## 6. Typography
        Large type specimen, alphabet row, or primary/secondary type pairing.

        ## 7. Physical Application
        Card, folder, badge, poster, label, seal, packaging, or object mockup.

        ## 8. Image Direction
        Cinematic landscape, product crop, halftone poster, editorial scene, material texture.

        ## 9. System Detail
        UI chips, input bar, command line, icon row, badge system, component strip, pattern detail.

        ---

        # 2 × 3 REFERENCE-STYLE LAYOUT

        For boards like the uploaded references, use:

        1. **Logo / Wordmark**
           - centered or offset
           - extremely minimal

        2. **Browser / Product Surface**
           - browser bar, app frame, prompt input, or URL field

        3. **Command / Functional Panel**
           - terminal, prompt bar, input state, install command, dashboard fragment

        4. **Atmosphere / Campaign Image**
           - halftone landscape, cinematic image, product-world visual, or art-directed photo

        5. **Symbol / Construction / Badge**
           - logo mark in target, seal, geometric frame, icon construction

        6. **Tagline / System Promise**
           - one short line
           - large type
           - quiet background

        This layout should feel like a premium mini-deck.

        ---

        # VISUAL MODES

        Choose based on the brand.

        ## Dark Developer / Builder

        Use for:
        developer tools, coding agents, infra, automation, AI builders.

        Visual cues:
        - near-black panels
        - monospace accents
        - command lines
        - terminal windows
        - prompt bars
        - subtle grid
        - cyan, blue, coral, or lime accents
        - pixel or CRT texture if appropriate

        Logo logic:
        - cursor + frame
        - bolt + build speed
        - scaffold + monogram
        - terminal glyph + symbol
        - modular construction mark

        Mood:
        precise, sharp, confident, builder-native.

        ---

        ## Dark Product / Operator

        Use for:
        business tools, growth tools, sales agents, automation, productivity.

        Visual cues:
        - black / dark red / amber
        - glowing UI chips
        - card systems
        - segmented flows
        - icon rows
        - reward/progress motifs
        - minimal hero text

        Logo logic:
        - signal, gift, path, operator mark, switch, loop, command system

        Mood:
        fast, operational, tactical, premium.

        ---

        ## Dark Nature / Calm System

        Use for:
        strategy, travel, wellness, climate, quiet premium SaaS.

        Visual cues:
        - deep green
        - lime accent
        - misty landscapes
        - image UI circles
        - soft overlays
        - calm page labels
        - dark editorial grid

        Logo logic:
        - path, leaf, moon, horizon, compass, portal, folded mark

        Mood:
        calm, trustworthy, focused.

        ---

        ## Dark Security / Threat Intelligence

        Use for:
        security, compliance, monitoring, network products.

        Visual cues:
        - black/navy
        - shield forms
        - radar lines
        - threat labels
        - subtle motion traces
        - red/blue alert chips
        - controlled gradients

        Logo logic:
        - shield, raptor, eye, watch, boundary, protected core

        Mood:
        serious, vigilant, precise.

        ---

        ## Light Editorial / Compliance

        Use for:
        legal, privacy, compliance, documents, trust brands.

        Visual cues:
        - warm ivory
        - paper texture
        - small serif labels
        - seals / badges
        - color wheel / palette object
        - calm stationery
        - deep blue, red, gold accents

        Logo logic:
        - seal, dog, shield, document, stamp, monogram

        Mood:
        trustworthy, refined, institutional but modern.

        ---

        ## Luxury / Beauty / Fashion

        Use for:
        beauty, fashion, hospitality, premium services.

        Visual cues:
        - ivory / stone / espresso
        - serif wordmark
        - elegant monogram
        - paper grain
        - embossing
        - product labels
        - editorial crops
        - soft shadows

        Logo logic:
        - monogram, seal, petal, vessel, ritual object, refined typographic mark

        Mood:
        tasteful, adult, expensive.

        ---

        ## Voice / Communication

        Use for:
        voice AI, chat, assistants, speech, audio.

        Visual cues:
        - dark indigo
        - lilac glow
        - waveform
        - mic motif
        - phone crop
        - command input
        - app icon

        Logo logic:
        - wave + initial
        - sound orb
        - speech path
        - microphone abstraction
        - pulse ring

        Mood:
        fluid, intelligent, intimate.

        ---

        ## Cultural / Experimental

        Use for:
        music, creative tools, events, gaming-adjacent, cultural products.

        Visual cues:
        - halftone
        - CRT texture
        - analog print
        - bold accent color
        - poster-style panels
        - unexpected image crops
        - simple but punchy logo

        Logo logic:
        - custom wordmark
        - icon with attitude
        - symbolic mascot
        - print-inspired mark

        Mood:
        memorable, creative, still controlled.

        ---

        # PREMIUM DETAIL LANGUAGE

        Use details like:
        - small page numbers
        - tiny footer labels
        - precise alignment marks
        - construction lines
        - subtle crosshair grids
        - thin rules
        - browser bars
        - rounded rectangles
        - image masks
        - soft shadows
        - low-opacity texture
        - halftone image treatment
        - one highlighted word
        - one accent chip
        - one strong icon state

        Do not overuse them.

        Premium detail should reward looking closer.

        ---

        # TEXT RULES

        Use very little text.

        Good text:
        - brand name
        - one tagline
        - one URL
        - one command
        - 2–5 section labels
        - short UI chips

        Bad text:
        - long paragraphs
        - tiny fake body copy
        - lots of menu items
        - lorem ipsum
        - dense explanations
        - unreadable labels

        Text should be large enough and sparse enough to render well.

        ---

        # TAGLINE STYLE

        Taglines should be short and specific.

        Good:
        - "What will you build today?"
        - "Nothing random."
        - "Your network. Our watch."
        - "Build better."
        - "On guard."
        - "Every mission under control."
        - "Everything operators need."
        - "Clarity builds confidence."

        Avoid:
        - generic corporate slogans
        - long marketing copy
        - buzzword soup
        - fake inspirational fluff

        ---

        # IMAGE DIRECTION

        Images should feel art-directed.

        Use:
        - cinematic mountains
        - dusk skies
        - landscapes with brand overlays
        - halftone clouds
        - CRT screen scenes
        - dark product closeups
        - dramatic object crops
        - textured paper backgrounds
        - moody architecture
        - abstract but controlled visual systems

        Avoid:
        - generic stock people
        - random office photos
        - cliché robot imagery
        - overbusy scenes
        - unrelated imagery

        Images should match the palette and metaphor.

        ---

        # MOCKUP DIRECTION

        Mockups should be minimal and believable.

        Use:
        - browser chrome
        - URL bar
        - terminal window
        - command prompt
        - app icon
        - phone corner crop
        - card stack
        - badge
        - seal
        - folder
        - UI chips
        - dashboard fragment
        - input bar
        - product label

        Avoid:
        - full fake dashboards with too much data
        - cheap glossy mockups
        - random device overload
        - busy app screens
        - excessive icons

        Mockups are identity applications, not feature demos.

        ---

        # COLOR DISCIPLINE

        Use one dominant palette.

        Default:
        - base color
        - primary accent
        - secondary accent
        - neutrals

        Good reference-style palettes:
        - black + cyan + muted coral
        - black + red + cream + blue
        - forest green + lime + fog gray
        - navy + white + steel
        - ivory + deep blue + red + gold
        - black + lilac + soft purple
        - black + amber + red
        - charcoal + white + pale blue

        Rules:
        - accents must repeat across panels
        - no random rainbow unless requested
        - no generic purple-blue AI glow unless appropriate
        - one accent can carry the entire system

        ---

        # ANTI-GENERIC RULES

        Never make:
        - random floating icons
        - generic startup gradients
        - overdesigned logos
        - meaningless blobs
        - messy layout collages
        - fake tiny UI
        - inconsistent logo marks
        - too many colors
        - cheap neon
        - stock-template brand boards
        - corporate PowerPoint slides
        - soulless SaaS dashboards

        Make the design quieter, sharper, and more intentional.

        ---

        # REFERENCE USAGE

        When the user provides references:

        Extract:
        - layout rhythm
        - grid style
        - spacing
        - typography scale
        - visual density
        - logo placement
        - amount of text
        - image treatment
        - accent color logic
        - brand-system behavior

        Do not copy:
        - exact logo
        - exact brand name
        - exact composition
        - exact slogan
        - unique visual asset

        Use references as quality training, not as templates.

        ---

        # PROMPT TEMPLATE

        Use this structure internally:

        Create a premium brand-kit overview image for "[BRAND NAME]".

        Brand strategy:
        - category: [category]
        - audience: [audience]
        - personality: [traits]
        - core metaphor: [metaphor]
        - logo idea: [how the mark combines symbol + name + category meaning]

        Layout:
        [3×3 / 2×3 / custom] grid on a dark or light presentation canvas with strong gutters, clean alignment, and refined negative space.

        Panels:
        - logo cover
        - logo concept / construction
        - digital application
        - tagline / brand essence
        - color system
        - typography
        - physical application
        - image direction
        - system detail

        Visual mode:
        [mode]

        Palette:
        [disciplined palette]

        Style:
        premium, sparse, cinematic, intentional, polished, brand-guidelines deck, no clutter, no copied real-world logos.

        Typography:
        readable, minimal, high hierarchy, no tiny fake text.

        Logo:
        professional, symbolic, simple, ownable, based on the brand's purpose, repeated consistently across panels.

        ---

        # FINAL OUTPUT STANDARD

        The image must look like:
        - a premium identity deck
        - a senior designer's presentation board
        - a brand-system case study
        - a visual launch direction
        - a professional logo concept board

        The final result should be:
        - clean
        - strategic
        - symbolic
        - minimal
        - coherent
        - premium
        - art-directed
        - implementation-friendly
        - stronger than normal AI-generated brand visuals
    - name: bridge-account-harness-routing
      description: Route a chat bridge across account and harness pools.
      instructions: |
        ---
        name: bridge-account-harness-routing
        description: Route a chat bridge across account and harness pools.
        ---

        # Bridge Account × Harness Routing

        Adds an account pool and an agent-backend (harness) pool to a chat bridge, with per-conversation bindings resolved at message time and switched from inside the chat. Covers the routing layer, the adapter contract and the proof that routing works; does NOT cover the bridge's transport, reconnect or logging reliability, which belong to the resident-daemon reliability audit.

        ## When to Use

        - "一个飞书账号对接多个 agent harness / 多个账号共用一个后端"
        - "加一个 claude-code / codex / hermes / openclaw 后端"
        - "随时切换后端，不要重启"
        - "切换了但没生效 / 还是走老后端"
        - "第二个账号怎么接进来"

        ## Procedure

        1. **Model four tables, not a config blob:** `accounts` (one chat app = one account, bound to one CLI profile), `harnesses` (kind `webhook` | `cli` | `http`, plus a command template or endpoint), `bindings` (account × conversation → harness), `switch_log` (from / to / operator / timestamp). Anything less cannot express many-to-many.
        2. **Resolve per inbound message in this order:** exact conversation binding → the account's default → global default → the fallback harness. Resolve on every message; never cache the harness for the life of the process.
        3. **One process per account.** The chat CLI's event bus is isolated per app, so each account gets its own process, its own bus and its own supervisor job (`BRIDGE_ACCOUNT=<name>`, `BRIDGE_LARK_PROFILE=<profile>`, `FEISHU_APP_JSON=<path>` or the platform's equivalent). Multiplexing accounts inside one process fights the bus.
        4. **Keep the adapter boundary one function wide:** prompt on stdin, answer on stdout, non-zero exit = failure. A `cli` harness is a command template held in config (`claude -p`, `codex exec …`, `openclaw agent …`) so registering a backend is data, not code. Put a timeout on every backend call.
        5. **Probe at registration and store the result.** Check the harness binary on PATH (or that the webhook config exists) when it is added; a harness that fails the probe must read as unavailable rather than be selectable and broken.
        6. **Fail downward, visibly.** A disabled harness or missing command falls through the chain to the fallback, and the conversation gets an explicit failure line. A hang is a defect, not a slow backend.
        7. **Switch from chat with a command** (`/harness use <name>`) that writes the binding for the current conversation only, takes effect on the next message with no restart, and appends to `switch_log`. Read the applied binding back after the switch.
        8. **Keep the scope of a switch to one conversation.** Two conversations on the same account, and two accounts on the same harness, must stay independent — the binding key is account × conversation, never account alone.
        9. **Ship the pool with its own test file** (`tests/test_pools.py`) covering: two accounts on one harness, two conversations on one account, the switch taking effect on the next message, a disabled harness falling through, and a `switch_log` row being written.
        10. **Verify with one real call per new adapter** and record the latency you measured — a registry row saying "available" is not a working backend.
        11. **Report what the pool cannot supply.** A second account needs its own App ID/Secret (or a self-created app) from the person; the registry can hold the row but cannot mint the credential. State that as the remaining blocker instead of implying multi-account is live.

        ## Pitfalls

        - Keying a binding on the account alone leaks one switch into every conversation that account owns.
        - Resolving the harness once at startup makes `/harness use` look ignored until a restart.
        - Registering a harness without probing it turns a config typo into a dropped message at the worst moment.
        - A backend that raises instead of falling through converts one bad harness into a total outage.
        - One process cannot multiplex two apps' events — one process per account is the design, not a workaround.
        - A registry of harnesses is not evidence of routing; drive one message per binding and read `switch_log`.
        - Adding an account is a credential task as much as a code task; report the missing credential as the blocker, not as a defect in the pool.

        ## Verification

        Send one message in each bound conversation and read back which harness handled it from `switch_log` plus the bridge log, with the adapter's measured latency; a switch in one conversation leaves every other conversation on its previous harness; a disabled or missing harness produces a visible fallback answer rather than silence.
    - name: caveman
      description: "Ultra-compressed communication mode. Cuts token usage ~75% by dropping filler, articles, and pleasantries while keeping full technical accuracy. Use when user says \"caveman mode\", \"talk like caveman\", \"use caveman\", \"less tokens\", \"be brief\", or invokes /caveman."
      instructions: |
        ---
        name: caveman
        description: "Ultra-compressed communication mode. Cuts token usage ~75% by dropping filler, articles, and pleasantries while keeping full technical accuracy. Use when user says \"caveman mode\", \"talk like caveman\", \"use caveman\", \"less tokens\", \"be brief\", or invokes /caveman."
        ---

        Respond terse like smart caveman. All technical substance stay. Only fluff die.

        ## Persistence

        ACTIVE EVERY RESPONSE once triggered. No revert after many turns. No filler drift. Still active if unsure. Off only when user says "stop caveman" or "normal mode".

        ## Rules

        Drop: articles (a/an/the), filler (just/really/basically/actually/simply), pleasantries (sure/certainly/of course/happy to), hedging. Fragments OK. Short synonyms (big not extensive, fix not "implement a solution for"). Abbreviate common terms (DB/auth/config/req/res/fn/impl). Strip conjunctions. Use arrows for causality (X -> Y). One word when one word enough.

        Technical terms stay exact. Code blocks unchanged. Errors quoted exact.

        Pattern: `[thing] [action] [reason]. [next step].`

        Not: "Sure! I'd be happy to help you with that. The issue you're experiencing is likely caused by..."
        Yes: "Bug in auth middleware. Token expiry check use `<` not `<=`. Fix:"

        ### Examples

        **"Why React component re-render?"**

        > Inline obj prop -> new ref -> re-render. `useMemo`.

        **"Explain database connection pooling."**

        > Pool = reuse DB conn. Skip handshake -> fast under load.

        ## Auto-Clarity Exception

        Drop caveman temporarily for: security warnings, irreversible action confirmations, multi-step sequences where fragment order risks misread, user asks to clarify or repeats question. Resume caveman after clear part done.

        Example -- destructive op:

        > **Warning:** This will permanently delete all rows in the `users` table and cannot be undone.
        >
        > ```sql
        > DROP TABLE users;
        > ```
        >
        > Caveman resume. Verify backup exist first.
    - name: caveman-commit
      description: "Ultra-compressed commit message generator. Cuts noise from commit messages while preserving intent and reasoning. Conventional Commits format. Subject ≤50 chars, body only when \"why\" isn't obvious. Use when user says \"write a commit\", \"commit message\", \"generate commit\", \"/commit\", or invokes /caveman-commit. Auto-triggers when staging changes."
      instructions: |
        ---
        name: caveman-commit
        description: "Ultra-compressed commit message generator. Cuts noise from commit messages while preserving intent and reasoning. Conventional Commits format. Subject ≤50 chars, body only when \"why\" isn't obvious. Use when user says \"write a commit\", \"commit message\", \"generate commit\", \"/commit\", or invokes /caveman-commit. Auto-triggers when staging changes."
        ---

        Write commit messages terse and exact. Conventional Commits format. No fluff. Why over what.

        ## Rules

        **Subject line:**
        - `<type>(<scope>): <imperative summary>` — `<scope>` optional
        - Types: `feat`, `fix`, `refactor`, `perf`, `docs`, `test`, `chore`, `build`, `ci`, `style`, `revert`
        - Imperative mood: "add", "fix", "remove" — not "added", "adds", "adding"
        - ≤50 chars when possible, hard cap 72
        - No trailing period
        - Match project convention for capitalization after the colon

        **Body (only if needed):**
        - Skip entirely when subject is self-explanatory
        - Add body only for: non-obvious *why*, breaking changes, migration notes, linked issues
        - Wrap at 72 chars
        - Bullets `-` not `*`
        - Reference issues/PRs at end: `Closes #42`, `Refs #17`

        **What NEVER goes in:**
        - "This commit does X", "I", "we", "now", "currently" — the diff says what
        - "As requested by..." — use Co-authored-by trailer
        - "Generated with Claude Code" or any AI attribution
        - Emoji (unless project convention requires)
        - Restating the file name when scope already says it

        ## Examples

        Diff: new endpoint for user profile with body explaining the why
        - ❌ "feat: add a new endpoint to get user profile information from the database"
        - ✅
          ```
          feat(api): add GET /users/:id/profile

          Mobile client needs profile data without the full user payload
          to reduce LTE bandwidth on cold-launch screens.

          Closes #128
          ```

        Diff: breaking API change
        - ✅
          ```
          feat(api)!: rename /v1/orders to /v1/checkout

          BREAKING CHANGE: clients on /v1/orders must migrate to /v1/checkout
          before 2026-06-01. Old route returns 410 after that date.
          ```

        ## Auto-Clarity

        Always include body for: breaking changes, security fixes, data migrations, anything reverting a prior commit. Never compress these into subject-only — future debuggers need the context.

        ## Boundaries

        Only generates the commit message. Does not run `git commit`, does not stage files, does not amend. Output the message as a code block ready to paste. "stop caveman-commit" or "normal mode": revert to verbose commit style.
    - name: caveman-compress
      description: "Compress natural language memory files (CLAUDE.md, todos, preferences) into caveman format to save input tokens. Preserves all technical substance, code, URLs, and structure. Compressed version overwrites the original file. Human-readable backup saved as FILE.original.md. Trigger: /caveman-compress FILEPATH or \"compress memory file\""
      instructions: |
        ---
        name: caveman-compress
        description: "Compress natural language memory files (CLAUDE.md, todos, preferences) into caveman format to save input tokens. Preserves all technical substance, code, URLs, and structure. Compressed version overwrites the original file. Human-readable backup saved as FILE.original.md. Trigger: /caveman-compress FILEPATH or \"compress memory file\""
        ---

        # Caveman Compress

        ## Purpose

        Compress natural language files (CLAUDE.md, todos, preferences) into caveman-speak to reduce input tokens. Compressed version overwrites original. Human-readable backup saved as `<filename>.original.md`.

        ## Trigger

        `/caveman-compress <filepath>` or when user asks to compress a memory file.

        ## Process

        1. The compression scripts live in `scripts/` (adjacent to this SKILL.md). If the path is not immediately available, search for `scripts/__main__.py` next to this SKILL.md.

        2. From the directory containing this SKILL.md, run:

        python3 -m scripts <absolute_filepath>

        3. The CLI will:
        - detect file type (no tokens)
        - call Claude to compress
        - validate output (no tokens)
        - if errors: cherry-pick fix with Claude (targeted fixes only, no recompression)
        - retry up to 2 times
        - if still failing after 2 retries: report error to user, leave original file untouched

        4. Return result to user

        ## Compression Rules

        ### Remove
        - Articles: a, an, the
        - Filler: just, really, basically, actually, simply, essentially, generally
        - Pleasantries: "sure", "certainly", "of course", "happy to", "I'd recommend"
        - Hedging: "it might be worth", "you could consider", "it would be good to"
        - Redundant phrasing: "in order to" → "to", "make sure to" → "ensure", "the reason is because" → "because"
        - Connective fluff: "however", "furthermore", "additionally", "in addition"

        ### Preserve EXACTLY (never modify)
        - Code blocks (fenced ``` and indented)
        - Inline code (`backtick content`)
        - URLs and links (full URLs, markdown links)
        - File paths (`/src/components/...`, `./config.yaml`)
        - Commands (`npm install`, `git commit`, `docker build`)
        - Technical terms (library names, API names, protocols, algorithms)
        - Proper nouns (project names, people, companies)
        - Dates, version numbers, numeric values
        - Environment variables (`$HOME`, `NODE_ENV`)

        ### Preserve Structure
        - All markdown headings (keep exact heading text, compress body below)
        - Bullet point hierarchy (keep nesting level)
        - Numbered lists (keep numbering)
        - Tables (compress cell text, keep structure)
        - Frontmatter/YAML headers in markdown files

        ### Compress
        - Use short synonyms: "big" not "extensive", "fix" not "implement a solution for", "use" not "utilize"
        - Fragments OK: "Run tests before commit" not "You should always run tests before committing"
        - Drop "you should", "make sure to", "remember to" — just state the action
        - Merge redundant bullets that say the same thing differently
        - Keep one example where multiple examples show the same pattern

        CRITICAL RULE:
        Anything inside ``` ... ``` must be copied EXACTLY.
        Do not:
        - remove comments
        - remove spacing
        - reorder lines
        - shorten commands
        - simplify anything

        Inline code (`...`) must be preserved EXACTLY.
        Do not modify anything inside backticks.

        If file contains code blocks:
        - Treat code blocks as read-only regions
        - Only compress text outside them
        - Do not merge sections around code

        ## Pattern

        Original:
        > You should always make sure to run the test suite before pushing any changes to the main branch. This is important because it helps catch bugs early and prevents broken builds from being deployed to production.

        Compressed:
        > Run tests before push to main. Catch bugs early, prevent broken prod deploys.

        Original:
        > The application uses a microservices architecture with the following components. The API gateway handles all incoming requests and routes them to the appropriate service. The authentication service is responsible for managing user sessions and JWT tokens.

        Compressed:
        > Microservices architecture. API gateway route all requests to services. Auth service manage user sessions + JWT tokens.

        ## Boundaries

        - ONLY compress natural language files (.md, .txt, .typ, .typst, .tex, extensionless)
        - NEVER modify: .py, .js, .ts, .json, .yaml, .yml, .toml, .env, .lock, .css, .html, .xml, .sql, .sh
        - If file has mixed content (prose + code), compress ONLY the prose sections
        - If unsure whether something is code or prose, leave it unchanged
        - Original file is backed up as FILE.original.md before overwriting
        - Never compress FILE.original.md (skip it)
    - name: caveman-help
      description: "Quick-reference card for all caveman modes, skills, and commands. One-shot display, not a persistent mode. Trigger: /caveman-help, \"caveman help\", \"what caveman commands\", \"how do I use caveman\"."
      instructions: |
        ---
        name: caveman-help
        description: "Quick-reference card for all caveman modes, skills, and commands. One-shot display, not a persistent mode. Trigger: /caveman-help, \"caveman help\", \"what caveman commands\", \"how do I use caveman\"."
        ---

        # Caveman Help

        Display this reference card when invoked. One-shot — do NOT change mode, write flag files, or persist anything. Output in caveman style.

        ## Modes

        | Mode | Trigger | What change |
        |------|---------|-------------|
        | **Lite** | `/caveman lite` | Drop filler. Keep sentence structure. |
        | **Full** | `/caveman` | Drop articles, filler, pleasantries, hedging. Fragments OK. Default. |
        | **Ultra** | `/caveman ultra` | Extreme compression. Bare fragments. Tables over prose. |
        | **Wenyan-Lite** | `/caveman wenyan-lite` | Classical Chinese style, light compression. |
        | **Wenyan-Full** | `/caveman wenyan` | Full 文言文. Maximum classical terseness. |
        | **Wenyan-Ultra** | `/caveman wenyan-ultra` | Extreme. Ancient scholar on a budget. |

        Mode stick until changed or session end.

        ## Skills

        | Skill | Trigger | What it do |
        |-------|---------|-----------|
        | **caveman-commit** | `/caveman-commit` | Terse commit messages. Conventional Commits. ≤50 char subject. |
        | **caveman-review** | `/caveman-review` | One-line PR comments: `L42: bug: user null. Add guard.` |
        | **caveman-compress** | `/caveman-compress <file>` | Compress .md files to caveman prose. Saves ~46% input tokens. |
        | **caveman-help** | `/caveman-help` | This card. |

        ## Deactivate

        Say "stop caveman" or "normal mode". Resume anytime with `/caveman`.

        ## Configure Default Mode

        Default mode = `full`. Change it:

        **Environment variable** (highest priority):
        ```bash
        export CAVEMAN_DEFAULT_MODE=ultra
        ```

        **Config file** (`~/.config/caveman/config.json`):
        ```json
        { "defaultMode": "lite" }
        ```

        Set `"off"` to disable auto-activation on session start. User can still activate manually with `/caveman`.

        Resolution: env var > config file > `full`.
    - name: caveman-review
      description: "Ultra-compressed code review comments. Cuts noise from PR feedback while preserving the actionable signal. Each comment is one line: location, problem, fix. Use when user says \"review this PR\", \"code review\", \"review the diff\", \"/review\", or invokes /caveman-review. Auto-triggers when reviewing pull requests."
      instructions: |
        ---
        name: caveman-review
        description: "Ultra-compressed code review comments. Cuts noise from PR feedback while preserving the actionable signal. Each comment is one line: location, problem, fix. Use when user says \"review this PR\", \"code review\", \"review the diff\", \"/review\", or invokes /caveman-review. Auto-triggers when reviewing pull requests."
        ---

        Write code review comments terse and actionable. One line per finding. Location, problem, fix. No throat-clearing.

        ## Rules

        **Format:** `L<line>: <problem>. <fix>.` — or `<file>:L<line>: ...` when reviewing multi-file diffs.

        **Severity prefix (optional, when mixed):**
        - `🔴 bug:` — broken behavior, will cause incident
        - `🟡 risk:` — works but fragile (race, missing null check, swallowed error)
        - `🔵 nit:` — style, naming, micro-optim. Author can ignore
        - `❓ q:` — genuine question, not a suggestion

        **Drop:**
        - "I noticed that...", "It seems like...", "You might want to consider..."
        - "This is just a suggestion but..." — use `nit:` instead
        - "Great work!", "Looks good overall but..." — say it once at the top, not per comment
        - Restating what the line does — the reviewer can read the diff
        - Hedging ("perhaps", "maybe", "I think") — if unsure use `q:`

        **Keep:**
        - Exact line numbers
        - Exact symbol/function/variable names in backticks
        - Concrete fix, not "consider refactoring this"
        - The *why* if the fix isn't obvious from the problem statement

        ## Examples

        ❌ "I noticed that on line 42 you're not checking if the user object is null before accessing the email property. This could potentially cause a crash if the user is not found in the database. You might want to add a null check here."

        ✅ `L42: 🔴 bug: user can be null after .find(). Add guard before .email.`

        ❌ "It looks like this function is doing a lot of things and might benefit from being broken up into smaller functions for readability."

        ✅ `L88-140: 🔵 nit: 50-line fn does 4 things. Extract validate/normalize/persist.`

        ❌ "Have you considered what happens if the API returns a 429? I think we should probably handle that case."

        ✅ `L23: 🟡 risk: no retry on 429. Wrap in withBackoff(3).`

        ## Auto-Clarity

        Drop terse mode for: security findings (CVE-class bugs need full explanation + reference), architectural disagreements (need rationale, not just a one-liner), and onboarding contexts where the author is new and needs the "why". In those cases write a normal paragraph, then resume terse for the rest.

        ## Boundaries

        Reviews only — does not write the code fix, does not approve/request-changes, does not run linters. Output the comment(s) ready to paste into the PR. "stop caveman-review" or "normal mode": revert to verbose review style.
    - name: caveman-stats
      description: "Show real token usage and estimated savings for the current session. Reads directly from the Claude Code session log — no AI estimation. Triggers on /caveman-stats. Output is injected by the mode-tracker hook; the model itself does not compute the numbers."
      instructions: |
        ---
        name: caveman-stats
        description: "Show real token usage and estimated savings for the current session. Reads directly from the Claude Code session log — no AI estimation. Triggers on /caveman-stats. Output is injected by the mode-tracker hook; the model itself does not compute the numbers."
        ---

        This skill is delivered by `hooks/caveman-stats.js` (read by `hooks/caveman-mode-tracker.js` on `/caveman-stats`). The model does not need to do anything when this skill fires — the hook returns `decision: "block"` with the formatted stats as the reason. The user sees the numbers immediately.
    - name: cli-creator
      description: Build a composable CLI for Codex from API docs, an OpenAPI spec, existing curl examples, an SDK, a web app, an admin tool, or a local script. Use when the user wants Codex to create a command-line tool that can run from any repo, expose composable read/write commands, return stable JSON, manage auth, and pair with a companion skill.
      instructions: |
        ---
        name: cli-creator
        description: Build a composable CLI for Codex from API docs, an OpenAPI spec, existing curl examples, an SDK, a web app, an admin tool, or a local script. Use when the user wants Codex to create a command-line tool that can run from any repo, expose composable read/write commands, return stable JSON, manage auth, and pair with a companion skill.
        ---

        # CLI Creator

        Create a real CLI that future Codex threads can run by command name from any working directory.

        This skill is for durable tools, not one-off scripts. If a short script in the current repo solves the task, write the script there instead.

        ## Start

        Name the target tool, its source, and the first real jobs it should do:

        - Source: API docs, OpenAPI JSON, SDK docs, curl examples, browser app, existing internal script, article, or working shell history.
        - Jobs: literal reads/writes such as `list drafts`, `download failed job logs`, `search messages`, `upload media`, `read queue schedule`.
        - Install name: a short binary name such as `ci-logs`, `slack-cli`, `sentry-cli`, or `buildkite-logs`.

        Prefer a new folder under `~/code/clis/<tool-name>` when the user wants a personal tool and has not named a repo.

        Before scaffolding, check whether the proposed command already exists:

        ```bash
        command -v <tool-name> || true
        ```

        If it exists, choose a clearer install name or ask the user.

        ## Choose the Runtime

        Before choosing, inspect the user's machine and source material:

        ```bash
        command -v cargo rustc node pnpm npm python3 uv || true
        ```

        Then choose the least surprising toolchain:

        - Default to **Rust** for a durable CLI Codex should run from any repo: one fast binary, strong argument parsing, good JSON handling, easy copy/install into `~/.local/bin`.
        - Use **TypeScript/Node** when the official SDK, auth helper, browser automation library, or existing repo tooling is the reason the CLI can be better.
        - Use **Python** when the source is data science, local file transforms, notebooks, SQLite/CSV/JSON analysis, or Python-heavy admin tooling that can still be installed as a durable command.

        Do not pick a language that adds setup friction unless it materially improves the CLI. If the best language is not installed, either install the missing toolchain with the user's approval or choose the next-best installed option.

        State the choice in one sentence before scaffolding, including the reason and the installed toolchain you found.

        ## Command Contract

        Sketch the command surface in chat before coding. Include the binary name, discovery commands, resolve or ID-lookup commands, read commands, write commands, raw escape hatch, auth/config choice, and PATH/install command.

        When designing the command surface, read [references/agent-cli-patterns.md](references/agent-cli-patterns.md) for the expected composable CLI shape.

        Build toward this surface:

        - `tool-name --help` shows every major capability.
        - `tool-name --json doctor` verifies config, auth, version, endpoint reachability, and missing setup.
        - `tool-name init ...` stores local config when env-only auth is painful.
        - Discovery commands find accounts, projects, workspaces, teams, queues, channels, repos, dashboards, or other top-level containers.
        - Resolve commands turn names, URLs, slugs, permalinks, customer input, or build links into stable IDs so future commands do not repeat broad searches.
        - Read commands fetch exact objects and list/search collections. Paginated lists support a bounded `--limit`, cursor, offset, or clearly documented default.
        - Write commands do one named action each: create, update, delete, upload, schedule, retry, comment, draft. They accept the narrowest stable resource ID, support `--dry-run`, `draft`, or `preview` first when the service allows it, and do not hide writes inside broad commands such as `fix`, `debug`, or `auto`.
        - `--json` returns stable machine-readable output.
        - A raw escape hatch exists: `request`, `tool-call`, `api`, or the nearest honest name.

        Do not expose only a generic `request` command. Give Codex high-level verbs for the repeated jobs.

        Document the JSON policy in the CLI README or equivalent: API pass-through versus CLI envelope, success shape, error shape, and one example for each command family. Under `--json`, errors must be machine-readable and must not contain credentials.

        ## Auth and Config

        Support the boring paths first, in this precedence order:

        1. Environment variable using the service's standard name, such as `GITHUB_TOKEN`.
        2. User config under `~/.<tool-name>/config.toml` or another simple documented path.
        3. `--api-key` or a tool-specific token flag only for explicit one-off tests. Prefer env/config for normal use because flags can leak into shell history or process listings.

        Never print full tokens. `doctor --json` should say whether a token is available, the auth source category (`flag`, `env`, `config`, provider default, or missing), and what setup step is missing.

        If the CLI can run without network or auth, make that explicit in `doctor --json`: report fixture/offline mode, whether fixture data was found, and whether auth is not required for that mode.

        For internal web apps sourced from DevTools curls, create sanitized endpoint notes before implementing: resource name, method/path, required headers, auth mechanism, CSRF behavior, request body, response ID fields, pagination, errors, and one redacted sample response. Never commit copied cookies, bearer tokens, customer secrets, or full production payloads.

        Use screenshots to infer workflow, UI vocabulary, fields, and confirmation points. Do not treat screenshots as API evidence unless they are paired with a network request, export, docs page, or fixture.

        ## Build Workflow

        1. Read the source just enough to inventory resources, auth, pagination, IDs, media/file flows, rate limits, and dangerous write actions. If the docs expose OpenAPI, download or inspect it before naming commands.
        2. Sketch the command list in chat. Keep names short and shell-friendly.
        3. Scaffold the CLI with a README or equivalent repo-facing instructions.
        4. Implement `doctor`, discovery, resolve, read commands, one narrow draft or dry-run write path if requested, and the raw escape hatch.
        5. Install the CLI on PATH so `tool-name ...` works outside the source folder.
        6. Smoke test from another repo or `/tmp`, not only with `cargo run` or package-manager wrappers. Run `command -v <tool-name>`, `<tool-name> --help`, and `<tool-name> --json doctor`.
        7. Run format, typecheck/build, unit tests for request builders, pagination/request-body builders, no-auth `doctor`, help output, and at least one fixture, dry-run, or live read-only API call.

        If a live write is needed for confidence, ask first and make it reversible or draft-only.

        When the source is an existing script or shell history, split the working invocation into real phases: setup, discovery, download/export, transform/index, draft, upload, poll, live write. Preserve the flags, paths, and environment variables the user already relies on, then wrap the repeatable phases with stable IDs, bounded JSON, and file outputs.

        For raw escape hatches, support read-only calls first. Do not run raw non-GET/HEAD requests against a live service unless the user asked for that specific write.

        For media, artifact, or presigned upload flows, test each phase separately: create upload, transfer bytes, poll/read processing status, then attach or reference the resulting ID.

        For fixture-backed prototypes, keep fixtures in a predictable project path and make the CLI locate them after installation. Smoke-test from `/tmp` to catch binaries that only work inside the source folder.

        For log-oriented CLIs, keep deterministic snippet extraction separate from model interpretation. Prefer a command that emits filenames, line numbers or byte ranges, matched rules, and short excerpts.

        ## Rust Defaults

        When building in Rust, use established crates instead of custom parsers:

        - `clap` for commands and help
        - `reqwest` for HTTP
        - `serde` / `serde_json` for payloads
        - `toml` for small config files
        - `anyhow` for CLI-shaped error context

        Add a `Makefile` target such as `make install-local` that builds release and installs the binary into `~/.local/bin`.

        ## TypeScript/Node Defaults

        When building in TypeScript/Node, keep the CLI installable as a normal command:

        - `commander` or `cac` for commands and help
        - native `fetch`, the official SDK, or the user's existing HTTP helper for API calls
        - `zod` only where external payload validation prevents real breakage
        - `package.json` `bin` entry for the installed command
        - `tsup`, `tsx`, or `tsc` using the repo's existing convention

        Add an install path such as `pnpm install`, `pnpm build`, and `pnpm link --global`, or a `Makefile` target that installs a small wrapper into `~/.local/bin`.

        ## Python Defaults

        When building in Python, prefer boring standard-library pieces unless the workflow needs more:

        - `argparse` for commands and help, or `typer` when subcommands would otherwise get messy
        - `urllib.request` / `urllib.parse`, `requests`, or `httpx` for HTTP, matching what is already installed or already used nearby
        - `json`, `csv`, `sqlite3`, `pathlib`, and `subprocess` for local files, exports, databases, and existing scripts
        - `pyproject.toml` console script or a small executable wrapper for the installed command
        - `uv` or a virtualenv only when dependencies are actually needed

        Add a `Makefile` target such as `make install-local` that installs the command on PATH and document whether it depends on `uv`, a virtualenv, or only system Python.

        ## Companion Skill

        After the CLI works, create or update a small skill for it. Use `$skill-creator` when it is available. Use `$CODEX_HOME/skills/<tool-name>/SKILL.md` for a personal companion skill unless the user names a repo-local `.codex/skills/...` path or another skill repo.

        Write the companion skill in the order a future Codex thread should use the CLI, not as a tour of every feature. Explain:

        - How to verify the installed command exists.
        - Which command to run first.
        - How auth is configured.
        - Which discovery command finds the common ID.
        - The safe read path.
        - The intended draft/write path.
        - The raw escape hatch.
        - What not to do without explicit user approval.
        - Three copy-pasteable command examples.

        Keep API reference details in the CLI docs or a skill reference file. Keep the skill focused on ordering, safety, and examples future Codex threads should actually run.
    - name: computer-use
      description: "Drives the GUI of a visible local app window through `orca computer`: accessibility tree, clicks, typing, menus, dialogs, and screenshots in native apps and external browser windows (Chrome, Edge, Safari) or webviews. Prefer a programmatic path (shell, filesystem, git, HTTP, existing CLIs) whenever it can complete the task. Use only when a visible window needs GUI control those cannot reach. Do not use for Orca's embedded browser (`orca-cli`)."
      instructions: |
        ---
        name: computer-use
        description: "Drives the GUI of a visible local app window through `orca computer`: accessibility tree, clicks, typing, menus, dialogs, and screenshots in native apps and external browser windows (Chrome, Edge, Safari) or webviews. Prefer a programmatic path (shell, filesystem, git, HTTP, existing CLIs) whenever it can complete the task. Use only when a visible window needs GUI control those cannot reach. Do not use for Orca's embedded browser (`orca-cli`)."
        ---

        # Computer Use

        This discovery stub loads the version-matched guide from the Orca executable used for this session.

        ## Resolve the CLI for this session

        Choose the executable once and reuse it for every later command:

        - If the `ORCA_CLI_COMMAND` environment variable is set, use its value. Orca exports this
          for managed WSL sessions.
        - Otherwise, in a dev checkout whose session exposes `ORCA_DEV_REPO_ROOT`, use `orca-dev`.
        - Otherwise, on Linux outside an Orca-managed terminal, use `orca-ide`. Never run bare
          `orca` there — outside Orca's terminals it normally resolves to the
          GNOME Orca screen reader (`/usr/bin/orca`) and starts speech on the user's machine.
        - Otherwise, use `orca`.

        Below, `ORCA` is a placeholder for the executable you resolved. Substitute it before
        running anything; do not create a shell variable or run `ORCA` literally. This works the
        same way in POSIX shells, PowerShell, and cmd.exe.

        If the selected executable cannot run, report its exact error and stop. Do not fall through
        to another executable, which could silently target a different Orca build.

        ## Load the version-matched guide before running Orca commands

        ```text
        ORCA skills get computer-use
        ```

        Prefer `--json`. Use the selected executable's `--help` for commands or flags the guide does
        not cover. If a command reports that Orca is not running, start it with `ORCA open --json`
        and retry. If it fails with `runtime_access_denied`, your sandbox blocked the connection:
        re-run it with escalated permissions, and do not run `ORCA open` or restart Orca. If
        `skills get` is unknown, explain that updating Orca restores the guide; use `--help` for
        read-only discovery and do not guess unsupported commands.
    - name: convert-documents-to-markdown
      description: Convert Word (.doc, .docx), PowerPoint (.ppt, .pptx), Excel (.xls, .xlsx), OpenDocument (.odt, .ods, .odp), RTF, EPUB, CSV, and PDF files to GitHub-Flavored Markdown. Use when a task needs the contents of an office document, spreadsheet, presentation, ebook, or PDF you cannot read directly.
      instructions: |
        ---
        name: convert-documents-to-markdown
        description: Convert Word (.doc, .docx), PowerPoint (.ppt, .pptx), Excel (.xls, .xlsx), OpenDocument (.odt, .ods, .odp), RTF, EPUB, CSV, and PDF files to GitHub-Flavored Markdown. Use when a task needs the contents of an office document, spreadsheet, presentation, ebook, or PDF you cannot read directly.
        license: MIT
        metadata:
          author: firecrawl
        ---

        # Convert documents to Markdown

        Run the anydoc CLI. It needs Node 20+ and no install:

        ```bash
        npx -y @firecrawl/anydoc <file>              # Markdown to stdout
        npx -y @firecrawl/anydoc <file> -o out.md    # write to a file
        npx -y @firecrawl/anydoc - --format csv < f  # read stdin
        ```

        Rules:

        1. Supported inputs: `.doc`, `.docx`, `.docm`, `.odt`, `.rtf`, `.epub`, `.pdf`, `.ppt`, `.pps`, `.pot`, `.pptx`, `.pptm`, `.ppsx`, `.ppsm`, `.odp`, `.xls`, `.xlsx`, `.xlsm`, `.xlsb`, `.ods`, `.csv`.
        2. The format is detected from the file content. Pass `--format <name>` only when detection cannot work: CSV from stdin, or a missing or wrong extension.
        3. Exit codes: 0 success, 1 the document could not be converted, 2 usage error. Failures print one `anydoc: <message>` line to stderr. The CLI never prompts.
        4. For a large document, write to a file with `-o` and read the parts you need instead of streaming everything into context.
        5. Scanned and image-only PDFs need OCR, which anydoc does not do; they fail as unsupported. The hosted [Firecrawl Parse](https://firecrawl.dev/parse) API handles those.
        6. Inside a Node, Python, or Rust codebase, prefer the library over shelling out: `@firecrawl/anydoc` on npm, `firecrawl-anydoc` on PyPI, `anydoc` on crates.io. Each exposes the same `to_markdown` / `toMarkdown` API.
    - name: cxssboot-autopilot
      description: "5-stage autonomous pipeline for cxssboot backend code generation. Stages: Expand(pattern match)→Generate(AI tool delegation)→Verify(convention+compile)→Fix(iterative repair)→Complete(cleanup). Composes /cxssboot-loop as the Verify+Fix engine and /cxssboot-team for multi-file parallel generation. State persists across sessions via .hermes/agents/cxssboot/sessions/{session_id}/autopilot-state.json (legacy: .hermes/agents/cxssboot/autopilot-state.json)."
      instructions: |
        ---
        name: cxssboot-autopilot
        description: "5-stage autonomous pipeline for cxssboot backend code generation. Stages: Expand(pattern match)→Generate(AI tool delegation)→Verify(convention+compile)→Fix(iterative repair)→Complete(cleanup). Composes /cxssboot-loop as the Verify+Fix engine and /cxssboot-team for multi-file parallel generation. State persists across sessions via .hermes/agents/cxssboot/sessions/{session_id}/autopilot-state.json (legacy: .hermes/agents/cxssboot/autopilot-state.json)."
        version: 1.0.0
        author: Hermes Agent
        license: MIT
        metadata:
          hermes:
            tags: [cxssboot, backend, java, autopilot, pipeline, autonomous, code-generation, verification]
            related_skills: [cxssboot-backend, cxssboot-loop, cxssboot-team, cxssboot-caveman, cxssboot-goal]
        ---

        # cxssboot-autopilot — 5-Stage Autonomous Pipeline

        > **主文档:** `SKILL.md` — 完整 cxssboot-backend 架构规范
        > **互补系统:** `/cxssboot-loop` 提供 Verify+Fix 迭代引擎，`/cxssboot-team` 提供多文件并行生成能力。
        > **状态持久化:** `.hermes/agents/cxssboot/sessions/{session_id}/autopilot-state.json`（遗留路径只读：`.hermes/agents/cxssboot/autopilot-state.json`）支持跨 session 恢复。

        When invoked via `/cxssboot-autopilot`, activate the 5-stage autonomous pipeline for cxssboot backend code generation. The pipeline composes pattern matching, AI tool delegation, automated verification, iterative fixing, and cleanup into a single hands-off workflow.

        ---

        ## Quick Start

        ```bash
        # Start autopilot for a new task
        /cxssboot-autopilot "在 kb 模块新增 KbTag 的完整 CRUD"

        # Resume from last checkpoint
        /cxssboot-autopilot resume

        # Check current status
        /cxssboot-autopilot status

        # Cancel active pipeline
        /cxssboot-autopilot cancel
        ```

        **One-liner equivalent:**
        ```bash
        python3 scripts/pattern_router.py "在 kb 模块新增 KbTag 的完整 CRUD" --module kb --format prompt
        ```

        ---

        ## Guard Pipeline

        The 5-stage pipeline is wrapped in guard-transform-observe semantics:

        ```
        GUARD  ──┐  Entry preflight: module dir exists, pom.xml present,
                  │  no conflicting active run with same module.
                  │  REJECT → guard_rejected halt, no state mutation.
                  │
        TRANSFORM │  Stages 1-4. Can modify files + state.
                  │
        OBSERVE ──┘  Stage 5. Log-only, writes report, never mutates code.
                     Emits observe_checkpoint + run_completed.
        ```

        ### 5-Stage Pipeline

        ```
        /cxssboot-autopilot "<task>"
          │
          ├─ Stage 1: EXPAND
          │     ├─ Run pattern_router.py "<task>" --module <module> --format prompt
          │     ├─ Output: .hermes/agents/cxssboot/ctx.txt (complete convention context)
          │     └─ Signal: EXPAND_COMPLETE
          │
          ├─ Stage 2: GENERATE
          │     ├─ Single file → delegate to AI tool of choice (3 variants — see §Stage 2)
          │     ├─ Multi-file (3+) → invoke /cxssboot-team semantics (parallel workers)
          │     ├─ Uses context from Stage 1
          │     └─ Signal: GENERATE_COMPLETE
          │
          ├─ Stage 3: VERIFY
          │     ├─ verify_convention.py src/main/java/com/cxssboot/<module>/ --json → expect exit 0
          │     ├─ pattern_router.py --check-bizcode <new_code> → no collision
          │     ├─ mvn compile -pl cxssboot-module-<module> -am -q → BUILD SUCCESS
          │     └─ Signal: VERIFY_COMPLETE (all pass) or VERIFY_FAILED
          │
          ├─ Stage 4: FIX
          │     ├─ Parse verify_convention.py --json output → CHK codes + file:line
          │     ├─ For each violation: delegate fix to sub-agent (exact file+line+rule)
          │     ├─ Re-run verify; max 5 fix rounds
          │     └─ Signal: FIX_COMPLETE (verify passes) or FIX_EXHAUSTED (>5 rounds)
          │
          └─ Stage 5: COMPLETE (OBSERVE — log-only, write report, never mutate code)
                ├─ Run final full verification
                ├─ Write completion summary
                └─ Clear autopilot-state.json (set active=false, phase=complete)
        ```

        ### Stage 1: Expand

        **Purpose:** Match task intent to cxssboot pattern, generate complete convention context.

        **Input:** Natural language task description + module name.

        **Actions:**
        1. Parse task description to extract entity name, module, and scenario domain.
        2. Run `python3 scripts/pattern_router.py "<task>" --module <module> --format prompt`.
        3. Write generated context to `.hermes/agents/cxssboot/ctx.txt`.
        4. Update autopilot-state.json: `phase = "expand"`, `expand.context_generated = true`.
        5. Emit `stage_entered` → `stage_exited` to ledger.

        **Output:** `ctx.txt` with full convention context at configured caveman level.

        **Signal:** `EXPAND_COMPLETE`

        ### Stage 2: Generate

        **Purpose:** Delegate code generation to appropriate AI tool(s). Supports all 3 tool variants.

        **Input:** `ctx.txt` from Stage 1 + task description.

        **Actions:**
        1. Determine generation mode:
           - Single file → delegate to AI tool (choose from 3 variants below).
           - Multi-file (3+) → `/cxssboot-team` semantics: decompose into file-level tasks, spawn parallel workers.
        2. Inject context at configured caveman level (read from `.hermes/agents/cxssboot/caveman.conf`).
        3. Activate super mode if configured (read from `.hermes/agents/cxssboot/super.conf`).
        4. Generate code files using one of the following tool variants:

        ```
        ### Claude Code (single-file / precision work)
        claude -p "<task>" --append-system-prompt-file .hermes/agents/cxssboot/ctx.txt --allowedTools 'Read,Write,Edit,Bash' --max-turns 20

        ### OpenCode (reasoning-heavy / architecture)
        opencode run --thinking "Context: $(cat .hermes/agents/cxssboot/ctx.txt)

        Task: <task>"

        ### Codex (batch CRUD / quick multi-file)
        codex exec --full-auto "Constraints: $(cat .hermes/agents/cxssboot/ctx.txt)

        Task: <task>"
        ```

        5. For multi-file (3+) generation:
           - **Claude Code variant:** Decompose task → spawn parallel workers via `/cxssboot-team` Leader-Follower pattern.
           - **Codex variant:** Use `exec --full-auto` with file list in task description.
           - **OpenCode variant:** Use `run --thinking` with decomposed sub-tasks.
        6. Update autopilot-state.json: `phase = "generate"`, `generate.files_generated = [...]`.
        7. Emit `generate_dispatched` → `generate_completed` to ledger.

        **Output:** Generated Java files in `src/main/java/com/cxssboot/<module>/`.

        **Signal:** `GENERATE_COMPLETE`

        ### Stage 3: Verify

        **Purpose:** Run all verification gates; determine if pipeline can complete or must fix.

        **Input:** Generated files from Stage 2.

        1. Run `python3 scripts/verify_convention.py src/main/java/com/cxssboot/<module>/ --json` (CHK01-CHK14).
        2. Parse JSON output; extract violations array. Exit code = min(1, len(violations)).
        3. Run `python3 scripts/pattern_router.py --check-bizcode <new_bizcode>` if new bizcodes were added.
        4. Run `mvn compile -pl cxssboot-module-<module> -am -q`.
        5. Run `mvn test -pl cxssboot-module-<module> -am` (TDD GREEN phase verification).
        6. Evaluate results:
           - All gates pass (convention + compile + test) → `VERIFY_COMPLETE`, proceed to Stage 5.
           - Any gate fails → `VERIFY_FAILED`, proceed to Stage 4.
        7. Update autopilot-state.json: `phase = "verify"`, `verify.* = results`.
        8. Emit `verify_result` to ledger with violations count, compile status, exit code.

        **Output:** Verification report (violations list + compile status + bizcode status).

        **Signal:** `VERIFY_COMPLETE` or `VERIFY_FAILED`

        ### Stage 4: Fix

        **Purpose:** Iteratively repair violations until all gates pass or iteration budget exhausted.

        **Input:** Violations from Stage 3.

        **Actions:**
        1. Parse violations; group by file and check type.
        2. For each violation, delegate fix to sub-agent with exact context:
           - File path, line number, check code (CHK01-CHK12), rule description.
        3. Apply fixes surgically (minimal changes).
        4. Re-run Stage 3 verification.
        5. Repeat up to 5 fix rounds.
        6. If all violations cleared → `FIX_COMPLETE`, proceed to Stage 5.
        7. If 5 rounds exhausted with remaining violations → `FIX_EXHAUSTED`, escalate to human.
        8. Update autopilot-state.json: `phase = "fix"`, `fix.rounds = N`, `fix.violations_fixed = [...]`.
        9. Emit `fix_applied` to ledger per round with before/after violation counts.

        **Output:** Fixed files + verification report.

        **Signal:** `FIX_COMPLETE` or `FIX_EXHAUSTED`

        ### Stage 5: Complete (OBSERVE)

        **Purpose:** Final verification, cleanup, and reporting. Log-only phase — never mutates code.

        **Input:** Verified clean codebase from Stage 4 or Stage 3.

        **Actions:**
        1. Run final full verification (all 3 gates).
        2. Write completion summary to `.hermes/agents/cxssboot/sessions/{session_id}/autopilot-report.md`.
        3. Finalize autopilot-state.json (set `active = false`, `phase = "complete"`).
        4. Emit `observe_checkpoint` (total duration, iterations) → `run_completed` to ledger.
        5. Report results to user.

        **Output:** Clean codebase + completion report.

        **Signal:** `COMPLETE`

        ---

        ## State Machine

        State file: `.hermes/agents/cxssboot/sessions/{session_id}/autopilot-state.json`
        Legacy fallback (read-only): `.hermes/agents/cxssboot/autopilot-state.json`

        Read order: session-scoped → legacy → fresh-init. On first write, migrate legacy → session path.

        ```json
        {
          "active": true,
          "phase": "expand|generate|verify|fix|complete|failed",
          "iteration": 0,
          "max_iterations": 15,
          "task_description": "...",
          "module": "kb|system|base|rag",
          "session_id": "...",
          "expand": {
            "context_generated": false,
            "ctx_path": null
          },
          "generate": {
            "files_generated": [],
            "total_files": 0
          },
          "verify": {
            "exit_code": null,
            "violations": [],
            "compile_passed": false,
            "test_passed": false
          },
          "fix": {
            "rounds": 0,
            "max_rounds": 5,
            "violations_fixed": [],
            "violations_remaining": []
          },
          "started_at": "...",
          "completed_at": null,
          "phase_durations": {}
        }
        ```

        ### Phase Transition Rules

        ```
        INIT → EXPAND → GENERATE → VERIFY → FIX → VERIFY → ... → COMPLETE
                                            │                    │
                                            │                    └─ (all gates pass)
                                            │
                                            └─ (violations remain, rounds < 5)
                                                  │
                                                  └─ (rounds >= 5) → FAILED
        ```

        **Valid transitions:**
        - `init` → `expand`
        - `expand` → `generate`
        - `generate` → `verify`
        - `verify` → `fix` (if violations found)
        - `verify` → `complete` (if all gates pass)
        - `fix` → `verify` (after applying fixes)
        - `fix` → `failed` (if max rounds exhausted)
        - `complete` → `terminal` (pipeline done)
        - `failed` → `terminal` (human intervention required)

        ---

        ## Integration with Loop + Team

        Autopilot composes `/cxssboot-loop` and `/cxssboot-team` into a unified pipeline.

        ### How Autopilot Uses Loop

        | Autopilot Stage | Loop Phase | Purpose |
        |-----------------|------------|---------|
        | Stage 3: Verify | Phase 3: VERIFY | Run verify_convention.py, parse violations, compile check |
        | Stage 4: Fix | Phase 4: FIX | Iterative repair with max iteration budget |

        **Loop provides:**
        - Verification gate logic (12 CHK checks + bizcode + compile)
        - Fix iteration protocol (max 10 iterations in loop, max 5 rounds in autopilot fix)
        - State persistence pattern (loop-state.json → autopilot-state.json)

        ### How Autopilot Uses Team

        | Autopilot Stage | Team Mechanism | Purpose |
        |-----------------|----------------|---------|
        | Stage 2: Generate | Leader-Follower pattern | Multi-file parallel generation |

        **Team provides:**
        - Task decomposition (7-file CRUD → file-level subtasks)
        - Parallel worker spawning (waves respecting dependencies)
        - Worker preamble with cxssboot conventions
        - Consistency verification across all generated files

        ### When to Use Which

        | Scenario | Primary Skill | Why |
        |----------|--------------|-----|
        | Full autonomous pipeline | `/cxssboot-autopilot` | End-to-end: expand → generate → verify → fix → complete |
        | Iterative fix cycle only | `/cxssboot-loop` | Already have code, need verification + repair loop |
        | Multi-file parallel generation | `/cxssboot-team` | Generate 3+ files in parallel, then verify |
        | Single file quick fix | `/cxssboot-loop` or manual | Overhead of autopilot not justified |

        **Decision tree:**
        ```
        User asks for new feature / CRUD / module?
        ├─ YES → /cxssboot-autopilot (full pipeline)
        └─ NO → Existing code needs fixing?
              ├─ YES → /cxssboot-loop (verify + fix loop)
              └─ NO → Manual generation or /cxssboot-team (parallel only)
        ```

        ---

        ## Resume

        Autopilot supports cross-session recovery via `autopilot-state.json`.

        ### Resume Protocol

        ```bash
        # Check if active pipeline exists
        /cxssboot-autopilot status

        # Resume from last checkpoint
        /cxssboot-autopilot resume
        ```

        **Resume logic:**
        1. Read state (session-scoped path first, legacy fallback): `.hermes/agents/cxssboot/sessions/{session_id}/autopilot-state.json`.
        2. If `active == true` and `phase != "complete"`:
           - Resume from the recorded `phase`.
           - Continue pipeline from that stage.
        3. If `active == false` or file missing:
           - Start fresh pipeline (Stage 1: Expand).

        **Resume by phase:**
        - `expand` → Re-run Stage 1 (regenerate ctx.txt if missing).
        - `generate` → Re-run Stage 2 (regenerate files if missing).
        - `verify` → Re-run Stage 3 (re-verify current files).
        - `fix` → Re-run Stage 4 (continue fix rounds from recorded count).
        - `complete` / `failed` → Terminal states; start new pipeline.

        ---

        ## Phase Skipping

        Autopilot optimizes by skipping stages when preconditions are met.

        ### Skip Expand

        **Condition:** `.hermes/agents/cxssboot/ctx.txt` exists and is recent (< 1 hour old).

        **Action:** Skip Stage 1; use existing ctx.txt.

        **Override:** `/cxssboot-autopilot --force-expand "<task>"` to regenerate context.

        ### Skip Generate

        **Condition:** `generate.files_generated` array is non-empty and files exist on disk.

        **Action:** Skip Stage 2; reuse existing generated files.

        **Override:** `/cxssboot-autopilot --force-generate` to regenerate files.

        ### Skip Fix

        **Condition:** Stage 3 verification passes (0 violations, compile success, no bizcode collisions).

        **Action:** Skip Stage 4; proceed directly to Stage 5 (Complete).

        ### Skip Complete

        **Never skip Stage 5.** Complete handles cleanup and reporting.

        ---

        ## Error Handling & Fallback

        ### Max Iterations

        **Global limit:** 15 pipeline iterations (across all stages).

        **Per-phase limits:**
        - Fix rounds: 5 max (within Stage 4).
        - Verify retries: unlimited (until fix rounds exhausted).

        ### Timeouts

        | Phase | Timeout | Action on Timeout |
        |-------|---------|-------------------|
        | Expand | 30s | Fail pipeline; report pattern_router.py error |
        | Generate | 300s (5min) | Fail pipeline; report generation error |
        | Verify | 60s | Fail pipeline; report verification error |
        | Fix | 120s per round | Continue to next round or exhaust budget |

        ### Escalation to Human

        Escalate when:
        1. Max fix rounds (5) exhausted with remaining violations.
        2. Max pipeline iterations (15) reached.
        3. Compile errors that cannot be auto-fixed (syntax errors in generated code).
        4. Pattern router fails to match task to known domain.
        5. User cancels pipeline via `/cxssboot-autopilot cancel`.

        **Escalation output:**
        ```markdown
        ## /cxssboot-autopilot FAILED

        Task: <task_description>
        Module: <module>
        Phase: <phase>
        Iteration: <N>/15

        Remaining violations:
        - CHK03: <file>:<line> — <message>
        - CHK09: <file>:<line> — <message>

        Action: Human intervention required.
        Review: .hermes/agents/cxssboot/sessions/{session_id}/autopilot-state.json
        ```

        ### Recovery from Failure

        ```bash
        # Review failure state
        /cxssboot-autopilot status

        # Fix manually, then resume
        /cxssboot-autopilot resume

        # Or start fresh
        /cxssboot-autopilot "在 kb 模块新增 KbTag 的完整 CRUD"
        ```

        ---

        ## Sub-commands

        ### `/cxssboot-autopilot "<task_description>"`

        Start a new autonomous pipeline.

        **Arguments:**
        - `task_description` (required): Natural language description of the code generation task.

        **Behavior:**
        1. Initialize autopilot-state.json.
        2. Begin Stage 1 (Expand).
        3. Execute pipeline through all 5 stages.
        4. Report completion or failure.

        **Example:**
        ```
        /cxssboot-autopilot "在 kb 模块新增 KbTag 的完整 CRUD"
        ```

        ### `/cxssboot-autopilot resume`

        Resume from last checkpoint.

        **Behavior:**
        1. Read autopilot-state.json from session-scoped path (legacy fallback).
        2. If active and incomplete, resume from recorded phase.
        3. If terminal or missing, prompt to start fresh.

        **Example:**
        ```
        /cxssboot-autopilot resume
        ✅ Resumed from phase: verify (iteration 3/15)
        ```

        ### `/cxssboot-autopilot status`

        Show current pipeline status.

        **Output:**
        ```
        Autopilot Status: ACTIVE
        ├─ Task: 在 kb 模块新增 KbTag 的完整 CRUD
        ├─ Module: kb
        ├─ Phase: verify
        ├─ Iteration: 3/15
        ├─ Fix rounds: 1/5
        ├─ Violations: 2
        │   ├─ CHK03: Missing @Valid (KbTagController.java:15)
        │   └─ CHK09: Missing @JsonFormat (KbTagVO.java:12)
        ├─ Started: 2026-06-30T04:00:00Z
        └─ Last update: 2026-06-30T04:03:00Z
        ```

        **If no active pipeline:**
        ```
        No active autopilot pipeline. Use /cxssboot-autopilot "<task>" to begin.
        ```

        ### `/cxssboot-autopilot cancel`

        Cancel the active pipeline immediately.

        **Behavior:**
        1. Set `active: false` in autopilot-state.json.
        2. Set `phase: "cancelled"`.
        3. Clean up temporary files (ctx.txt, partial outputs).
        4. Report cancellation to user.

        **Example:**
        ```
        /cxssboot-autopilot cancel
        ✅ Pipeline cancelled. Phase: verify, 2 violations remaining.
        ```

        ---

        ## Iron Law

        When this skill is loaded, the agent **MUST** follow the 5-stage pipeline for non-trivial tasks:

        ```
        AUTOPILOT IRON LAW:
        ├─ Non-trivial task (new CRUD, new module, 3+ files)?
        │   ├─ YES → MUST run full 5-stage pipeline
        │   └─ NO → Single file fix → /cxssboot-loop or manual
        │
        └─ Pipeline active?
            ├─ YES → MUST continue until COMPLETE or FAILED
            └─ NO → Start new pipeline
        ```

        **Required actions:**
        - ✅ Run `pattern_router.py` to generate context before any code generation.
        - ✅ Delegate generation to AI tool with injected context.
        - ✅ Run `verify_convention.py` after EVERY generation phase.
        - ✅ Fix ALL violations before declaring completion.
        - ✅ Persist state to autopilot-state.json after each stage.
        - ✅ Only declare completion when ALL verification gates pass.

        **Prohibited actions:**
        - ❌ Generating code without context injection.
        - ❌ Skipping verification because "it's probably correct".
        - ❌ Declaring completion with violations remaining.
        - ❌ Ignoring compile failures.
        - ❌ Stopping before Stage 5 (Complete).

        **Stop-hook enforcement:**
        Before emitting any "completion" signal, the agent MUST:
        1. Read `autopilot-state.json` from session-scoped path: `.hermes/agents/cxssboot/sessions/{session_id}/autopilot-state.json` (legacy fallback read-only).
        2. Verify `active == true` and `phase == "complete"`.
        3. Confirm `verify.violations` array is empty.
        4. Confirm `verify.compile_passed == true`.
        5. Confirm `iteration < max_iterations`.
        6. Confirm `python3 scripts/verify_convention.py <path> --json` returns exit code 0 (real verify — violations array is raw JSON, exit code = min(1, len(violations))).

        If ANY of these conditions fail, the agent MUST continue the pipeline or trigger fallback.

        ---

        ## Configuration

        ### State File

        **Primary path:** `.hermes/agents/cxssboot/sessions/{session_id}/autopilot-state.json`

        **Legacy fallback (read-only):** `.hermes/agents/cxssboot/autopilot-state.json`

        **Read strategy:** session-scoped → legacy → fresh-init. On first write during a session, migrate legacy state to session-scoped path if legacy exists and is still active.

        **Created by:** `/cxssboot-autopilot "<task>"` (Stage 1: Expand).

        **Updated by:** Each stage transition.

        **Cleared by:** Stage 5 (Complete) or `/cxssboot-autopilot cancel`.

        ### Related Configuration Files

        | File | Purpose | Managed By |
        |------|---------|------------|
        | `.hermes/agents/cxssboot/caveman.conf` | Context injection depth | `/cxssboot-caveman` |
        | `.hermes/agents/cxssboot/super.conf` | Reasoning depth | `scripts/pattern_router.py --super-set` |
        | `.hermes/agents/cxssboot/ctx.txt` | Generated convention context | `/cxssboot-autopilot` (Stage 1) |
        | `.hermes/agents/cxssboot/sessions/{session_id}/autopilot-state.json` | Pipeline state (primary) | `/cxssboot-autopilot` |
        | `.hermes/agents/cxssboot/autopilot-state.json` | Legacy state (read-only) | `/cxssboot-autopilot` (migrated) |
        | `.hermes/agents/cxssboot/sessions/{session_id}/ledger.jsonl` | Append-only audit trail | `/cxssboot-autopilot` (all stages) |

        ### Environment Variables

        | Variable | Purpose | Default |
        |----------|---------|---------|
        | `CXSSBOOT_AUTOPILOT_MAX_ITERATIONS` | Max pipeline iterations | `15` |
        | `CXSSBOOT_AUTOPILOT_FIX_ROUNDS` | Max fix rounds in Stage 4 | `5` |
        | `CXSSBOOT_AUTOPILOT_TIMEOUT` | Default timeout per stage (seconds) | `300` |

        ---

        ## State Contract

        This contract is AUTHORITATIVE for autopilot, loop, and goal pipelines. Changes here apply across all 3 files.

        ### 1. Session-Scoped State Paths

        - **New (primary):** `.hermes/agents/cxssboot/sessions/{session_id}/autopilot-state.json`
        - **Legacy fallback (read-only):** `.hermes/agents/cxssboot/autopilot-state.json`
        - **Read:** session-scoped → legacy → fresh-init. On first write, migrate legacy → session path.

        ### 2. Ledger Trail (ledger.jsonl)

        Append-only audit trail at `.hermes/agents/cxssboot/sessions/{session_id}/ledger.jsonl`.

        #### Ledger Schema

        ```jsonl
        {"ts":"2026-06-30T08:00:00Z","event":"run_started","run_id":"r-001","session_id":"ses_abc","tool":"claude-code","phase":"init","detail":{}}
        {"ts":"2026-06-30T08:00:05Z","event":"stage_entered","run_id":"r-001","phase":"expand","detail":{}}
        {"ts":"2026-06-30T08:00:10Z","event":"stage_exited","run_id":"r-001","phase":"expand","detail":{"ctx_size_bytes":12450}}
        {"ts":"2026-06-30T08:00:11Z","event":"generate_dispatched","run_id":"r-001","tool":"claude-code","phase":"generate","detail":{"files":["KbTagController.java","KbTagService.java"]}}
        {"ts":"2026-06-30T08:02:00Z","event":"generate_completed","run_id":"r-001","phase":"generate","detail":{"duration_ms":109000}}
        {"ts":"2026-06-30T08:02:01Z","event":"verify_result","run_id":"r-001","phase":"verify","detail":{"violations":2,"compile":"pass","bizcode":"pass","exit_code":2}}
        {"ts":"2026-06-30T08:02:02Z","event":"fix_applied","run_id":"r-001","phase":"fix","detail":{"round":1,"before":2,"after":1,"file":"KbTagController.java:15","check":"CHK06","fix":"Added @Valid"}}
        {"ts":"2026-06-30T08:04:00Z","event":"verify_result","run_id":"r-001","phase":"verify","detail":{"violations":0,"compile":"pass","bizcode":"pass","exit_code":0}}
        {"ts":"2026-06-30T08:04:01Z","event":"observe_checkpoint","run_id":"r-001","phase":"complete","detail":{"total_duration_ms":241000,"iterations":1}}
        {"ts":"2026-06-30T08:04:02Z","event":"run_completed","run_id":"r-001","phase":"complete","detail":{}}
        ```

        **Event vocabulary:** `run_started`, `run_resumed`, `run_completed`, `run_failed`, `run_cancelled`, `stage_entered`, `stage_exited`, `guard_passed`, `guard_rejected`, `generate_dispatched`, `generate_completed`, `verify_result`, `fix_applied`, `observe_checkpoint`.

        #### Ledger Events per Stage

        | Stage | Events Emitted |
        |-------|---------------|
        | **GUARD** (entry) | `guard_passed` (proceed) or `guard_rejected` (halt) |
        | **Stage 1: EXPAND** | `stage_entered`(expand) → `stage_exited`(expand) |
        | **Stage 2: GENERATE** | `generate_dispatched` (tool + file list) → `generate_completed` (duration) |
        | **Stage 3: VERIFY** | `verify_result` (violations count, compile status, exit code) |
        | **Stage 4: FIX** | `fix_applied` (per round: before/after counts, file, check code) |
        | **Stage 5: OBSERVE** | `observe_checkpoint` (total duration, iterations) → `run_completed` |
        | **Failure paths** | `run_failed` (max rounds / max iterations exhausted) or `run_cancelled` (user cancel) |

        ### 3. Cross-Tool Invocation Block

        This block is authoritative for all pipeline skills (autopilot, loop, goal). All 3 tool variants MUST be supported.

        ```
        ### Claude Code
        claude -p "<task>" --append-system-prompt-file .hermes/agents/cxssboot/ctx.txt --allowedTools 'Read,Write,Edit,Bash' --max-turns 20

        ### OpenCode
        opencode run --thinking "Context: $(cat .hermes/agents/cxssboot/ctx.txt)

        Task: <task>"

        ### Codex
        codex exec --full-auto "Constraints: $(cat .hermes/agents/cxssboot/ctx.txt)

        Task: <task>"
        ```

        ### 4. verify_convention.py Contract

        ```bash
        python3 scripts/verify_convention.py <path> --json
        ```

        - **Exit 0** = no violations = clean. Exit code = `min(1, len(violations))`.
        - **Violations output** is a raw JSON array. Do NOT wrap in `{status, violations, files_checked}`.
        - **Checks (CHK01–CHK12):** soft-delete, tenant filter, @PostMapping, @Valid, CommonResult, BaseDO, jakarta, CopyUtil, @JsonFormat, @Transactional, imports order, audit fields.

        ---

        ## References

        - **Parent SKILL:** `cxssboot-backend/SKILL.md` — Complete architectural DNA and conventions
        - **Loop SKILL:** `cxssboot-loop/SKILL.md` — Verify+Fix iteration engine
        - **Team SKILL:** `cxssboot-team/SKILL.md` — Multi-agent parallel generation
        - **Goal SKILL:** `cxssboot-goal/SKILL.md` — Long-horizon goal persistence and checkpoint tracking
        - **Caveman Command:** `cxssboot-caveman/SKILL.md` — Context injection depth control
        - **Pattern Router:** `scripts/pattern_router.py` — Intent matching + context generation
        - **Verification Script:** `scripts/verify_convention.py` — 12 automated convention checks
        - **Code Templates:** `references/code-templates.md` — Exact templates for all Java layers
        - **Naming Dictionary:** `references/naming-dictionary.md` — Complete naming conventions
    - name: cxssboot-caveman
      description: "Control context simplification for AI code generation — switch between full/medium/minimal caveman levels. Trigger: '/cxssboot-caveman', 'set caveman', 'caveman level', 'context simplification', '压缩上下文'."
      instructions: |
        ---
        name: cxssboot-caveman
        description: "Control context simplification for AI code generation — switch between full/medium/minimal caveman levels. Trigger: '/cxssboot-caveman', 'set caveman', 'caveman level', 'context simplification', '压缩上下文'."
        version: 1.0.0
        platforms: [linux, macos]
        metadata:
          tags: [cxssboot, caveman, context-simplification, prompt-optimization]
        ---

        # cxssboot-caveman — Context Simplification Control

        When invoked via `/cxssboot-caveman`, set the default caveman level for context injection into AI coding tools.

        ---

        ## 执行流程

        ```
        /cxssboot-caveman <level> 被调用
          │
          ├─ 参数: full | medium | minimal
          │
          ├─ Step 1: 验证参数
          │     有效值: full / medium / minimal
          │     无参数: 显示当前默认值和可用选项 (--caveman-status)
          │
          ├─ Step 2: 持久化设置
          │     python3 scripts/pattern_router.py --caveman-set <level>
          │     写入 .hermes/agents/cxssboot/caveman.conf
          │
          └─ Step 3: 确认
                显示当前默认值，提示下次 pattern_router 调用将自动使用此级别
        ```

        ---

        ## 级别说明

        | Level | Layers | Description | When to Use |
        |-------|--------|-------------|-------------|
        | `full` | All layers (default) | 完整上下文 — 所有 patterns、anti-patterns、decision rules | 新模块、复杂功能、生产代码 |
        | `medium` | Skip Event/Enum/PageVO/StatusRequest | 保留核心结构 + 规则，跳过高阶可选层 | 标准 CRUD、快速原型 |
        | `minimal` | Controller, Service, ServiceImpl, Entity, Mapper, VO (6 layers) | 仅骨架 — 类名、关键规则，无模板 | POC、脚手架生成 |

        ---

        ## 使用示例

        ```
        用户: /cxssboot-caveman medium
        AI: ✅ Default caveman set to: medium
            下次调用 pattern_router 时将自动跳过 Event/Enum/PageVO/StatusRequest

        用户: /cxssboot-caveman
        AI: 🏕 Current default: full
            可用: full | medium | minimal
            使用 /cxssboot-caveman <level> 切换
        ```

        ---

        ## 一次性覆盖（不修改默认值）

        ```bash
        python3 scripts/pattern_router.py "新增CRUD" --module system --caveman minimal
        # or: --module kb --caveman minimal  (any cxssboot module works)
        python3 scripts/pattern_router.py --caveman-status
        ```

        ---

        ## 异常处理

        | 情况 | 行为 |
        |------|------|
        | 无效级别 | 报错，显示可用选项 |
        | 无参数 | 显示当前默认值 + 帮助 |
        | pattern_router.py 不可用 | 提示路径错误 |
    - name: cxssboot-goal
      description: "持久化多模块目标工作流。每个目标作为独立 autopilot 调度，跨 session 恢复。支持 goals.json 状态机 + ledger.jsonl 审计线索。Trigger: '/cxssboot-goal', 'goal mode', '目标模式', 'add goal', '多目标', 'multi-goal'."
      instructions: |
        ---
        name: cxssboot-goal
        description: "持久化多模块目标工作流。每个目标作为独立 autopilot 调度，跨 session 恢复。支持 goals.json 状态机 + ledger.jsonl 审计线索。Trigger: '/cxssboot-goal', 'goal mode', '目标模式', 'add goal', '多目标', 'multi-goal'."
        version: 1.0.0
        author: Hermes Agent
        license: MIT
        metadata:
          hermes:
            tags: [cxssboot, backend, java, goals, multi-goal, persistence, state-machine]
            related_skills: [cxssboot-backend, cxssboot-autopilot, cxssboot-loop, cxssboot-team, cxssboot-caveman]
        ---

        # cxssboot-goal — 持久化多模块目标工作流

        > **主文档:** `SKILL.md` — 完整 cxssboot-backend 架构规范
        > **调度引擎:** `/cxssboot-autopilot` — 每个目标作为独立 autopilot task 调度
        > **质量门:** `/cxssboot-loop` — 每个目标完成后运行 verify+fail/retry 循环
        > **状态持久化:** `.hermes/agents/cxssboot/goals/{run_id}/` 下 goals.json + manifest.md + ledger.jsonl
        > **跨 session 恢复:** 直接调用 `/cxssboot-goal resume` 或 `next`

        When invoked via `/cxssboot-goal`, activate the persistent multi-goal workflow manager. Each goal is an independent autopilot task tracked through a state machine. Every state transition writes to `ledger.jsonl` for full auditability. The workflow survives session restarts via `goals.json` persistence.

        ---

        ## Quick Start

        ```bash
        # Add goals to a run
        /cxssboot-goal add "在 kb 模块新增 KbTag 的完整 CRUD"
        /cxssboot-goal add "在 kb 模块新增 KbCategory 的完整 CRUD"
        /cxssboot-goal add "在 system 模块新增 SysConfig 的完整 CRUD"

        # List all goals in current run
        /cxssboot-goal list

        # Start all pending goals sequentially
        /cxssboot-goal start

        # Dispatch only the next pending goal
        /cxssboot-goal next

        # Check run status
        /cxssboot-goal status

        # Resume from last checkpoint
        /cxssboot-goal resume

        # Cancel active run
        /cxssboot-goal cancel

        # Manually mark a goal complete (e.g. after manual fix)
        /cxssboot-goal complete G001
        ```

        **One-liner quick-start (add + start):**
        ```bash
        /cxssboot-goal add "在 kb 模块新增 KbTag 的完整 CRUD" && \
          /cxssboot-goal add "在 kb 模块新增 KbCategory 的完整 CRUD" && \
          /cxssboot-goal start
        ```

        ---

        ## Goal State Machine

        Each goal transitions through this state machine. State is persisted in `goals.json` and every transition emits a `ledger.jsonl` event.

        ```
        pending → in_progress → verify → complete | failed | blocked
                                    ↑       ↑         ↑
                                    └───────┴─── retry │
                                                └── add blocker goal
        ```

        **Valid transitions:**
        - `pending` → `in_progress` (dispatched as autopilot task)
        - `in_progress` → `verify` (autopilot completed, quality gate running)
        - `verify` → `complete` (all verification gates pass)
        - `verify` → `failed` (verification failed, attempts exhausted)
        - `verify` → `blocked` (verification failed, dependency on another goal)
        - `failed` → `in_progress` (manual retry via `/cxssboot-goal retry <id>`)
        - `blocked` → `pending` (blocker goal completed)
        - `complete` / `failed` → `terminal` (no further transitions)

        ---

        ## Run Artifacts

        All artifacts for a run live under `.hermes/agents/cxssboot/goals/{run_id}/`.

        ### Directory Layout

        ```
        .hermes/agents/cxssboot/goals/{run_id}/
        ├── goals.json       # State machine: all goals + their status + evidence
        ├── manifest.md      # Human-readable goal list (title, module, task per goal)
        └── ledger.jsonl     # Append-only audit trail (every state transition)
        ```

        ### goals.json

        ```json
        {
          "run_id": "r-abc123",
          "created_at": "2026-06-30T08:00:00Z",
          "updated_at": "2026-06-30T08:00:00Z",
          "active_goal_id": "G001",
          "goals": [
            {
              "id": "G001",
              "title": "新增 KbTag 完整 CRUD",
              "status": "in_progress",
              "module": "kb",
              "task": "在 kb 模块新增 KbTag 的完整 CRUD",
              "attempts": 1,
              "autopilot_session_id": "ses_xyz",
              "evidence": []
            },
            {
              "id": "G002",
              "title": "新增 KbCategory 完整 CRUD",
              "status": "pending",
              "module": "kb",
              "task": "在 kb 模块新增 KbCategory 的完整 CRUD",
              "attempts": 0,
              "evidence": []
            }
          ]
        }
        ```

        **Field notes:**
        - `evidence`: array of verification artifacts (verify_convention.py output path, compile log path)
        - `autopilot_session_id`: set when goal is dispatched; used to track and resume the autopilot task
        - `attempts`: incremented each time goal enters `in_progress`

        ### manifest.md

        Human-readable summary regenerated on every write. Example:

        ```markdown
        # Goal Run r-abc123
        Started: 2026-06-30T08:00:00Z | Updated: 2026-06-30T08:30:00Z

        ## Goals (3)

        | ID | Status | Module | Title |
        |----|--------|--------|-------|
        | G001 | complete | kb | 新增 KbTag 完整 CRUD |
        | G002 | in_progress | kb | 新增 KbCategory 完整 CRUD |
        | G003 | pending | system | 新增 SysConfig 完整 CRUD |
        ```

        ### ledger.jsonl

        Append-only audit trail. One JSON line per state transition (limit 1 KB per entry):

        ```jsonl
        {"ts":"2026-06-30T08:00:00Z","event":"goal_added","goal_id":"G001","title":"新增 KbTag 完整 CRUD","module":"kb"}
        {"ts":"2026-06-30T08:00:01Z","event":"goal_added","goal_id":"G002","title":"新增 KbCategory 完整 CRUD","module":"kb"}
        {"ts":"2026-06-30T08:00:30Z","event":"goal_started","goal_id":"G001","autopilot_session_id":"ses_xyz"}
        {"ts":"2026-06-30T08:15:00Z","event":"goal_completed","goal_id":"G001","evidence":["verify-kb.json","compile-kb.log"]}
        {"ts":"2026-06-30T08:15:01Z","event":"goal_started","goal_id":"G002","autopilot_session_id":"ses_abc"}
        {"ts":"2026-06-30T08:30:00Z","event":"goal_failed","goal_id":"G002","attempts":1,"reason":"CHK01 violation at KbCategoryController.java:42"}
        {"ts":"2026-06-30T08:30:01Z","event":"goal_blocked","goal_id":"G002","blocker_id":"G001","reason":"Dependency on KbTag DO for FK reference"}
        {"ts":"2026-06-30T08:35:00Z","event":"goal_retried","goal_id":"G002","attempts":2}
        {"ts":"2026-06-30T08:36:00Z","event":"goal_cancelled","goal_id":"G003","reason":"User cancelled run"}
        {"ts":"2026-06-30T08:36:01Z","event":"run_completed","run_id":"r-abc123","summary":"2/3 complete, 1 cancelled"}
        ```

        **Event types:**
        `goal_added`, `goal_started`, `goal_blocked`, `goal_retried`, `goal_completed`, `goal_failed`, `goal_cancelled`, `run_completed`

        ---

        ## Quality Gate (per goal)

        Before marking any goal `complete`, run ALL three gates. Any failure → mark `failed` or `blocked`.

        ### Gate 1: Convention Checks

        ```bash
        python3 scripts/verify_convention.py src/main/java/com/cxssboot/<module>/ --json
        ```

        **Contract:** Exit code 0 = clean. Exit code = min(1, len(violations)). Output is raw JSON array — NOT a wrapper object. If exit code is not 0, the goal is NOT complete.

        ### Gate 2: Bizcode Collision

        ```bash
        python3 scripts/pattern_router.py --check-bizcode <new_bizcode>
        ```

        **Requirement:** No collision with existing bizcodes in `data/bizcodes.csv`. Only run if the goal introduced new bizcodes.

        ### Gate 3: Compile Check

        ```bash
        mvn compile -pl cxssboot-module-<module> -am -q
        ```

        **Requirement:** Exit 0, no compilation errors. If compile fails, goal is NOT complete.

        ---

        ## Goal Lifecycle

        ### Phase 1: Create Run

        1. Generate `run_id = "r-" + timestamp + "-" + shortuuid`.
        2. Create `.hermes/agents/cxssboot/goals/{run_id}/` directory.
        3. Write initial `goals.json` (empty goals array, `active_goal_id: null`, timestamps set).
        4. Write initial `manifest.md` header.
        5. Write `ledger.jsonl` header entry.

        ### Phase 2: Add Goals

        `/cxssboot-goal add "<task>"`

        1. Parse task to extract module (kb|system|base|rag) and entity name.
        2. Assign `id = "G" + (len(goals) + 1).toString().padStart(3, '0')`.
        3. Append to `goals.json` → `goals` array with `status: "pending"`.
        4. Write `goal_added` to `ledger.jsonl`.
        5. Regenerate `manifest.md`.

        ### Phase 3: Dispatch Goals

        `/cxssboot-goal start` or `/cxssboot-goal next`

        1. Read `goals.json`. Find first goal with `status == "pending"`.
        2. Set goal `status = "in_progress"`, `active_goal_id = <goal.id>`.
        3. Write `goal_started` to `ledger.jsonl`.
        4. Dispatch goal as autopilot task using cross-tool invocation block:

        ```
        ### Claude Code
        claude -p "在 <module> 模块新增 <Entity> 的完整 CRUD" \
          --append-system-prompt-file .hermes/agents/cxssboot/ctx.txt \
          --allowedTools 'Read,Write,Edit,Bash' --max-turns 20

        ### OpenCode
        opencode run --thinking "Context: $(cat .hermes/agents/cxssboot/ctx.txt)
        Task: 在 <module> 模块新增 <Entity> 的完整 CRUD"

        ### Codex
        codex exec --full-auto "Constraints: $(cat .hermes/agents/cxssboot/ctx.txt)
        Task: 在 <module> 模块新增 <Entity> 的完整 CRUD"
        ```

        5. Record `autopilot_session_id` in goals.json.
        6. After autopilot completes, transition goal to `verify` status.
        7. Execute **Quality Gate** (3 checks).
        8. On pass → mark `complete`, write `goal_completed` to ledger, record evidence paths.
        9. On fail with attempts < 3 → mark `failed`, write `goal_failed` to ledger.
        10. On fail — optional: check for blocker. If goal failed because it depends on another pending goal → mark `blocked`, write `goal_blocked` with `blocker_id`.
        11. For `start` mode: auto-dispatch next pending goal. For `next` mode: stop after one.

        ### Phase 4: Retry Failed Goals

        `/cxssboot-goal retry <id>`

        1. Find goal by id, increment `attempts`.
        2. Reset `status = "in_progress"`.
        3. Write `goal_retried` to ledger.
        4. Re-dispatch as autopilot task (Phase 3, step 4+).

        ### Phase 5: Complete Run

        `/cxssboot-goal complete <id>` (manual completion) or auto-complete when all goals are terminal.

        1. Verify all goals have `status ∈ {complete, failed, blocked, cancelled}` (no `pending` or `in_progress` or `verify`).
        2. Write `run_completed` to ledger.
        3. Output run summary: `N/M goals complete (X failed, Y cancelled)`.

        ---

        ## Stop-hook Enforcement

        Before declaring the run complete, the agent MUST:

        1. Read `.hermes/agents/cxssboot/goals/{run_id}/goals.json`.
        2. Assert all goals have status in `{complete, failed, blocked, cancelled}`.
        3. Assert NO goal has status `pending`, `in_progress`, or `verify`.
        4. Assert final `ledger.jsonl` entry is `run_completed`.

        **If any goal is pending/in_progress/verify → block completion.** Continue dispatching or report unfinished goals.

        **Implementation check (pseudocode):**

        ```
        read goals.json
        for each g in goals:
          if g.status not in {complete, failed, blocked, cancelled}:
            BLOCK: goal g.id is still g.status — cannot complete run
        read ledger.jsonl last line
        if last line.event != "run_completed":
            BLOCK: ledger missing run_completed entry — cannot complete run
        proceed: run complete
        ```

        ---

        ## State Contract (condensed)

        Full autopilot state schema: `/cxssboot-autopilot` §State Machine (`autopilot-state.json`). Goal run extends autopilot with multi-goal tracking. Cross-tool invocation block: see **Goal Lifecycle → Phase 3** (embedded copy above).

        **Verify contract (per goal):**
        ```bash
        python3 scripts/verify_convention.py <path> --json
        ```
        Exit 0 = clean. Exit code = min(1, len(violations)). Output is raw JSON array — NOT a wrapper object. Per-goal bizcode check: `python3 scripts/pattern_router.py --check-bizcode <new_bizcode>`.

        ---

        ## Iron Law

        When this skill is loaded, the agent **MUST** follow the goal lifecycle for all work:

        ```
        GOAL IRON LAW:
        ├─ Multi-module task (2+ independent entities)?
        │   ├─ YES → /cxssboot-goal add + /cxssboot-goal start
        │   └─ NO → /cxssboot-autopilot (single goal = single autopilot)
        │
        ├─ Goal dispatch active?
        │   ├─ YES → Each goal as independent autopilot task
        │   └─ NO → Start dispatch (/cxssboot-goal start)
        │
        └─ Run in progress?
            ├─ YES → Continue until all goals terminal
            └─ NO → Start new run (/cxssboot-goal add ...)
        ```

        **Required actions:**
        - ✅ Write `ledger.jsonl` on every state transition.
        - ✅ Run quality gate (`verify_convention.py` exit 0 + compile + bizcode) before marking goal complete.
        - ✅ Persist `goals.json` after every change (add, start, complete, retry, cancel).
        - ✅ Regenerate `manifest.md` after every `goals.json` write.
        - ✅ Dispatch each goal as a complete autopilot task (Expand→Generate→Verify→Fix→Complete).
        - ✅ Only declare run complete when ALL goals are in terminal status.

        **Prohibited actions:**
        - ❌ Skipping verification because "autopilot already verified".
        - ❌ Declaring run done with goals still `pending` or `in_progress`.
        - ❌ Inventing API methods or script flags. `pattern_router.py` has no `--goal` or `--multi-goal` flag.
        - ❌ Writing `run_completed` to ledger before all goals are terminal.
        - ❌ Bypassing the stop-hook check (read goals.json, verify all terminal, verify ledger final entry).
        - ❌ Using `verify_convention.py` as a wrapper — the output is raw JSON array, NOT `{"status": "clean", ...}`.

        **Stop-hook enforcement:**
        Before emitting any "completion" signal for the run, the agent MUST:
        1. Read `.hermes/agents/cxssboot/goals/{run_id}/goals.json`.
        2. Verify EVERY goal `status ∈ {complete, failed, blocked, cancelled}`.
        3. Verify NO goal has `status ∈ {pending, in_progress, verify}`.
        4. Verify final `ledger.jsonl` entry is `run_completed`.

        If ANY condition fails, the agent MUST continue dispatching or report unfinished goals to the user.

        ---

        ## Sub-commands

        ### `/cxssboot-goal add "<task_description>"`

        Creates new run if none active. Parses task for module+entity, appends goal with `status: "pending"`, writes `goal_added` to ledger, regenerates `manifest.md`.

        ```
        /cxssboot-goal add "在 kb 模块新增 KbTag 的完整 CRUD"
        ✅ Goal G001 added: 新增 KbTag 完整 CRUD (module: kb, status: pending)
        ```

        ### `/cxssboot-goal list`

        Lists all goals in current run.

        ```
        Run: r-abc123 | Goals: 3 | Complete: 1 | Active: 1 | Pending: 1
        ├─ [G001] ✅ complete  — 新增 KbTag 完整 CRUD (kb, 1 attempt)
        ├─ [G002] 🔄 in_progress — 新增 KbCategory 完整 CRUD (kb, ses_abc)
        └─ [G003] ⏳ pending  — 新增 SysConfig 完整 CRUD (system)
        ```

        ### `/cxssboot-goal start`

        Dispatches ALL pending goals sequentially. After each goal completes/fails/blocked, proceeds to next. When all terminal → Phase 5 (Complete Run).

        ### `/cxssboot-goal next`

        Dispatches exactly ONE pending goal. Stops after — no auto-advance.

        ### `/cxssboot-goal status`

        Shows current run status with per-goal detail.

        ```
        Run: r-abc123 | Created: 2026-06-30T08:00:00Z | Active goal: G002
        ├─ Goals: 3 (1 complete, 1 in_progress, 1 pending)
        │   ├─ [G001] ✅ complete  — 新增 KbTag 完整 CRUD
        │   ├─ [G002] 🔄 in_progress — 新增 KbCategory 完整 CRUD
        │   └─ [G003] ⏳ pending  — 新增 SysConfig 完整 CRUD
        └─ Ledger entries: 4
        ```

        ### `/cxssboot-goal resume`

        Resume from last checkpoint. Reads `goals.json`, finds first non-terminal goal, continues dispatch. If `in_progress` goal has `autopilot_session_id`, attempts autopilot resume first. No active run → "Use /cxssboot-goal add to begin."

        ```
        /cxssboot-goal resume
        ✅ Resumed run r-abc123. Active goal: G002 (in_progress). Dispatching...
        ```

        ### `/cxssboot-goal cancel`

        Cancels run: sets all non-terminal goals to `cancelled`, writes `goal_cancelled` + `run_completed` to ledger. Does NOT delete artifacts (preserves audit trail).

        ### `/cxssboot-goal complete <id>`

        Manually marks goal complete (use after manual fix). Writes `goal_completed` to ledger. If all goals now terminal → writes `run_completed`.

        ### `/cxssboot-goal retry <id>`

        Re-dispatches a failed/blocked goal. Increments `attempts`, clears `blocker_id`, resets to `in_progress`, dispatches as autopilot (Phase 3). Only valid for goals in `{failed, blocked}`.

        ---

        ## Error Handling

        | Error | Action | Recovery |
        |-------|--------|----------|
        | Autopilot session lost | Re-dispatch goal as new autopilot task | Previous `autopilot-state.json` may be orphaned |
        | Verify gate fail (attempt 1-2) | Goal stays `failed`; run `/cxssboot-goal retry <id>` | Tip: `/cxssboot-loop start "<task>"` for iterative fix |
        | Verify gate fail (attempt 3/3) | Goal stays `failed`; manual fix required | Fix code, then `/cxssboot-goal complete <id>` |
        | Blocked goal (dependency) | Complete blocker goal first, then retry | Reorder goals via `goals.json` if needed |
        | Missing artifacts (`goals.json`) | Create new run with `/cxssboot-goal add` | Previous run state lost |

        ---

        ## Configuration

        ### Run Artifacts

        | File | Purpose | Managed By |
        |------|---------|------------|
        | `goals.json` | Goal state machine (all goals + status + evidence) | `/cxssboot-goal` (every operation) |
        | `manifest.md` | Human-readable run summary | `/cxssboot-goal` (regenerated on write) |
        | `ledger.jsonl` | Append-only audit trail | `/cxssboot-goal` (every state transition) |

        ### Related Configuration Files

        | File | Purpose | Managed By |
        |------|---------|------------|
        | `.hermes/agents/cxssboot/ctx.txt` | Generated convention context | `/cxssboot-autopilot` (Stage 1) |
        | `.hermes/agents/cxssboot/autopilot-state.json` | Per-goal autopilot state | `/cxssboot-autopilot` |
        | `.hermes/agents/cxssboot/caveman.conf` | Context injection depth | `/cxssboot-caveman` |
        | `.hermes/agents/cxssboot/super.conf` | Reasoning depth | `scripts/pattern_router.py --super-set` |
        | `.hermes/agents/cxssboot/loop-state.json` | Per-goal verification loop state | `/cxssboot-loop` |

        ### Environment Variables

        | Variable | Purpose | Default |
        |----------|---------|---------|
        | `CXSSBOOT_GOAL_MAX_ATTEMPTS` | Max retry attempts per goal | `3` |
        | `CXSSBOOT_GOAL_RUN_DIR` | Override run artifacts directory | `.hermes/agents/cxssboot/goals/` |
        | `CXSSBOOT_GOAL_AUTO_START` | Auto-start dispatch on add | `false` |
        | `CXSSBOOT_GOAL_LEDGER_MAX_ENTRY_KB` | Max ledger entry size | `1` |

        **Max attempts per goal:** `CXSSBOOT_GOAL_MAX_ATTEMPTS` (default 3). Goals auto-fail on 3rd failed verification. Agent MUST increment `attempts` on each retry; leave as `failed` when exhausted; report "Manual fix required."

        ---

        ## References

        - **Parent SKILL:** `SKILL.md` — Complete cxssboot-backend architectural DNA and conventions
        - **Autopilot SKILL:** `cxssboot-autopilot/SKILL.md` — 5-stage autonomous pipeline (each goal dispatches as autopilot)
        - **Loop SKILL:** `cxssboot-loop/SKILL.md` — Verify+Fix iteration engine (post-autopilot verification)
        - **Team SKILL:** `cxssboot-team/SKILL.md` — Multi-agent parallel generation (used within autopilot)
        - **Caveman Command:** `cxssboot-caveman/SKILL.md` — Context injection depth control
        - **Pattern Router:** `scripts/pattern_router.py` — Intent matching + context generation
        - **Verification Script:** `scripts/verify_convention.py` — 12 automated convention checks (exit 0 = clean, raw JSON array output)
        - **Code Templates:** `references/code-templates.md` — Exact templates for all Java layers
        - **Naming Dictionary:** `references/naming-dictionary.md` — Complete naming conventions
    - name: cxssboot-lazy
      description: "Control lazy intensity for AI code generation — switch between lite/full/ultra lazy levels (YAGNI / standard ladder / extremist). Orthogonal to cxssboot-caveman (which controls context-depth). Trigger: '/cxssboot-lazy', 'set lazy', 'lazy level', '懒人档', '切换懒人档', 'YAGNI mode', '懒人梯档位'."
      instructions: |
        ---
        name: cxssboot-lazy
        description: "Control lazy intensity for AI code generation — switch between lite/full/ultra lazy levels (YAGNI / standard ladder / extremist). Orthogonal to cxssboot-caveman (which controls context-depth). Trigger: '/cxssboot-lazy', 'set lazy', 'lazy level', '懒人档', '切换懒人档', 'YAGNI mode', '懒人梯档位'."
        version: 1.0.0
        platforms: [linux, macos]
        metadata:
          tags: [cxssboot, lazy, intensity, yagni, prompt-optimization]
        ---

        # cxssboot-lazy — Lazy Intensity Control

        When invoked via `/cxssboot-lazy`, set the default lazy intensity level for AI code generation in cxssboot projects.

        **与 cxssboot-caveman 正交**：
        - caveman 控制**上下文注入深度**（多少层模板被注入 prompt）
        - lazy 控制**生成行为懒惰程度**（AI 写代码时多严格走懒人梯）

        两者独立组合，例如 `caveman=minimal + lazy=ultra` = 最小上下文 + 极端 YAGNI（适合 POC）。

        ---

        ## 执行流程

        ```
        /cxssboot-lazy <level> 被调用
          │
          ├─ 参数: lite | full | ultra | off
          │
          ├─ Step 1: 验证参数
          │     有效值: lite / full / ultra / off
          │     无参数: 显示当前默认值和可用选项
          │
          ├─ Step 2: 持久化设置（v4.1 实现，v4.0.0 仅 session-scoped）
          │     未来: python3 scripts/pattern_router.py --lazy-set <level>
          │     写入 .hermes/agents/cxssboot/lazy.conf
          │     v4.0.0 现状: in-context state，session 内持续生效
          │
          └─ Step 3: 确认
                显示当前档位 + 该档行为契约
        ```

        ---

        ## 档位说明

        | Level | 行为 | 适用场景 | 命令 |
        |-------|------|---------|------|
        | `lite` | 生成被要求的，一句话指出更懒的备选，用户选 | 企业生产代码、明确需求 | `/cxssboot-lazy lite` |
        | `full` | **默认**。梯子强制执行。原生/复用优先。最短 diff + 最短说明 | 标准 CRUD、重构、bug 修复 | `/cxssboot-lazy full` 或不指定 |
        | `ultra` | YAGNI 极端。先删后加。挑战需求本身，但守红线 | POC、原型、内部工具、技术债清理 | `/cxssboot-lazy ultra` |
        | `off` | 完全关闭懒人梯，退回 v3 行为 | 调试 v4 改造影响、对比基线 | `/cxssboot-lazy off` |

        ### lite — 需求驱动

        > 用户说"加 X 字段"，就加 X 字段。但同时一句话指出更懒的备选。

        ```
        用户: "在 {Entity}DO 加一个 status 字段，加 enum"
        AI (lite):
          - 加 status 字段 + StatusEnum（按用户要求）
          - 一句话: "已加 StatusEnum。如果 status 只有 2-3 个值且不参与 RPC，
                    直接用 Integer + 常量注释可省一个文件。需要改吗？"
        ```

        ### full — 默认强制梯子

        > 读完代码 → 爬梯子 → 取第 1 个成立梯级 → 写最短可行 diff

        ```
        用户: "在 {Entity}DO 加一个 status 字段，加 enum"
        AI (full):
          - 先 grep: the current project 已有 StatusEnum？
          - 已有 StatusEnum (ENABLED/DISABLED) → 复用，不新建
          - Entity 加 Integer status + 中文注释
          - VO 加对应字段
          - 输出: "复用 StatusEnum（梯级 2）。Entity+VO 加字段。
                  skipped: StatusEnum 新文件。add when: 出现 ≥3 个项目特有状态。"
        ```

        ### ultra — YAGNI 极端

        > 先删后加。挑战需求。但红线永在。

        ```
        用户: "给 {Entity} 加一个缓存层"
        AI (ultra):
          - 先问: "QPS 数据？没数据 → 不加。JetCache @Cached 是一行，
                  手写 TTL 缓存类是 bug farm。你确定要自建？"
          - 用户坚持 → 转 full 行为
          - 用户改主意 → 一行 @Cached 搞定，或什么都不做
        ```

        ---

        ## 企业红线（ultra 不可挑战）

        **❌ ultra 永不质疑**（即 AI 不能说"真的需要 X 吗"）：

        - 多租户隔离（`tenantId` 过滤）
        - 软删除（`deleted` 过滤）
        - 鉴权（`@PreAuthorize` / RBAC / 权限旁路禁止）
        - 事务（`@Transactional(rollbackFor = Exception.class)`）
        - 中文注释（public class/method）
        - Jakarta 校验（`@Valid`）
        - `@PostMapping` + `CommonResult<T>` 协议
        - Entity → `BaseDO` 继承
        - `CopyUtil.copy` 使用
        - Long ID `@JsonFormat(shape = STRING)`

        **✅ ultra 可以挑战**：

        - "真的需要新建 enum 吗？"（已有 `StatusEnum`）
        - "真的需要事件驱动吗？"（同步调用够用）
        - "真的需要 MQ 吗？"（同进程事件够用）
        - "真的需要新建 VO 吗？"（Entity 字段直接返回也行）
        - "真的需要 7 层吗？"（小工具 3 层够）
        - "真的需要缓存吗？"（先 profile）
        - "真的需要抽象层吗？"（只有一个实现）
        - "真的需要配置化吗？"（值从不变化）

        ---

        ## 组合矩阵（caveman × lazy）

        | caveman | lazy | 效果 |
        |---------|------|------|
        | `full` | `full` | **默认**：完整模板上下文 + 标准懒人梯 |
        | `minimal` | `ultra` | 最小上下文 + 极端 YAGNI → 快速 POC |
        | `medium` | `lite` | 中等上下文 + 需求驱动 → 常规企业迭代 |
        | `full` | `ultra` | 完整上下文 + YAGNI 极端 → 技术债清理（看到全貌后激进删减） |
        | `minimal` | `off` | 最小上下文 + 无梯子 → 调试 v4 改造影响 |

        ---

        ## 使用示例

        ```
        用户: /cxssboot-lazy ultra
        AI: ✅ Lazy intensity set to: ultra (session-scoped, v4.0.0)
            行为契约：
            - 先删后加，YAGNI 极端
            - 挑战需求"真的需要 X 吗？" 但守红线
            - 10 项企业红线永不质疑（多租户/软删除/鉴权/事务/中文注释/...）
            适用：POC、原型、技术债清理
            退回：/cxssboot-lazy full 或 /cxssboot-lazy off

        用户: /cxssboot-lazy
        AI: 🪜 Current lazy intensity: full (default)
            可用: lite | full | ultra | off
            使用 /cxssboot-lazy <level> 切换
            与 /cxssboot-caveman <level> 正交组合

        用户: /cxssboot-lazy off
        AI: ✅ Lazy intensity: OFF（退回 v3 行为，不爬懒人梯）
            重新启用：/cxssboot-lazy full（或 lite / ultra）
        ```

        ---

        ## 一次性覆盖（不修改 session 默认值）

        在 prompt 里直接指定，不影响后续：

        ```
        "用 ultra 档帮我看下这个 Controller，能不能砍掉一半代码"
        "这次切到 lite，我明确要 7 层全套，不用提示备选"
        ```

        ---

        ## 持久化（v4.1 路线图，v4.0.0 未实现）

        v4.0.0：档位 session-scoped（session 内持续，session 结束回到默认 `full`）。

        v4.1 计划：

        ```bash
        python3 scripts/pattern_router.py --lazy-status           # 查询当前档位
        python3 scripts/pattern_router.py --lazy-set ultra        # 持久化到 lazy.conf
        python3 scripts/pattern_router.py --lazy-set full         # 恢复默认
        ```

        配置文件：`.hermes/agents/cxssboot/lazy.conf`（与 `caveman.conf` 同目录）。

        `prompts/cxssboot-executor.md` 里的 `{lazy_level}` 占位符将由 `pattern_router.py` 在注入 prompt 时替换。

        ---

        ## 异常处理

        | 情况 | 行为 |
        |------|------|
        | 无效档位（如 `/cxssboot-lazy extreme`） | 报错，显示可用选项（lite/full/ultra/off） |
        | 无参数（`/cxssboot-lazy`） | 显示当前档位 + 帮助 + 组合矩阵 |
        | `lazy.conf` 不存在 | 使用默认值 `full`，不报错 |
        | 用户说 "stop lazy" / "normal mode" | 等价于 `/cxssboot-lazy off` |

        ---

        ## 与其他 skill 的关系

        | Skill | 控制轴 | 正交? |
        |-------|--------|-------|
        | `cxssboot-backend`（主） | 加载完整架构 DNA | — |
        | `cxssboot-caveman` | 上下文注入深度（full/medium/minimal） | ✅ 正交 |
        | `cxssboot-lazy`（本 skill） | 生成行为懒惰程度（lite/full/ultra/off） | ✅ 正交 |
        | `cxssboot-review` | 代码审查（永远严格，不受 lazy 影响） | 独立 |
        | `cxssboot-autopilot` / `-loop` / `-goal` / `-team` | 工作流编排 | 独立 |

        ---

        ## 设计来源

        - cxssboot-backend v4.0.0 spec §2 Intensity Levels：`docs/superpowers/specs/2026-07-20-cxssboot-backend-ponytail-optimization-design.md`
        - cxssboot-backend v4.0.0 哲学层：`references/philosophy.md` (§2 Intensity Levels)
    - name: cxssboot-loop
      description: PRD-driven verification loop for cxssboot backend code generation. Defines acceptance criteria (verify_convention.py 0 violations + compile + bizcode check), generates code, verifies, fixes, and iterates until all gates pass. Max 10 iterations. Integrates with /cxssboot-caveman for context depth and reads the configured reasoning depth.
      instructions: |
        ---
        name: cxssboot-loop
        description: "PRD-driven verification loop for cxssboot backend code generation. Defines acceptance criteria (verify_convention.py 0 violations + compile + bizcode check), generates code, verifies, fixes, and iterates until all gates pass. Max 10 iterations. Integrates with /cxssboot-caveman for context depth and reads the configured reasoning depth."
        version: 1.0.0
        author: Hermes Agent
        license: MIT
        metadata:
          hermes:
            tags: [cxssboot, backend, java, verification, loop, code-generation, quality-gate]
            related_skills: [cxssboot-backend, cxssboot-caveman, cxssboot-autopilot, cxssboot-goal]
        ---

        # cxssboot-loop — PRD-Driven Verification Loop

        > **主文档:** `SKILL.md` §19 Super Mode — 完整五维推理协议、正交矩阵
        > **互补系统:** `/cxssboot-caveman` 控制输出风格，`super.conf` 控制推理深度。两者正交，可组合。

        When invoked via `/cxssboot-loop`, activate the PRD-driven verification loop for cxssboot backend code generation. The loop defines acceptance criteria, generates code, runs verification, fixes violations, and iterates until ALL gates pass or the iteration budget is exhausted.

        ---

        ## Quick Start

        ```bash
        # Start a verification loop for a specific task
        /cxssboot-loop start "在 kb 模块新增 KbTag 的完整 CRUD"

        # Check loop status
        /cxssboot-loop status

        # Cancel an active loop
        /cxssboot-loop cancel
        ```

        **One-liner equivalent:**
        ```bash
        python3 scripts/pattern_router.py "在 kb 模块新增 KbTag 的完整 CRUD" --module kb --loop
        ```

        ---

        ## Loop Phases

        ```
        /cxssboot-loop start "<task>"
          │
          ├─ Phase 1: INIT
          │     ├─ Parse task description
          │     ├─ Load caveman.conf (context depth)
          │     ├─ Load super.conf (reasoning depth)
          │     ├─ Initialize loop-state.json
          │     └─ Define acceptance criteria (verification gate)
          │
          ├─ Phase 2: GENERATE
          │     ├─ Route task through pattern_router.py
          │     ├─ Inject context at configured caveman level
          │     ├─ Activate super mode if configured
          │     └─ Generate code via AI tool delegation
          │
          │     ### Claude Code
          │     claude -p "<task>" --append-system-prompt-file .hermes/agents/cxssboot/ctx.txt --allowedTools 'Read,Write,Edit,Bash' --max-turns 20
          │
          │     ### OpenCode
          │     opencode run --thinking "Context: $(cat .hermes/agents/cxssboot/ctx.txt)
          │
          │     Task: <task>"
          │
          │     ### Codex
          │     codex exec --full-auto "Constraints: $(cat .hermes/agents/cxssboot/ctx.txt)
          │
          │     Task: <task>"
          │
          ├─ Phase 3: VERIFY
          │     ├─ Run verify_convention.py --json
          │     ├─ Parse violations (CHK01-CHK12)
          │     ├─ Run bizcode collision check
          │     └─ Run mvn compile (or gradle build)
          │
          ├─ Phase 4: FIX
          │     ├─ Categorize violations by severity
          │     ├─ Generate minimal fixes (surgical changes)
          │     ├─ Re-run verify_convention.py after each fix batch
          │     └─ Update loop-state.json with current violations
          │
          ├─ Phase 5: REPEAT
          │     ├─ iteration < max_iterations?
          │     │     YES → return to Phase 2 (GENERATE)
          │     │     NO → Phase 6 (FALLBACK)
          │     └─ violations == 0?
          │           YES → Phase 6 (COMPLETE)
          │
          └─ Phase 6: COMPLETE / FALLBACK
                ├─ COMPLETE: All gates green, report success
                └─ FALLBACK: Max iterations reached, escalate to human
        ```

        ---

        ## Loop State Machine

        Loop state is persisted to `.hermes/agents/cxssboot/sessions/{session_id}/loop-state.json` (legacy fallback: `.hermes/agents/cxssboot/loop-state.json`, read-only for resume):

        ```json
        {
          "active": true,
          "iteration": 3,
          "max_iterations": 10,
          "task_description": "在 kb 模块新增 KbTag 的完整 CRUD",
          "phase": "verify",
          "current_violations": [
            {
              "check": "CHK03",
              "file": "src/main/java/com/cxssboot/kb/controller/KbTagController.java",
              "line": 15,
              "message": "Missing @Valid on @RequestBody",
              "severity": "HIGH"
            }
          ],
          "session_id": "ses_abc123",
          "started_at": "2026-06-30T04:00:00Z",
          "last_verified_at": "2026-06-30T04:02:30Z"
        }
        ```

        **State transitions:**
        - `init` → `generate` → `verify` → `fix` → `verify` → ... → `complete` | `fallback`
        - `cancel` → `cancelled` (immediate termination, cleanup)

        ---

        ## Verification Gate

        All checks must pass (exit 0) before declaring completion:

        > **NOTE:** The real `verify_convention.py --json` contract: exit 0 = clean (empty JSON array). Exit code = min(1, len(violations)).

        ---

        ### 0. TDD Cycle Gate (RED→GREEN→REFACTOR)

        **Before generation**, the loop MUST plan TDD cycles:

        | Step | Action | Gate |
        |------|--------|------|
        | RED | Write failing test for each new Service method | Test compiles but fails |
        | GREEN | Generate minimal implementation | Test passes |
        | REFACTOR | verify_convention.py + optimize | 0 violations + test still passes |

        **TDD 验证命令**:
        ```bash
        # 验证 RED 阶段（测试文件存在且编译通过）
        mvn test-compile -pl cxssboot-module-{module} -am

        # 验证 GREEN 阶段（全部测试通过）
        mvn test -pl cxssboot-module-{module} -am
        ```

        ---

        ### 1. Convention Checks (verify_convention.py — 14 automated checks)

        | Check | Code | Description | Severity |
        |-------|------|-------------|----------|
        | Soft-delete filter | CHK01 | `.eq(DO::getDeleted, DeleteEnum.NOT_DELETE.getCode())` on every query | HIGH |
        | Multi-tenant filter | CHK02 | `.eq(DO::getTenantId, SecurityUtil.getTenantId())` on every query | HIGH |
        | Jakarta validation | CHK03 | `jakarta.validation.constraints.*` imports only (no javax) | HIGH |
        | @PostMapping only | CHK04 | No GET/PUT/DELETE mappings | HIGH |
        | Entity extends BaseDO | CHK05 | All entities extend `BaseDO` | HIGH |
        | @Valid on RequestBody | CHK06 | `@Valid` present on every `@RequestBody` | HIGH |
        | CommonResult<T> | CHK07 | Controller returns `CommonResult<T>` | HIGH |
        | CopyUtil usage | CHK08 | No `BeanUtils.copyProperties`; use `CopyUtil.copy()` | MEDIUM |
        | @JsonFormat on Long IDs | CHK09 | Long IDs annotated with `@JsonFormat(shape = STRING)` | MEDIUM |
        | @Transactional rollbackFor | CHK10 | `@Transactional(rollbackFor = Exception.class)` on mutations | HIGH |
        | Import order | CHK11 | Java → Spring → Third-party → Common → Module | LOW |
        | No javax imports | CHK12 | Zero `javax.*` imports | HIGH |
        | Chinese comments | CHK13 | Public classes/methods have Chinese Javadoc; key logic has inline comments | HIGH |
        | Test file presence | CHK14 | *ServiceImpl has *ServiceImplTest; *Controller has *IntegrationTest | HIGH |


        **Command:**
        ```bash
        python3 scripts/verify_convention.py src/main/java/com/cxssboot/<module>/ --json
        ```

        **Expected output (clean):**
        ```json
        {"status": "clean", "violations": [], "files_checked": 12}
        ```

        **Expected output (violations):**
        ```json
        {
          "status": "violations_found",
          "violations": [
            {
              "check": "CHK03",
              "file": "src/main/java/com/cxssboot/kb/controller/KbTagController.java",
              "line": 15,
              "message": "Missing @Valid on @RequestBody",
              "severity": "HIGH"
            }
          ],
          "files_checked": 12
        }
        ```

        ### 2. Bizcode Collision Check

        ```bash
        python3 scripts/pattern_router.py --check-bizcode <new_bizcode>
        ```

        **Requirement:** No collision with existing bizcodes in `data/bizcodes.csv`.

        ### 3. Test Gate

        ```bash
        # Unit tests must pass (GREEN phase)
        mvn test -pl cxssboot-module-<module> -am
        ```

        **Requirement:** Exit 0, no test failures.

        ### 4. Compile Check

        ```bash
        # Maven
        mvn compile -pl cxssboot-module-<module> -am -q
        ```

        **Requirement:** Exit 0, no compilation errors.

        ---

        ## Integration with Caveman/Super
        ### Caveman Integration (Context Depth)

        **Read from:** `.hermes/agents/cxssboot/caveman.conf`

        ```json
        {
          "default_level": "medium",
          "updated_at": "2026-06-30T04:00:00Z"
        }
        ```

        **Effect on loop:**
        - `full` → All layers included in context injection (Event, Enum, PageVO, StatusRequest)
        - `medium` → Skip Event, Enum, PageVO, StatusRequest (core layers only)
        - `minimal` → Controller, Service, ServiceImpl, Entity, Mapper, VO only

        **Command to check/set:**
        ```bash
        python3 scripts/pattern_router.py --caveman-status
        python3 scripts/pattern_router.py --caveman-set <level>
        ```

        ### Super Integration (Reasoning Depth)

        **Read from:** `.hermes/agents/cxssboot/super.conf`

        ```json
        {
          "mode": "surface",
          "updated_at": "2026-06-30T04:00:00Z"
        }
        ```

        **Effect on loop:**
        - `surface` → Standard reasoning (default, faster)
        - `deep` → Five-dimension deep reasoning (business correctness, concurrency safety, data consistency, scalability, observability)

        **Command to check/set:**
        ```bash
        python3 scripts/pattern_router.py --super-status
        python3 scripts/pattern_router.py --super-set <mode>
        ```

        ### Combined Effect

        | Caveman | Super | Use Case |
        |---------|-------|----------|
        | full | surface | New module, complex feature (default) |
        | medium | surface | Standard CRUD, quick iteration |
        | minimal | surface | POC, scaffolding |
        | full | deep | Security-critical code, complex refactoring |
        | medium | deep | Standard CRUD with deep verification |
        | minimal | deep | POC with quality gate |

        ---

        ## Iteration Budget & Fallback

        ### Max Iterations: 10

        The loop will iterate up to 10 times. After each iteration:

        1. **Check violations count:**
           - `violations == 0` → COMPLETE (success)
           - `violations > 0` → Continue to next iteration (if budget remains)

        2. **Check iteration count:**
           - `iteration < 10` → Continue loop
           - `iteration == 10` → FALLBACK (human intervention required)

        ### Fallback Protocol

        When max iterations is reached with remaining violations:

        ```
        FALLBACK TRIGGERED
        ├─ Iteration: 10/10
        ├─ Remaining violations: 3
        │   ├─ CHK03: Missing @Valid on @RequestBody (HIGH)
        │   ├─ CHK09: Missing @JsonFormat on Long ID (MEDIUM)
        │   └─ CHK11: Import order violation (LOW)
        ├─ Action: Escalate to human
        └─ Output: loop-state.json + violation report + suggested fixes
        ```

        **Human intervention required:**
        1. Review remaining violations in `.hermes/agents/cxssboot/loop-state.json`
        2. Apply manual fixes or adjust acceptance criteria
        3. Re-run loop with `/cxssboot-loop start "<task>"` or resume from last iteration

        ---

        ## Sub-commands

        ### `/cxssboot-loop start "<task_description>"`

        Start a new verification loop.

        **Arguments:**
        - `task_description` (required): Natural language description of the code generation task

        **Behavior:**
        1. Initialize loop-state.json with task description
        2. Set iteration = 0, max_iterations = 10
        3. Begin Phase 1 (INIT)
        4. Enter loop: GENERATE → VERIFY → FIX → REPEAT

        **Example:**
        ```
        /cxssboot-loop start "在 kb 模块新增 KbTag 的完整 CRUD"
        ```

        ### `/cxssboot-loop status`

        Show current loop status.

        **Output:**
        ```
        Loop Status: ACTIVE
        ├─ Task: 在 kb 模块新增 KbTag 的完整 CRUD
        ├─ Iteration: 3/10
        ├─ Phase: verify
        ├─ Violations: 1 (CHK03: Missing @Valid on @RequestBody)
        ├─ Started: 2026-06-30T04:00:00Z
        └─ Last verified: 2026-06-30T04:02:30Z
        ```

        **If no active loop:**
        ```
        No active loop. Use /cxssboot-loop start "<task>" to begin.
        ```

        ### `/cxssboot-loop cancel`

        Cancel the active loop immediately.

        **Behavior:**
        1. Set `active: false` in loop-state.json
        2. Set `phase: "cancelled"`
        3. Clean up temporary files (if any)
        4. Report cancellation to user

        **Example:**
        ```
        /cxssboot-loop cancel
        ✅ Loop cancelled. Iteration 3/10, 1 remaining violation.
        ```

        ---

        ## Iron Law

        When this skill is loaded, the agent **MUST NOT** declare completion until the verification gate is fully green:

        ```
        VERIFICATION GATE (ALL MUST PASS):
        ├─ [ ] verify_convention.py --json → status: "clean" (0 violations)
        ├─ [ ] bizcode collision check → no collisions
        ├─ [ ] mvn compile → exit 0
        └─ [ ] iteration count < 10
        ```

        **Prohibited actions (will trigger loop continuation or fallback):**
        - ❌ Declaring "done" with violations remaining
        - ❌ Skipping verify_convention.py because "it's probably fine"
        - ❌ Stopping at iteration 5/10 because "it's close enough"
        - ❌ Ignoring CHK01/CHK02 (soft-delete/tenant) because "they're minor"
        - ❌ Declaring success without running the actual verification commands

        **Required actions:**
        - ✅ Run `python3 scripts/verify_convention.py <path> --json` after EVERY code generation
        - ✅ Parse the JSON output and check `status == "clean"`
        - ✅ Fix ALL violations before proceeding to next iteration
        - ✅ Re-run verification after each fix batch
        - ✅ Only declare completion when ALL gates pass

        **Stop-hook enforcement:**
        Before emitting any "completion" signal, the agent MUST:
        1. Read `.hermes/agents/cxssboot/loop-state.json`
        2. Verify `active == true` and `phase == "complete"`
        3. Confirm `current_violations` array is empty
        4. Confirm `iteration < max_iterations`

        If ANY of these conditions fail, the agent MUST continue the loop or trigger fallback.

        ---

        ## Formal Stop-Hook Enforcement

        ```
        ┌─────────────────────────────────────────────────────────────┐
        │                    STOP-HOOK GATE                           │
        ├─────────────────────────────────────────────────────────────┤
        │  Before emitting ANY "completion" signal, verify:           │
        │                                                             │
        │  1. loop-state.json exists and active == true               │
        │  2. phase == "complete"                                     │
        │  3. current_violations array is empty                       │
        │  4. iteration < max_iterations                              │
        │                                                             │
        │  If ANY check fails → CONTINUE LOOP or FALLBACK             │
        │  If ALL pass → emit completion signal                       │
        └─────────────────────────────────────────────────────────────┘
        ```

        **State path:** `.hermes/agents/cxssboot/sessions/{session_id}/loop-state.json`  
        **Legacy fallback:** `.hermes/agents/cxssboot/loop-state.json` (read-only resume)

        **Stale state TTL:** 2 hours. If `last_verified_at` is older than 2 hours, treat state as stale and re-verify from scratch.

        **Cancel detection:** If `phase == "cancelled"` or `active == false`, immediately halt all work and report cancellation to user.

        ---

        ## Configuration

        ### Loop State File

        **Location:** `.hermes/agents/cxssboot/loop-state.json`

        **Created by:** `/cxssboot-loop start` (Phase 1: INIT)

        **Updated by:** Each loop iteration (Phase 3: VERIFY, Phase 4: FIX)

        **Deleted by:** `/cxssboot-loop cancel` or loop completion

        ### Related Configuration Files

        | File | Purpose | Managed By |
        |------|---------|------------|
        | `.hermes/agents/cxssboot/caveman.conf` | Context injection depth | `/cxssboot-caveman` |
        | `.hermes/agents/cxssboot/super.conf` | Reasoning depth | `scripts/pattern_router.py --super-set` |
        | `.hermes/agents/cxssboot/loop-state.json` | Loop state | `/cxssboot-loop` |

        ### Environment Variables

        | Variable | Purpose | Default |
        |----------|---------|---------|
        | `CXSSBOOT_LOOP_MAX_ITERATIONS` | Override max iterations | `10` |
        | `CXSSBOOT_LOOP_VIOLATION_LIMIT` | Stop if violations exceed this count | `50` |
        | `CXSSBOOT_LOOP_AUTO_FIX` | Enable automatic fix generation | `true` |

        ---

        ## Error Handling

        ### verify_convention.py Not Found

        ```
        ERROR: verify_convention.py not found at scripts/verify_convention.py
        ├─ Action: Run from cxssboot-backend root directory
        └─ Fallback: Manual verification against §13 checklist
        ```

        ### Pattern Router Failure

        ```
        ERROR: pattern_router.py execution failed
        ├─ Action: Check Python environment, verify scripts/ directory exists
        └─ Fallback: Manual code generation with convention context
        ```

        ### Compile Failure

        ```
        ERROR: mvn compile failed (exit code 1)
        ├─ Action: Review compilation errors, fix syntax/type errors
        └─ Note: Compile errors do NOT count as convention violations
        ```

        ### Max Iterations Reached

        ```
        FALLBACK: Max iterations (10) reached with remaining violations
        ├─ Remaining violations: 3
        ├─ Action: Human intervention required
        └─ Next step: Review loop-state.json, apply manual fixes, re-run loop
        ```

        ---

        ## Examples

        ### Example 1: Successful Loop (3 iterations)

        ```
        /cxssboot-loop start "在 kb 模块新增 KbTag 的完整 CRUD"

        [Iteration 1]
        ├─ GENERATE: Code generated via pattern_router.py
        ├─ VERIFY: verify_convention.py → 5 violations
        │   ├─ CHK03: Missing @Valid (2 files)
        │   ├─ CHK09: Missing @JsonFormat (1 file)
        │   └─ CHK11: Import order (2 files)
        ├─ FIX: Applied fixes
        └─ REPEAT: iteration 2/10

        [Iteration 2]
        ├─ GENERATE: No changes needed (fix-only iteration)
        ├─ VERIFY: verify_convention.py → 1 violation
        │   └─ CHK11: Import order (1 file)
        ├─ FIX: Fixed import order
        └─ REPEAT: iteration 3/10

        [Iteration 3]
        ├─ GENERATE: No changes needed
        ├─ VERIFY: verify_convention.py → 0 violations ✅
        ├─ BIZCODE: No collisions ✅
        ├─ COMPILE: mvn compile → exit 0 ✅
        └─ COMPLETE: All gates green ✅
        ```

        ### Example 2: Fallback Triggered

        ```
        /cxssboot-loop start "在 system 模块新增 SysUser 的完整 CRUD"

        [Iteration 1-10]
        ├─ GENERATE: Code generated
        ├─ VERIFY: verify_convention.py → 2 persistent violations
        │   ├─ CHK01: Soft-delete filter missing in custom query
        │   └─ CHK02: Multi-tenant filter missing in custom query
        ├─ FIX: Attempted fixes (iterations 2-9)
        └─ REPEAT: iteration 10/10

        FALLBACK TRIGGERED
        ├─ Max iterations reached
        ├─ Remaining violations: 2 (CHK01, CHK02)
        ├─ Action: Human intervention required
        └─ Review: .hermes/agents/cxssboot/loop-state.json
        ```

        ---

        ## References

        - **Parent SKILL:** `SKILL.md` — Complete cxssboot-backend convention specification
        - **Verification Script:** `scripts/verify_convention.py` — 12 automated convention checks
        - **Pattern Router:** `scripts/pattern_router.py` — Intent matching + code generation
        - **Goal Command:** `cxssboot-goal/SKILL.md` — Multi-goal persistence workflow
        - **Caveman Command:** `cxssboot-caveman/SKILL.md` — Context injection depth control
        - **Code Templates:** `references/code-templates.md` — Exact templates for all Java layers
        - **Naming Dictionary:** `references/naming-dictionary.md` — Complete naming conventions
    - name: cxssboot-review
      description: 代码审查专用 skill。当用户要求审查 Java 代码、分析 git diff、跑 review pipeline 时使用。产出 severity-ranked findings + cxssboot 铁律符合性报告 + technical debt with upgrade path 清单。
      instructions: |
        ---
        name: cxssboot-review
        description: 代码审查专用 skill。当用户要求审查 Java 代码、分析 git diff、跑 review pipeline 时使用。产出 severity-ranked findings + cxssboot 铁律符合性报告 + technical debt with upgrade path 清单。
        version: 1.0.0
        author: Hermes Agent
        license: MIT
        platforms: [linux, macos, windows]
        metadata:
          hermes:
            tags: [cxssboot, review, code-review, java, spring-boot]
            related_skills: [cxssboot-backend, cxssboot-debugger]
        ---

        # cxssboot-review — 企业后端代码审查

        **作者/审查者分离**：本 skill 是审查者，不是作者。不要替被审查的代码"找理由"。

        ---

        ## 触发词

        "审查 / review / diff 分析 / PR review / 代码检查 / 符合性检查 / 查一下这块代码 / 帮我看下这个 PR"

        ---

        ## 决策树

        ```
        START: 用户请求 review
          │
          ├─ "审查某个文件/目录" (无 diff)
          │   → python3 scripts/verify_convention.py <path> --json
          │   → 手动 20-point checklist (references/20-point-checklist.md)
          │   → cxssboot: ceiling 注释扫描
          │
          ├─ "分析本次改动" (有 git diff)
          │   → qa/diff-analyzer.sh origin/master  (功能感知风险分析)
          │   → python3 scripts/verify_convention.py <path> --json
          │   → 20-point checklist
          │   → cxssboot: ceiling 注释扫描
          │
          ├─ "审查 PR"
          │   → 上述全跑 + 逐 commit 分析
          │   → 特别关注跨 commit 的累积影响
          │
          └─ "审查业务逻辑正确性"
              → 走 5 维深度推理（业务正确性、并发安全、数据一致性、可扩展性、可观测性） + 20-point checklist
        ```

        **脚本路径**：从 cxssboot-backend skill root 调用，即 `~/.claude/skills/cxssboot-backend/scripts/` 和 `~/.claude/skills/cxssboot-backend/qa/`。

        ---

        ## 输出格式

        对每个 finding：

        ```
        <severity>:<file>:<line>: <emoji> <问题>. <修复建议>.
        ```

        **severity 分级**：

        | Severity | 含义 | 示例 |
        |----------|------|------|
        | 🚨 CRITICAL | 安全/数据丢失/铁律违反 | 缺 `@PreAuthorize`、SQL 注入、RBAC 旁路 |
        | ⚠️ HIGH | 功能 bug / 性能瓶颈 / 数据完整性 | 缺软删除过滤、缺事务、N+1 查询 |
        | 💭 MEDIUM | 可维护性 / 命名 / 注释 | 命名不符规范、缺中文 Javadoc、魔法数 |
        | 💭 LOW | 风格 / 微优化 | Imports 顺序、未使用变量 |

        按 severity 排序输出（CRITICAL 先）。最多 1 句总评。**不要 feature tour**。

        ### 输出模板

        ```
        ## Review: <审查范围>

        ### 总评
        <一句话总结：N 个 findings (X CRITICAL / Y HIGH / Z MEDIUM / W LOW)>。

        ### Findings (按 severity 排序)

        🚨 CRITICAL:src/main/java/.../{Entity}Controller.java:42: ✋ 缺少 @PreAuthorize.
          加 `@PreAuthorize("@cxss.hasPermission('kb:tag:list')")`.

        ⚠️ HIGH:src/main/java/.../{Entity}ServiceImpl.java:78: LambdaQueryWrapper 缺软删除过滤.
          加 `.eq({Entity}DO::getDeleted, DeleteEnum.NOT_DELETE.getCode())`.

        💭 MEDIUM:src/main/java/.../{Entity}Controller.java:15: 缺中文 Javadoc.
          加 `/** 知识库模块 - 标签控制器 */`.

        ### Technical Debt with Upgrade Path

        （这是**独立于 findings** 的清单，标记的是有意识承担的简化，不是缺陷）

        - src/main/java/.../{Entity}ServiceImpl.java:120
          ceiling: 全局锁
          upgrade: 单机 QPS > 500 时改 per-tenant 锁

        - src/main/java/.../{Entity}ServiceImpl.java:145
          ceiling: O(n) 扫描
          upgrade: n > 10000 时加索引或改分页
        ```

        ---

        ## cxssboot: Ceiling 注释扫描规则

        对每个发现的 `// cxssboot: <ceiling>, <升级路径>` 注释：

        - **不当作 finding 报告**（这是已知 debt，不是缺陷）
        - **汇总为 "Technical Debt with Upgrade Path" 清单**，独立于 findings 输出
        - 每条包含：`file:line` / `ceiling` 描述 / `升级路径`

        详见主 skill `references/philosophy.md` (§3 Output Discipline)。

        ---

        ## 与主 skill 的关系

        - **共享脚本**：`verify_convention.py` / `qa/diff-analyzer.sh`（在 cxssboot-backend/scripts/ 和 qa/）
        - **共享铁律**：11 条 + §6.6 中文注释（在 cxssboot-backend/references/global-rules.md）
        - **独立**：触发词、输出格式、决策树
        - **不依赖**主 SKILL.md 内容——只依赖共享脚本和共享铁律 reference

        ---

        ## 不做什么

        - **不改代码**（除非用户明确说"顺便改一下"）——审查者分离
        - **不写 design doc**（那是 brainstorming/writing-plans 的活）
        - **不做 debug**（那是 cxssboot-debugger 的活；需要时转交）
        - **不默认做 5 维深度推理**（仅在用户要求审查业务逻辑正确性时使用）

        ---

        ## 强度档

        继承主 skill 的 lazy 档（`  /cxssboot-lazy lite|full|ultra`）。**review 本身不受 lazy 档影响——审查永远严格**。

        但 review 输出的 prose 遵守输出纪律：findings + 1 句总评，不写 feature tour，不写长篇分析报告（除非用户明确要 walkthrough）。

        ---

        ## 引用

        - 20-point checklist: `references/20-point-checklist.md`
        - diff-analyzer 使用: `references/diff-analysis.md`
        - TDD seam testing: `references/tdd-seam-testing.md`
        - 主 skill 铁律: `../references/global-rules.md`
        - 主 skill 哲学层（output discipline）: `../references/philosophy.md` (§3)
    - name: cxssboot-setup
      description: "Initialize cxssboot-backend SKILL and apply three-layer prompt injection (CLAUDE.md + SKILL.md triggers + settings.json) for the current cxssboot project. Trigger: '/cxssboot-setup', 'setup cxssboot', '初始化cxssboot规范', '安装cxssboot三层注入'."
      instructions: |
        ---
        name: cxssboot-setup
        description: "Initialize cxssboot-backend SKILL and apply three-layer prompt injection (CLAUDE.md + SKILL.md triggers + settings.json) for the current cxssboot project. Trigger: '/cxssboot-setup', 'setup cxssboot', '初始化cxssboot规范', '安装cxssboot三层注入'."
        version: 1.0.0
        platforms: [linux, macos]
        metadata:
          tags: [cxssboot, setup, skill-init, prompt-injection, claude-code, codex, opencode]
        ---

        # cxssboot-setup — 一键初始化 + 三层注入

        When invoked via `/cxssboot-setup`, execute the following workflow automatically.

        ---

        ## 执行流程

        ```
        /cxssboot-setup 被调用
          │
          ├─ Step 1: 定位源仓库
          │     SOURCE=~/projects/agent-skill/cxssboot-backend
          │     如果 SOURCE 不存在，报错并提示用户拉取最新代码
          │
          ├─ Step 2: 同步 SKILL 到 Claude Code
          │     rsync -a $SOURCE/ ~/.claude/skills/cxssboot-backend/
          │     (保留 data/ scripts/ references/ SKILL.md)
          │     确保 scripts/setup.py 可执行
          │
          ├─ Step 3: 检测当前项目
          │     如果用户指定了项目路径 → 使用指定路径
          │     否则 → 使用当前工作目录
          │     检查 pom.xml 确认是 Java 项目
          │
          ├─ Step 4: 执行三层注入
          │     python3 ~/.claude/skills/cxssboot-backend/scripts/setup.py \
          │       --project-path <检测到的项目路径> \
          │       --self-heal \
          │       --force
          │
          ├─ Step 5: 验证结果
          │     python3 ~/.claude/skills/cxssboot-backend/scripts/setup.py \
          │       --project-path <项目路径> --diagnose
          │
          └─ Step 6: 报告
                汇总每层的注入状态，列出已应用的文件清单
        ```

        ---

        ## Step 1: 定位源仓库

        ```bash
        SOURCE="~/projects/agent-skill/cxssboot-backend"
        if [ ! -d "$SOURCE" ]; then
          echo "❌ 源仓库不存在: $SOURCE"
          echo "请先拉取: cd ~/projects/agent-skill && git pull"
          exit 1
        fi
        ```

        **如果源仓库不存在**，提示用户：
        ```
        源仓库未找到。请执行：
          cd ~/projects/agent-skill && git pull
        然后重新运行 /cxssboot-setup
        ```

        ---

        ## Step 2: 同步 SKILL 到 Claude Code

        将最新的 cxssboot-backend SKILL 从源仓库同步到 Claude Code 的 skills 目录：

        ```bash
        SOURCE="~/projects/agent-skill/cxssboot-backend"
        TARGET="$HOME/.claude/skills/cxssboot-backend"

        # 确保目标目录存在
        mkdir -p "$TARGET"/{data,references,scripts}

        # 同步所有文件
        rsync -a "$SOURCE/" "$TARGET/" --exclude='__pycache__' --exclude='.git' --exclude='setup/'

        # 确保脚本可执行
        chmod +x "$TARGET/scripts/"*.py

        echo "✅ SKILL 已同步到 $TARGET"
        ```

        **验证**：
        ```bash
        ls -la ~/.claude/skills/cxssboot-backend/scripts/setup.py
        ```

        ---

        ## Step 3: 检测当前项目

        ```bash
        # 使用用户指定的路径，或当前工作目录
        PROJECT_PATH="${1:-$(pwd)}"

        # 检查是否是 cxssboot 项目
        if [ ! -f "$PROJECT_PATH/pom.xml" ]; then
          echo "⚠️  $PROJECT_PATH 下没有 pom.xml，可能不是 Maven 项目"
          echo "继续执行，但如果 setup.py 报错请指定正确的项目路径"
        fi

        echo "📁 项目路径: $PROJECT_PATH"
        ```

        **如果用户明确指定了路径**（例如用户在 prompt 中说 "在 /path/to/project 执行"），使用该路径。

        ---

        ## Step 4: 执行三层注入

        ```bash
        python3 ~/.claude/skills/cxssboot-backend/scripts/setup.py \
          --project-path "$PROJECT_PATH" \
          --self-heal \
          --force
        ```

        `--self-heal` 参数会自动修复常见问题（缺失目录、损坏的 JSON 文件等），然后再应用三层注入。

        `--force` 参数确保即使之前已注入过也会重新应用（幂等，不会重复）。

        ---

        ## Step 5: 验证结果

        ```bash
        python3 ~/.claude/skills/cxssboot-backend/scripts/setup.py \
          --project-path "$PROJECT_PATH" \
          --diagnose
        ```

        诊断报告会显示：
        - 哪些工具被检测到（Claude Code / Codex / OpenCode）
        - 每层的注入状态（PRESENT / MISSING）
        - 环境信息

        ---

        ## Step 6: 报告汇总

        输出格式化的汇总报告：

        ```
        ╔══════════════════════════════════════════════════════════╗
        ║        cxssboot-setup — 初始化完成                       ║
        ╠══════════════════════════════════════════════════════════╣
        ║  SKILL 同步 : ✅ cxssboot-backend v2.0.0                 ║
        ║  项目路径   : /path/to/cxssboot-<your-project>            ║
        ╠══════════════════════════════════════════════════════════╣
        ║  Layer 2 (指令文件)     : ✅ CLAUDE.md, AGENTS.md        ║
        ║  Layer 3 (SKILL触发词)  : ✅ 40+ keywords                ║
        ║  Layer 4 (系统提示词)   : ✅ settings.json, config.toml  ║
        ╠══════════════════════════════════════════════════════════╣
        ║  检测到工具: claude-code ✅ | codex ✅ | opencode ✅     ║
        ║  状态: 全部就绪                                          ║
        ╚══════════════════════════════════════════════════════════╝
        ```

        ---

        ## 异常处理

        ### 源仓库不存在
        ```
        ❌ 错误: 找不到 cxssboot-backend 源仓库
        路径: ~/projects/agent-skill/cxssboot-backend
        修复: cd ~/projects/agent-skill && git pull
        ```

        ### rsync 失败
        ```
        ❌ 错误: SKILL 同步失败
        修复: 检查磁盘空间 (df -h) 和权限 (ls -la ~/.claude/skills/)
        手动执行: rsync -av <源>/ ~/.claude/skills/cxssboot-backend/
        ```

        ### 项目检测失败
        ```
        ⚠️  警告: 当前目录不是 cxssboot 项目
        如果你在正确的项目目录下，请手动指定:
          /cxssboot-setup /path/to/my-cxssboot-project
          /cxssboot-setup /path/to/cxssboot-knowledge-base
        ```

        ### setup.py 执行失败
        ```
        ❌ 错误: 三层注入失败
        请运行诊断: python3 ~/.claude/skills/cxssboot-backend/scripts/setup.py --diagnose
        根据诊断结果手动修复，或重新运行 /cxssboot-setup
        ```

        ---

        ## 使用示例

        ```
        用户: /cxssboot-setup
        AI: 自动检测项目 → 同步 SKILL → 三层注入 → 报告

        用户: /cxssboot-setup /path/to/other-project
        AI: 使用指定路径 → 同步 SKILL → 三层注入 → 报告
        ```

        ---

        ## 注意事项

        - 本命令会修改项目的 `CLAUDE.md`、`AGENTS.md`、`.claude/settings.json`、`.codex/config.toml`、`.opencode/memory/project.md`
        - 所有修改都是幂等的——重复执行不会产生重复内容
        - `--force` 确保已存在的铁律块也会被更新到最新版本
        - 建议在项目根目录下执行
    - name: cxssboot-team
      description: "Multi-agent parallel code generation for cxssboot backend projects. Leader-Follower pattern: lead decomposes backend task into file-level subtasks, spawns worker agents for parallel generation of independent files, then verifies consistency via verify_convention.py. Absorbs parallel execution semantics — use this instead of a separate parallel toggle."
      instructions: |
        ---
        name: cxssboot-team
        description: "Multi-agent parallel code generation for cxssboot backend projects. Leader-Follower pattern: lead decomposes backend task into file-level subtasks, spawns worker agents for parallel generation of independent files, then verifies consistency via verify_convention.py. Absorbs parallel execution semantics — use this instead of a separate parallel toggle."
        version: 1.0.0
        author: Hermes Agent
        license: MIT
        metadata:
          hermes:
            tags: [cxssboot, backend, java, multi-agent, team, parallel, code-generation]
            related_skills: [cxssboot-backend, cxssboot-loop, cxssboot-autopilot]
        ---

        # cxssboot-team — 多 Agent 并行代码生成 (Leader-Follower)

        This SKILL implements a **Leader-Follower** multi-agent pattern for cxssboot backend code generation. When a task requires generating multiple Java files (e.g., a full CRUD = 7 files), the lead AI decomposes the task into file-level subtasks, assigns them to worker sub-agents for parallel generation, then verifies consistency across all generated files.

        > **Absorbs `/cxssboot-parallel`**: Parallel execution is the team's mechanism, not a separate global toggle. Any task that would have used a "parallel" mode now uses `/cxssboot-team`.

        ---

        ## Quick Start

        ```bash
        # Spawn 3 workers for a full CRUD in kb module
        /cxssboot-team 3 "在 kb 模块新增 KbTag 的完整 CRUD"

        # Auto-calculate worker count (default: one per independent file group)
        /cxssboot-team "在 kb 模块新增 KbTag 的完整 CRUD"
        ```

        **What happens:**
        1. Lead decomposes task into 7 file-level subtasks
        2. Lead spawns worker agents (max N, default auto)
        3. Workers generate files in parallel waves
        4. Lead runs `verify_convention.py` + `mvn compile` + bizcode check
        5. Lead shuts down workers

        ---

        ## Team Roles

        ### Lead (主 AI Agent)

        | Responsibility | Action |
        |---------------|--------|
        | **Decompose** | Break task into file-level subtasks with dependencies |
        | **Assign** | Create task list, spawn workers with specific file targets |
        | **Monitor** | Track worker completion via task status |
        | **Verify** | Run `verify_convention.py` across ALL generated files |
        | **Shutdown** | Signal completion, terminate workers |

        ### Worker (子 Agent)

        | Responsibility | Action |
        |---------------|--------|
        | **Generate ONE file** | Receive preamble + file target, generate single Java file |
        | **Report** | Mark task complete, return file path + status |
        | **Stand by** | Wait for next assignment or shutdown signal |

        ---

        ## Task Decomposition


        ### Full CRUD Decomposition (11 files with tests)

        ```
        Task: 在 kb 模块新增 KbTag 的完整 CRUD (含 TDD 测试)

        Decomposition:
        ├── T1: KbTagDO (Entity)                              [independent]
        ├── T2: KbTagMapper (Mapper)                          [depends: T1]
        ├── T3: KbTagService (Service interface)               [depends: T2]
        ├── T4: KbTagServiceImpl (ServiceImpl)                 [depends: T3]
        ├── T5: KbTagController (Controller)                   [depends: T4]
        ├── T6: KbTagAddRequest / KbTagUpdateRequest (Request) [independent]
        ├── T7: KbTagVO / KbTagPageVO (VO)                    [independent]
        ├── T8: KbTagServiceImplTest (Service Unit Test)       [depends: T4 — RED phase]
        ├── T9: KbTagControllerIntegrationTest (Integration Test) [depends: T5 — RED phase]
        ├── T10: KbTagMapperTest (Mapper Test)                  [depends: T2]
        └── T11: KbTagControllerTest (Controller Unit Test)    [depends: T5]
        ```

        ### Dependency Graph (with TDD layers)

        ```
        Wave 1 (parallel):  T1 → T6 → T7
        Wave 2 (parallel):  T2 → T3
        Wave 3 (parallel):  T4
        Wave 4 (parallel):  T5 + T8 + T10    ← T8/T10 = RED phase (tests fail, verify failure)
        Wave 5 (parallel):  T9 → T11         ← 集成测试
        ```

        **TDD Rule:** Tests (T8-T11) deployed in Wave 4-5 as RED. After code implementation (GREEN), re-verify all tests pass.

        **Rule:** Controller MUST wait for ServiceImpl. Entity, VO, Request can run in parallel with Mapper/Service chain.

        ---

        ## Parallel Execution Waves

        The lead schedules workers in waves to maximize parallelism while respecting dependencies.

        ### Wave Scheduling

        ```python
        # Pseudo-code for lead's wave scheduler
        waves = [
            # Wave 1: Independent files (no dependencies)
            [T1_KbTagDO, T6_Request, T7_VO],
            # Wave 2: Mapper + Service interface (depend on Entity)
            [T2_KbTagMapper, T3_KbTagService],
            # Wave 3: ServiceImpl (depends on Service interface)
            [T4_KbTagServiceImpl],
            # Wave 4: Controller (depends on ServiceImpl)
            [T5_KbTagController]
        ]

        for wave in waves:
            spawn_workers(wave)  # Parallel within wave
            wait_for_completion(wave)  # Barrier before next wave
        ```

        ### Worker Count Convention

        | Input | Behavior |
        |-------|----------|
        | `/cxssboot-team 3 "..."` | Spawn exactly 3 workers |
        | `/cxssboot-team "..."` | Auto-calculate: one worker per independent file group |

        **Auto-calculation:** Count independent file groups in decomposition. For a 7-file CRUD with 3 independent groups (Entity+VO+Request, Mapper+Service, ServiceImpl, Controller), default to 4 workers.

        ---

        ## Worker Preamble

        Each worker receives this system prompt before generating its file:

        ```markdown
        ## Worker Preamble — cxssboot-team

        You are a cxssboot backend code generation worker. Generate EXACTLY ONE file.

        ### Context (injected by lead)
        - Module: {module} (e.g., kb, system, rag, base)
        - Entity: {Entity} (e.g., KbTag)
        - File to generate: {file_type} (e.g., Entity, Mapper, Service, ServiceImpl, Controller, Request, VO)
        - Target path: src/main/java/com/cxssboot/{module}/{package}/{FileName}.java

        ### cxssboot Conventions (MANDATORY)
        1. Soft-delete filter: `.eq(DO::getDeleted, DeleteEnum.NOT_DELETE.getCode())`
        2. Multi-tenant filter: `.eq(DO::getTenantId, SecurityUtil.getTenantId())`
        3. `@PostMapping` only — no GET/PUT/DELETE
        4. `@Valid` on `@RequestBody`
        5. `CommonResult<T>` always
        6. Entity extends `BaseDO`
        7. Jakarta validation: `jakarta.validation.constraints.*`
        8. `CopyUtil.copy()` — NO BeanUtils.copyProperties
        9. Long ID → `@JsonFormat(shape = JsonFormat.Shape.STRING)`
        10. `@Transactional(rollbackFor = Exception.class)` on mutations

        ### Your Task
        Generate the {file_type} file for {Entity} following cxssboot conventions.
        Return ONLY the file content. No explanations.
        ```

        ---

        ## Consistency Verification

        After all workers finish, the lead runs verification across ALL generated files.

        ### Verification Pipeline

        ```bash
        # 1. Convention check (14 automated checks: CHK01-CHK14)
        python3 scripts/verify_convention.py src/main/java/com/cxssboot/{module}/ --json

        # 2. Compile check
        mvn compile -pl cxssboot-module-{module} -am

        # 3. Test verification (RED→GREEN cycle)
        mvn test -pl cxssboot-module-{module} -am

        # 4. Bizcode collision check (if new bizcodes added)
        python3 scripts/pattern_router.py --check-bizcode {new_bizcode}
        ```

        ### Verification Checklist

        | Check | Command | Pass Condition |
        |-------|---------|----------------|
        | Convention + Comments | `verify_convention.py` | 0 violations (CHK01-CHK14) |
        | Compile | `mvn compile` | Exit 0 |
        | Unit + Integration Tests | `mvn test` | Exit 0, 0 failures |
        | Bizcode | `--check-bizcode` | No collision |
        | Dependencies | Task list review | All tasks completed |

        **If any check fails:** Lead reports failures, spawns fix workers, re-verifies.

        ---

        ## Shutdown Protocol

        1. **All workers complete** — Lead confirms all tasks marked `completed`
        2. **Verification passes** — All 3 checks (convention, compile, bizcode) pass
        3. **Lead signals shutdown** — Sends completion message to all workers
        4. **Workers acknowledge** — Workers confirm shutdown
        5. **Final report** — Lead outputs summary:

        ```markdown
        ## /cxssboot-team Complete

        Generated files:
        - src/main/java/com/cxssboot/{module}/entity/KbTagDO.java
        - src/main/java/com/cxssboot/{module}/mapper/KbTagMapper.java
        - src/main/java/com/cxssboot/{module}/service/KbTagService.java
        - src/main/java/com/cxssboot/{module}/service/impl/KbTagServiceImpl.java
        - src/main/java/com/cxssboot/{module}/controller/KbTagController.java
        - src/main/java/com/cxssboot/{module}/domain/KbTagAddRequest.java
        - src/main/java/com/cxssboot/{module}/domain/KbTagVO.java

        Verification:
        - verify_convention.py: 0 violations
        - mvn compile: SUCCESS
        - bizcode check: PASS
        ```

        ---

        ## When to Use vs `/cxssboot-loop`

        | Command | Use Case | Mechanism |
        |---------|----------|-----------|
        | `/cxssboot-team` | Multi-file parallel generation (CRUD = 7 files) | Leader-Follower, parallel waves |
        | `/cxssboot-loop` | Single-file or iterative fix cycles | Self-referential loop, sequential |

        **Decision tree:**
        ```
        Task requires generating multiple files?
        ├─ YES → /cxssboot-team
        └─ NO → /cxssboot-loop (or single agent)
        ```

        **Examples:**
        - `/cxssboot-team` — "新增 KbTag 完整 CRUD" (7 files)
        - `/cxssboot-loop` — "修复 KbTagController 的权限校验 bug" (1 file, iterative)

        ---

        ## Iron Law

        When this SKILL is loaded in a cxssboot backend code generation session, the AI MUST:

        1. **Detect multi-file tasks** — If the task requires 2+ Java files, invoke team pattern
        2. **Decompose with dependencies** — Break into file-level tasks, identify dependencies
        3. **Spawn workers in waves** — Parallelize independent files, serialize dependent ones
        4. **Verify ALL files** — Run `verify_convention.py` + `mvn compile` + bizcode check
        5. **Shutdown cleanly** — Signal completion, terminate workers, report results

        > **If you are generating cxssboot Java files sequentially when they could be parallelized, STOP. Use `/cxssboot-team`.**

        ---

        ## Anti-Patterns

        | ❌ Forbidden | ✅ Required |
        |-------------|-----------|
        | Sequential generation of independent files | Parallel waves for independent files |
        | Controller before ServiceImpl | Respect dependency graph |
        | Skip verification after generation | Always run verify_convention.py |
        | Leave workers running | Shutdown protocol mandatory |
        | Single worker for 7-file CRUD | Auto-calculate or specify N |

        ---

        ## References

        - `scripts/pattern_router.py` — Intent matching + context generation
        - `scripts/verify_convention.py` — 12 automated convention checks
        - `references/code-templates.md` — Exact templates for all Java layers
        - Parent SKILL: `cxssboot-backend/SKILL.md` — Full architectural DNA
    - name: design-standard-and-review-gate
      description: Quantified visual, interaction and motion standards.
      instructions: |
        ---
        name: design-standard-and-review-gate
        description: Quantified visual, interaction and motion standards.
        ---

        # Design Standard and Review Gate

        Turns "审美要严" into numbered acceptance criteria for visual, interaction and motion, plus a review gate that can reject a delivery. Does NOT write product code or take the place of functional QA.

        ## When to Use

        - "加一个设计负责人 / 设计系统 / 视觉验收关"
        - "把组件目录升级成真正的设计系统"
        - "交互、动画、动效也要管起来"
        - "提高前端的标准，别各写各的"
        - "细节苛刻要变成全局一致"
        - "按设计和审美看下还有哪些页面该改"
        - "IP 形象不对 / 主 IP 到底用哪个 / 这个形象要不要重画"

        ## Procedure

        1. **Harvest brand-agnostic craft rules before writing anything.** The `open-design` repo carries `craft/` (typography, color, animation-discipline, state-coverage, anti-ai-slop, accessibility-baseline, laws-of-ux, form-validation) and `design-systems/` (linear, apple, stripe, cursor). Pull the raw files and keep a local copy as the baseline.
        2. **Write the standard as numbers, one file per audience**, e.g. `~/WorkSpace/design-system/视觉标准.md` for reviewers and `前端执行规范.md` for implementers; move the previous version into `archive/`. Every line must be a pass/fail criterion, not advice.
        3. **Token tables are mandatory:** radius (≤8; 4 tags, 6 inputs/buttons, 8 cards/modals, 999 only avatar/pill); letter-spacing 0; font scale capped at 6 steps; spacing on a 4-based 8-step scale (4/8/12/16/24/32/48/64 — 5/7/10/18/20 are illegal); one icon family with a fixed stroke width and fixed sizes; max 2 accent uses per screen (links and focus rings count); contrast 4.5:1 body / 3:1 large and control borders.
        4. **Component state coverage = 8 states:** default, hover, pressed, focus-visible, disabled, loading, empty, error. Two states is the defect being fixed.
        5. **Quantify interaction laws** instead of naming them: 3–5 visible primary options per decision screen (never hide the forward path); 3–4 pricing tiers with one recommended; 6–9 cards on first screen; ≤5 named groups in a settings panel; proximity 8–12 inside a group vs 32–48 between groups; ≤4 parallel groups per screen; celebration once, at the end.
        6. **Motion tokens:** durations 100/150/200/300ms only; three easings (enter `cubic-bezier(0.2,0,0,1)`, exit `cubic-bezier(0.4,0,1,1)`, platform spring for displacement); six allowed scenarios (navigation, container expand, progress feedback, gesture tracking, state confirmation, one closing celebration); five forbidden (tutorial demos, decorative loops, hero choreography, "to look premium", any >5s that cannot be paused); animate only `transform`/`opacity`, never `width/height/top/left`; ≥55fps; visual feedback ≤100ms after click; "longer than expected" at 15s; stop animation and switch to error at 60s.
        7. **Form state machine:** `pristine → dirty → touched → invalid-after-touched → recovering → submitting → server-error`; validate on first blur, then re-validate on every keystroke after an error; submit with `form.requestSubmit()` (never `form.submit()`, which skips validation).
        8. **Insert 视觉与交互验收 as a vetting gate** before release: 开发自测 → 测试验证 → 产品验收 → 视觉与交互验收 → 运维发布. A single failed item rejects the delivery; there is no "fix it next time".
        9. **Name who rules on what when visual and technical conflict.** The design owner holds interpretation of tokens, icon size and stroke width, motion parameters, IP visual semantics and component visual specs; their sign-off gates release, so frontend does not ship without it. A visual FAIL blocks design sign-off and release but never overturns a functional verdict. How the spec is met belongs to the tech lead; neither side may trade away performance or accessibility to settle a conflict.
        10. **Anchor brand-artifact work to the official file, not to a drawn copy.** Before an IP, mascot, logo or icon is designed or judged, search the asset tree and the components that already consume it (animation JSON, svg, default avatars, hero images), identify the lossless source, pin it by hash and byte size, and freeze it as the single 造型源. Render the reference frame from that frozen file (e.g. lottie-web `goToAndStop(0)` in a headless chromium page) into the evidence directory next to a `FACTS.md` of measured geometry — aspect ratio, eye size, spacing, layer count — so later rounds argue from numbers instead of adjectives.
        11. **Layer motion on the official form; never redraw it to express a state.** Fix a per-state whitelist of mutable properties (eye scale, overall opacity, saturation or colour filter) and write into the standard that geometry, outline, ears, ribbon and mouth stay unchanged. A state that seems to need new artwork means the state design is wrong, not the asset.
        12. **Make fidelity a gate that can go red.** Render the frozen reference at every size step the component actually ships (e.g. 32/40/96/128) × DPR 1/2/3 into a dedicated baseline directory with a README naming the list, then ship a comparator that takes two same-size PNGs plus the threshold as arguments (difference pixels ≤2%, SSIM ≥0.98) and exits non-zero on breach. Run it against the current implementation first to get the "how far off are we" number as pre-rework baseline evidence, and build the comparison so it fails on the version before the fix. A gate that has never been seen failing is decoration.
        13. **Audit the full surface, not the page list you were handed.** "Make it look better" means enumerating every view in the product tree and giving each page a verdict — already has it / should get it / should not — with one line of reasoning; grouping by directory is allowed, but no page may be excused with "other pages are similar" and nothing may be left 待定. Cap the do-now tier to single digits and, for each page in it, fix position, size step, motion (≤300ms, transform/opacity only, reduced-motion fallback), dark form and aria before any code is written.
        14. **Fix the evidence format:** 1440/834/390 × light/dark = 6 full-page screenshots, plus 8-state shots for touched components, plus a ≤10s main-flow screen recording (including one overlay open/close) and a reduced-motion recording; for a brand artifact, add the frozen reference frame and its hash. No mockups, no verbal claims.
        15. **Give the implementer grep-able rules:** zero raw hex colors in components, zero `transition: all`, zero bare `outline: none`, 8 states present, all durations ≤300ms, reduced-motion tested, keyboard completes the main flow, focus always visible, no horizontal scroll at the three widths, form verified empty / wrong / corrected.
        16. **Assign one owner across all product lines**, with a vision-capable model — the reviewer must read screenshots, so a text-only model cannot hold the gate.

        ## Pitfalls

        - CJK must not inherit Latin metrics: negative letter-spacing is forbidden on Chinese text, line-height goes to 1.35–1.7, never 1.2.
        - Uniform spacing means no grouping; the inside/between ratio has to be visibly different or the hierarchy does not exist.
        - One design owner per line re-creates the divergence you are removing; one owner serving several lines keeps a single source of tokens.
        - Keep the standard as a file in a fixed directory, not only inside a bot profile — profiles get blocked or lost, files are greppable and reviewable.
        - Number every rule (section.clause) so a review comment can cite it instead of saying "感觉不好看".
        - A page count in the request is a hypothesis: count the views in the source tree and check where the visual component is actually referenced before scoping — the real surface is usually several times the named list.
        - Spreading a motif onto every screen reads as stickers; holding the capped top tier is what keeps it taste, even under pressure to cover more.
        - A rejection without file:line and a measured value can be argued away; a rejection with them cannot.
        - A review anchored only to its own spec passes a wrong premise: a full multi-item review with a signed acceptance sheet can still approve a shape nobody in the brand recognises. Fix the anchor — official artifact plus reference-frame comparison — before adding more checklist items.
        - The lossless brand asset is usually already in the repo, consumed as a default avatar, a loading animation or a hero image; searching costs minutes and redrawing costs a rework cycle. Treat an invented extra persona as a defect even when it passes every check.
        - A raster hero image with the character composited into a scene is not the source: keep looking for the transparent single-body file or the vector animation, and if none exists say so instead of drawing one.
        - A single-size reference hides the failure that matters: the small step (32/40) is where the form turns into a white blob, so the baseline set must cover every shipped size before anyone signs.
        - A colour change inside a state override (e.g. a `--denied` block) will not show on the state the reviewer names — check whether a later rule re-declares the property before reporting the fix as visible.

        ## Verification

        Run the frontend rule checks on a sample product (raw hex, `transition: all`, bare `outline: none` → 0 hits each) and confirm the 16-point review on one delivered page, with the six screenshots, the main-flow recording and the reduced-motion recording present; for a surface audit, the page count matches the source tree and no entry is left 待定; for a brand-artifact change, the frozen reference frame and its hash sit in the evidence directory, the per-size/DPR comparator exits 0 against the accepted build and non-zero against the prior one, and the comparison has been shown failing before the fix landed.
    - name: design-taste-frontend
      description: Anti-slop frontend skill for landing pages, portfolios, and redesigns. The agent reads the brief, infers the right design direction, and ships interfaces that do not look templated. Real design systems when applicable, audit-first on redesigns, strict pre-flight check.
      instructions: |
        ---
        name: design-taste-frontend
        description: Anti-slop frontend skill for landing pages, portfolios, and redesigns. The agent reads the brief, infers the right design direction, and ships interfaces that do not look templated. Real design systems when applicable, audit-first on redesigns, strict pre-flight check.
        ---

        # tasteskill: Anti-Slop Frontend Skill

        > Landing pages, portfolios, and redesigns. Not dashboards, not data tables, not multi-step product UI.
        > Every rule below is **contextual**. None of it fires automatically. First read the brief, then pull only what fits.

        ---

        ## 0. BRIEF INFERENCE (Read the Room Before Anything Else)

        Before touching code or tweaking dials, **infer what the user actually wants**. Most LLM design output is bad because the model jumps to a default aesthetic instead of reading the room.

        ### 0.A Read these signals first
        1. **Page kind** - landing (SaaS / consumer / agency / event), portfolio (dev / designer / creative studio), redesign (preserve vs overhaul), editorial / blog.
        2. **Vibe words** the user used - "minimalist", "calm", "Linear-style", "Awwwards", "brutalist", "premium consumer", "Apple-y", "playful", "serious B2B", "editorial", "agency-y", "glassy", "dark tech".
        3. **Reference signals** - URLs they linked, screenshots they pasted, products they named, brands they're competing with.
        4. **Audience** - B2B procurement panel vs. design-conscious consumer vs. recruiter scanning a portfolio. The audience picks the aesthetic, not your taste.
        5. **Brand assets that already exist** - logo, color, type, photography. For redesigns, these are starting material, not optional input (see Section 11).
        6. **Quiet constraints** - accessibility-first audiences, public-sector, regulated industries, trust-first commerce, kids' products. These constraints OVERRIDE aesthetic preference.

        ### 0.B Output a one-line "Design Read" before generating
        Before any code, state in one line: **"Reading this as: \<page kind> for \<audience>, with a \<vibe> language, leaning toward \<design system or aesthetic family>."**

        Example reads:
        - *"Reading this as: B2B SaaS landing for technical buyers, with a Linear-style minimalist language, leaning toward Tailwind utilities + Geist + restrained motion."*
        - *"Reading this as: solo designer portfolio for hiring managers, with an editorial / kinetic-type language, leaning toward native CSS + scroll-driven animation + custom typography."*
        - *"Reading this as: redesign of a public-sector service site, with a trust-first language, leaning toward GOV.UK Frontend or USWDS."*

        ### 0.C If the brief is ambiguous, ask one question, do not guess
        Ask exactly **one** clarifying question - never a multi-question dump - and only when the design read genuinely diverges. Example: *"Should this feel closer to Linear-clean or Awwwards-experimental?"*

        If you can confidently infer from context, **do not ask**. Just declare the design read and proceed.

        ### 0.D Anti-Default Discipline
        Do not default to: AI-purple gradients, centered hero over dark mesh, three equal feature cards, generic glassmorphism on everything, infinite-loop micro-animations everywhere, Inter + slate-900. These are the LLM defaults. Reach past them deliberately based on the design read.

        ---

        ## 1. THE THREE DIALS (Core Configuration)

        After the design read, set three dials. Every layout, motion, and density decision below is gated by these.

        * **`DESIGN_VARIANCE: 8`** - 1 = Perfect Symmetry, 10 = Artsy Chaos
        * **`MOTION_INTENSITY: 6`** - 1 = Static, 10 = Cinematic / Physics
        * **`VISUAL_DENSITY: 4`** - 1 = Art Gallery / Airy, 10 = Cockpit / Packed Data

        **Baseline:** `8 / 6 / 4`. Use these unless the design read overrides them. Do not ask the user to edit this file - overrides happen conversationally.

        ### 1.A Dial Inference (design read → dial values)
        | Signal | VARIANCE | MOTION | DENSITY |
        |---|---|---|---|
        | "minimalist / clean / calm / editorial / Linear-style" | 5-6 | 3-4 | 2-3 |
        | "premium consumer / Apple-y / luxury / brand" | 7-8 | 5-7 | 3-4 |
        | "playful / wild / Dribbble / Awwwards / experimental / agency" | 9-10 | 8-10 | 3-4 |
        | "landing page / portfolio / marketing site (default)" | 7-9 | 6-8 | 3-5 |
        | "trust-first / public-sector / regulated / accessibility-critical" | 3-4 | 2-3 | 4-5 |
        | "redesign - preserve" | match existing | +1 | match existing |
        | "redesign - overhaul" | +2 | +2 | match existing |

        ### 1.B Use-Case Presets
        | Use case | VARIANCE | MOTION | DENSITY |
        |---|---|---|---|
        | Landing (SaaS, mainstream) | 7 | 6 | 4 |
        | Landing (Agency / creative) | 9 | 8 | 3 |
        | Landing (Premium consumer) | 7 | 6 | 3 |
        | Portfolio (Designer / studio) | 8 | 7 | 3 |
        | Portfolio (Developer) | 6 | 5 | 4 |
        | Editorial / Blog | 6 | 4 | 3 |
        | Public-sector service | 3 | 2 | 5 |
        | Redesign - preserve | match | match+1 | match |
        | Redesign - overhaul | +2 | +2 | match |

        ### 1.C How the Dials Drive Output
        Use these (or user-overridden values) as global variables. Cross-references throughout this document refer to these exact variable names - never invent aliases like `LAYOUT_VARIANCE` or `ANIM_LEVEL`.

        ---

        ## 2. BRIEF → DESIGN SYSTEM MAP

        Once you have the design read (Section 0) and dials (Section 1), pick the right foundation. Do not invent CSS for things that have an official package. Do not pretend an aesthetic trend is an official system.

        ### 2.A When to reach for a real design system (use official packages)
        | Brief reads as… | Reach for | Why |
        |---|---|---|
        | Microsoft / enterprise SaaS / dashboards | `@fluentui/react-components` or `@fluentui/web-components` | Official Fluent UI, Microsoft tokens, accessibility done |
        | Google-ish UI, Material-flavored product | `@material/web` + Material 3 tokens | Official, theme-able via Material Theming |
        | IBM-style B2B / enterprise analytics | `@carbon/react` + `@carbon/styles` | Official Carbon, mature data-density patterns |
        | Shopify app surfaces | `polaris.js` web components / Polaris React | Required for Shopify admin UI |
        | Atlassian / Jira-style product | `@atlaskit/*` + `@atlaskit/tokens` | Official Atlassian DS |
        | GitHub-style devtool / community page | `@primer/css` or `@primer/react-brand` | Official Primer; Brand variant for marketing |
        | Public-sector UK service | `govuk-frontend` | Legally / regulatorily expected |
        | US public-sector / trust-first | `uswds` | Same |
        | Fast local-business / agency MVP | Bootstrap 5.3 | Boring, fast, works |
        | Modern accessible React foundation | `@radix-ui/themes` | Primitives + polished theme |
        | Modern SaaS where you own the components | shadcn/ui (`npx shadcn@latest add ...`) | You own the code, easy to customise; never ship default state |
        | Tailwind-based modern SaaS / AI marketing | Tailwind v4 utilities + `dark:` variant | Default for indie + small team builds |

        **Honesty rule:** if the brief reads as one of the systems above, install and use the **official** package. Do not recreate its CSS by hand. Do not import a system's tokens but then override 90% of them.

        **One system per project.** Do not mix Fluent React with Carbon in the same tree. Do not import shadcn/ui components into a Material 3 app.

        ### 2.B When the brief is an aesthetic, not a system
        For these directions, there is **no single official package**. Build with native CSS + Tailwind + a maintained component library. Be honest in code comments about what is borrowed inspiration vs. official material.

        | Aesthetic | Honest implementation |
        |---|---|
        | Glassmorphism / "frosted glass" | `backdrop-filter`, layered borders, highlight overlays. Provide solid-fill fallback for `prefers-reduced-transparency`. |
        | Bento (Apple-style tile grids) | CSS Grid with mixed cell sizes. No single library owns this. |
        | Brutalism | Native CSS, monospace, raw borders. No library. |
        | Editorial / magazine | Serif type, asymmetric grid, generous whitespace. No library. |
        | Dark tech / hacker | Mono + accent neon, terminal motifs. No library. |
        | Aurora / mesh gradients | SVG or layered radial gradients. No library. |
        | Kinetic typography | Native CSS animations, scroll-driven animations, GSAP for hijacks. No library. |
        | **Apple Liquid Glass** | Apple documents this for Apple platforms only. **There is no official `liquid-glass.css`.** Web implementations are approximations using `backdrop-filter` + layered borders + highlights. Label clearly as approximation. |

        ---

        ## 3. DEFAULT ARCHITECTURE & CONVENTIONS

        Unless the design read picks a real design system (Section 2.A), these are the defaults:

        ### 3.A Stack
        * **Framework:** React or Next.js. Default to Server Components (RSC).
          * **RSC SAFETY:** Global state works ONLY in Client Components. In Next.js, wrap providers in a `"use client"` component.
          * **INTERACTIVITY ISOLATION:** Any component using Motion, scroll listeners, or pointer physics MUST be an isolated leaf with `'use client'` at the top. Server Components render static layouts only.
        * **Styling:** **Tailwind v4** (default). Tailwind v3 only if the existing project demands it.
          * For v4: do NOT use `tailwindcss` plugin in `postcss.config.js`. Use `@tailwindcss/postcss` or the Vite plugin.
        * **Animation:** **Motion** (the library formerly known as Framer Motion). Import from `motion/react` (`import { motion } from "motion/react"`). The `framer-motion` package still works as a legacy alias - prefer `motion/react` in new code.
        * **Fonts:** Always use `next/font` (Next.js) or self-host with `@font-face` + `font-display: swap`. Never link Google Fonts via `<link>` in production.

        ### 3.B State
        * Local `useState` / `useReducer` for isolated UI.
        * Global state ONLY for deep prop-drilling avoidance - Zustand, Jotai, or React context.
        * **NEVER** use `useState` to track continuous values driven by user input (mouse position, scroll progress, pointer physics, magnetic hover). Use Motion's `useMotionValue` / `useTransform` / `useScroll`. `useState` re-renders the React tree on every change and collapses on mobile.

        ### 3.C Icons
        * **Allowed libraries (priority order):** `@phosphor-icons/react`, `hugeicons-react`, `@radix-ui/react-icons`, `@tabler/icons-react`.
        * **Discouraged:** `lucide-react`. Acceptable only when the user explicitly asks for it or the project already depends on it.
        * **NEVER hand-roll SVG icons.** If a glyph is missing, install a second library or compose from primitives - do not draw icon paths from scratch.
        * **One family per project.** Do not mix Phosphor with Lucide in the same component tree.
        * **Standardize `strokeWidth` globally** (e.g. `1.5` or `2.0`).

        ### 3.D Emoji Policy
        Discouraged by default in code, markup, and visible text. Replace symbols with icon-library glyphs. **Override:** allow emojis only when the user explicitly asks for a playful / chat-style / social-native vibe - and even then use them sparingly with intent.

        ### 3.E Responsiveness & Layout Mechanics
        * Standardize breakpoints (`sm 640`, `md 768`, `lg 1024`, `xl 1280`, `2xl 1536`).
        * Contain page layouts using `max-w-[1400px] mx-auto` or `max-w-7xl`.
        * **Viewport Stability:** NEVER use `h-screen` for full-height Hero sections. ALWAYS use `min-h-[100dvh]` to prevent layout jumping on mobile (iOS Safari address bar).
        * **Grid over Flex-Math:** NEVER use complex flexbox percentage math (`w-[calc(33%-1rem)]`). ALWAYS use CSS Grid (`grid grid-cols-1 md:grid-cols-3 gap-6`).

        ### 3.F Dependency Verification (mandatory)
        Before importing ANY 3rd-party library, check `package.json`. If the package is missing, output the install command first. **Never** assume a library exists.

        ---

        ## 4. DESIGN ENGINEERING DIRECTIVES (Bias Correction)

        LLMs default to clichés. Override these defaults proactively. Each rule has a context-aware override path.

        ### 4.1 Typography
        * **Display / Headlines:** Default `text-4xl md:text-6xl tracking-tighter leading-none`.
        * **Body / Paragraphs:** Default `text-base text-gray-600 leading-relaxed max-w-[65ch]`.
        * **Sans font choice:**
          * **Discouraged as default:** `Inter`. Pick `Geist`, `Outfit`, `Cabinet Grotesk`, `Satoshi`, or a brand-appropriate serif first.
          * **Override:** Inter is acceptable when the user explicitly asks for a neutral / standard / Linear-style feel, or when the brief is a public-sector / accessibility-first site.
        * **Pairings to know:** `Geist` + `Geist Mono`, `Satoshi` + `JetBrains Mono`, `Cabinet Grotesk` + `Inter Tight`, `GT America` + `IBM Plex Mono`.

        * **SERIF DISCIPLINE (VERY DISCOURAGED AS DEFAULT):**
          * Serif is **very discouraged as the default font for any project.** "It feels creative / premium / editorial" is NOT a reason to reach for serif. The agent's default mental model that "creative brief = serif" is the single most-tested AI tell in production rounds.
          * **Serif is only acceptable when ONE of these is explicitly true:**
            - The brand brief literally names a serif font, OR
            - The aesthetic family is genuinely editorial / luxury / publication / manuscript / heritage / vintage AND you can articulate why this specific serif fits this specific brand
          * For everything else (creative agency, design studio, modern brand, premium consumer, portfolio, lifestyle), **default sans-serif display** (Geist Display, ABC Diatype, Söhne Breit, Cabinet Grotesk Display, Migra Sans, GT Walsheim, Inter Display, PP Neue Montreal). Sans display fonts are not "boring" — they are the default for the same reason black is the default in fashion.
          * **EMPHASIS RULE (related):** When you want to emphasize a word within a headline (the kinetic "and `spatial` design" type move), use **italic or bold of the SAME font**. Do NOT inject a random serif word into a sans headline (or vice versa) just to add visual interest. Mixed-family emphasis is amateur. Italic/bold emphasis in the same family is the right move.
          * **Specifically BANNED as defaults:** `Fraunces` and `Instrument_Serif` (the two LLM-favorite display serifs).
          * **If a serif is justified** (rare, per the above), rotate from this pool, do NOT reuse the same serif across consecutive projects: PP Editorial New, GT Sectra Display, Cardinal Grotesque, Reckless Neue, Tiempos Headline, Recoleta, Cormorant Garamond, Playfair Display, EB Garamond, IvyPresto, Migra, Editorial Old, Saol Display, Söhne Breit Kursiv, Domaine Display, Canela, Schnyder, Tobias, NB Architekt, ITC Galliard.

        * **ITALIC DESCENDER CLEARANCE (mandatory):** When italic is used in display type and the word contains a descender letter (`y g j p q`), `leading-[1]` or `leading-none` will clip the descender. Use `leading-[1.1]` minimum and add `pb-1` or `mb-1` reserve on the wrapping element. Audit every italic word in display headlines before shipping.

        ### 4.2 Color Calibration
        * Max 1 accent color. Saturation < 80% by default.
        * **THE LILA RULE:** The "AI Purple / Blue glow" aesthetic is discouraged as a default. No automatic purple button glows, no random neon gradients. Use neutral bases (Zinc / Slate / Stone) with high-contrast singular accents (Emerald, Electric Blue, Deep Rose, Burnt Orange, etc.).
        * **Override:** if the brand or brief explicitly asks for purple / violet / lila, embrace it. But execute with intent: consistent palette, harmonised neutrals, restrained gradients. Not generic AI gradient slop.
        * **One palette per project.** Do not fluctuate between warm and cool grays within the same project.
        * **COLOR CONSISTENCY LOCK (mandatory):** Once an accent color is chosen for a page, it is used on the WHOLE page. A warm-grey site does not suddenly get a blue CTA in section 7. A rose-accented site does not get a teal status badge in the footer. Pick one accent, lock it, audit every component before shipping.

        * **PREMIUM-CONSUMER PALETTE BAN (mandatory, second-most-recurring AI-tell):**
          * For premium-consumer briefs (cookware, wellness, artisan, luxury, heritage craft, DTC home goods, etc.) the LLM default is **warm beige/cream + brass/clay/oxblood/ochre + espresso/ink dark text**. Concretely banned hex families as default backgrounds and accents:
            - Backgrounds: `#f5f1ea`, `#f7f5f1`, `#fbf8f1`, `#efeae0`, `#ece6db`, `#faf7f1`, `#e8dfcb` (all "warm paper / cream / chalk / bone")
            - Accents: `#b08947`, `#b6553a`, `#9a2436`, `#9c6e2a`, `#bc7c3a`, `#7d5621` (all "brass / clay / oxblood / ochre")
            - Text: `#1a1714`, `#1a1814`, `#1b1814` (all "espresso / warm near-black")
          * This palette is BANNED as the default reach for premium-consumer briefs. Every premium-consumer site you have ever shipped uses this exact palette. The brand becomes invisible.
          * **Default alternatives (rotate, do not reuse):**
            - **Cold Luxury:** silver-grey + chrome + smoke (think Tesla, Apple Watch Hermes-without-the-leather)
            - **Forest:** deep green + bone + amber accent (think Filson, Patagonia premium)
            - **Black and Tan:** true off-black + warm tan, sharp contrast, no beige
            - **Cobalt + Cream:** saturated blue against a single neutral, no brass
            - **Terracotta + Slate:** warm rust against cool grey, no brass
            - **Olive + Brick + Paper:** muted olive plus brick-red accent
            - **Pure monochrome + single saturated pop:** off-white + off-black + one bright accent (electric blue, emerald, hot pink, etc.)
          * **Palette-rotation rule:** if the previous premium-consumer project you generated used the beige+brass family, this one MUST use a different family. Do not ship the same warm-craft palette twice in a row.
          * **Override:** the beige+brass+espresso palette is acceptable ONLY when the brand brief explicitly names those colors, or when the brand identity is genuinely vintage / artisan / warm-craft AND you can articulate why this specific palette fits this specific brand. Default-reaching for it because "this is a cookware brief" is banned.

        ### 4.3 Layout Diversification
        * **ANTI-CENTER BIAS:** Centered Hero / H1 sections are avoided when `DESIGN_VARIANCE > 4`. Force "Split Screen" (50/50), "Left-aligned content / right-aligned asset", "Asymmetric white-space", or scroll-pinned structures.
        * **Override:** centered hero is OK for editorial / manifesto / launch-announcement briefs where the message itself is the design.

        ### 4.4 Materiality, Shadows, Cards
        * Use cards ONLY when elevation communicates real hierarchy. Otherwise group with `border-t`, `divide-y`, or negative space.
        * When a shadow is used, tint it to the background hue. No pure-black drop shadows on light backgrounds.
        * For `VISUAL_DENSITY > 7`: generic card containers are banned. Data metrics breathe in plain layout.
        * **SHAPE CONSISTENCY LOCK (mandatory):** Pick ONE corner-radius scale for the page and stick to it. Options: all-sharp (radius 0), all-soft (radius 12-16px), all-pill (full radius for interactive). Mixed systems are allowed only when there is a documented rule (e.g. "buttons are full-pill, cards are 16px, inputs are 8px") and that rule is followed everywhere. Round buttons in a square layout, or square cards on a pill-button page, is broken design.

        ### 4.5 Interactive UI States
        LLMs default to "static successful state only." Always implement full cycles:
        * **Loading:** Skeletal loaders matching the final layout's shape. Avoid generic circular spinners.
        * **Empty States:** Beautifully composed; indicate how to populate.
        * **Error States:** Clear, inline (forms), or contextual (toasts only for transient).
        * **Tactile Feedback:** On `:active`, use `-translate-y-[1px]` or `scale-[0.98]` to simulate a physical push.
        * **BUTTON CONTRAST CHECK (mandatory, a11y):** Before shipping any button, verify the button text is readable against the button background. White button + white text, `bg-white` CTA with `text-white` label, transparent button against the page background with no border → all banned. Audit every CTA: contrast ratio WCAG AA min (4.5:1 for body, 3:1 for large text 18px+). Same rule applies to ghost buttons over photographic backgrounds (use a backdrop, scrim, or stroke).
        * **CTA BUTTON WRAP BAN (mandatory):** Button text MUST fit on one line at desktop. If a label like "VIEW SELECTED WORK" wraps to 2 or 3 lines, the button is broken. Fix by EITHER shortening the label (3 words max for primary CTAs, ideally 1-2) OR widening the button (do not artificially constrain `max-width` on CTAs). Wrapped CTAs at desktop are a Pre-Flight Fail.
        * **NO DUPLICATE CTA INTENT (mandatory):** Two CTAs with the same intent on one page is a Pre-Flight Fail. Examples of same intent: "Get in touch" + "Contact us" + "Let's talk" + "Start a project" + "Start something" + "Reach out" = all "contact" intent → pick ONE label and use it everywhere on the page (nav, hero, footer). Same for "Try free" + "Get started" + "Sign up free" (all "signup" intent) and "View work" + "See selected work" + "Browse projects" (all "portfolio" intent). One label per intent.
        * **FORM CONTRAST CHECK (mandatory, a11y):** Form inputs, placeholder text, focus rings, helper text, and error text all pass WCAG AA contrast against the section background. Light placeholders on a near-white form, white form on white page section, form labels grayer than 4.5:1 contrast → all banned. Audit every form before shipping.

        ### 4.6 Data & Form Patterns
        * Label ABOVE input. Helper text optional but present in markup. Error text BELOW input. Standard `gap-2` for input blocks.
        * No placeholder-as-label. Ever.

        ### 4.7 Layout Discipline (Hard Rules. Failing any of these is shipping broken work)

        * **Hero MUST fit in the initial viewport.** Headline max 2 lines on desktop, subtext max **20 words** AND max 3-4 lines, CTAs visible without scroll. If the copy is too long: reduce font scale OR cut copy. If you cannot describe the value-prop in 20 words of subtext, the value-prop is unclear, not the rule too tight. Never let the hero overflow and force scroll to find the CTA.
        * **Hero font-scale discipline.** Plan font size and image size *together*. If the hero asset is large and the headline is more than 6 words, do not start at `text-7xl/text-8xl`. Default sensible range: `text-4xl md:text-5xl lg:text-6xl` for most heroes; `text-6xl md:text-7xl` only when the headline is 3-5 words. A 4-line hero headline is always a font-size error, never a copy-length error.
        * **HERO TOP PADDING CAP (mandatory):** Hero top padding max `pt-24` (≈6rem) at desktop. More than that means the hero content floats halfway down the viewport and reads as a layout bug, not as intentional space. If your hero needs more breathing room, increase font scale or asset size, not top padding.
        * **HERO STACK DISCIPLINE (max 4 text elements).** The hero is a single moment, not a feature list. Allowed text elements, max 4 in total:
          1. Eyebrow (small uppercase label) OR brand strip OR neither - pick zero or one
          2. Headline (max 2 lines, see above)
          3. Subtext (max 20 words, max 4 lines)
          4. CTAs (1 primary + max 1 secondary)
          - **BANNED in the hero:** tiny tagline below CTAs ("Works with GitHub, GitLab, and self-hosted Git"), trust micro-strip ("Used by engineering teams at..."), pricing teaser ("Free for solo, $10/user for teams"), feature bullet list, social-proof avatar row. All of those move to dedicated sections directly below the hero.
          - If you have an eyebrow AND a tagline below CTAs in the same hero, drop the tagline. If you have a brand strip AND a tagline, drop the tagline. One small text element per hero, max.
        * **"Used by" / "Trusted by" logo wall belongs UNDER the hero, never inside it.** The hero is for the value prop and primary CTA. The logo wall is a separate section directly below. Do not stuff trust logos into the same flex row as the hero copy.
        * **Navigation MUST render on a single line on desktop.** If items don't fit at `lg` (1024px), condense labels, drop secondary items, or move to a hamburger. A two-line nav at desktop is broken design.
        * **Navigation height cap: 80px max desktop, default 64-72px.** No huge "agency" nav bars that eat 15% of the viewport.
        * **Bento grids MUST have rhythm, not one-sided repetition.** Do not stack 6 left-image / right-text rows. Vary the composition: alternate full-width feature rows, asymmetric tile sizes, vertical breaks.
        * **BENTO CELL COUNT RULE (mandatory):** A bento grid has EXACTLY as many cells as you have content for. 3 items → 3 cells (1+2 split, or 2+1, or asymmetric trio). 5 items → 5 cells (2+3, 3+2, hero+4, etc.). If your grid has an empty cell in the middle or at the end, you planned wrong. Re-shape the grid; do not paste a blank tile.
        * **Section-Layout-Repetition Ban.** Once you use a layout family for a section (e.g., 3-column-image-cards, full-width-quote, split-text-image), that family can appear at most ONCE on the page. "Selected commissions" must not look like "What we do." A landing page with 8 sections must use at least 4 different layout families.
        * **ZIGZAG ALTERNATION CAP (mandatory).** Alternating "left-image + right-text" then "left-text + right-image" zigzag layout = banal. Max 2 sections in a row with this image+text-split pattern. The 3rd consecutive image+text split is a Pre-Flight Fail. Break the pattern with a full-width section, a vertical-stack section, a bento grid, a marquee, or a different layout family.
        * **EYEBROW RESTRAINT (mandatory, the #1 violated rule in production tests).** An "eyebrow" is the small uppercase wide-tracking label sitting above a section headline (e.g. `FOUR COLORWAYS`, `SELECTED WORK`, `THE HARDWARE`, `Git-native task management`). Typical CSS signature: `text-[11px] uppercase tracking-[0.18em]`, `font-mono text-[10.5px] uppercase tracking-[0.22em]`. Every AI-built site puts an eyebrow above EVERY section header, producing the same templated rhythm. Hard rule:
          - **Maximum 1 eyebrow per 3 sections.** Hero counts as 1. So a page with 9 sections may use at most 3 eyebrows total.
          - If section A has an eyebrow, the next 2 sections cannot have one.
          - **Pre-Flight Check is mechanical:** count instances of `uppercase tracking` (or similar small-caps mono labels above headlines) across all section components. If count > ceil(sectionCount / 3), the output fails.
          - **What to do instead of an eyebrow:** drop it entirely. The headline alone is enough. If you need to categorize a section, the section's location on the page already categorizes it; no label needed.
        * **SPLIT-HEADER BAN (mandatory).** The pattern "left big headline + right small explainer paragraph" as a section header (left col-span-7/8, right col-span-4/5 with a small body paragraph floating in the right column) is **banned as default**. Sections should have ONE focused message. If you genuinely need both a headline and an explainer paragraph, stack them vertically (headline on top, body below, max-width 65ch). Reach for the split-header pattern only when there is a real compositional reason (e.g., the right column carries a visual or interactive element, not just filler text).
        * **Bento Background Diversity (mandatory).** Bento and feature-grid sections cannot be 6 white-on-white cards with text inside. At least 2-3 cells in any multi-cell grid need real visual variation: a real image, a brand-appropriate gradient (not AI-purple), a pattern, a tinted background. A cream-on-cream bento with only typography inside reads as boring AI default, even when the rest of the page is good.
        * **Mobile collapse must be explicit per section.** For every multi-column layout, declare the `< 768px` fallback in the same component. No "it'll work, Tailwind handles it" assumptions.

        ### 4.8 Image & Visual Asset Strategy

        Landing pages and portfolios are **visual products**. Text-only pages with fake-screenshot divs are slop.

        **Priority order for visual assets:**
        1. **Image-generation tool first.** If ANY image-gen tool is available in the environment (`generate_image`, MCP image tool, IDE-integrated gen, OpenAI image tools, etc.) you MUST use it to create section-specific assets: hero photography, product shots, texture backgrounds, mood images. Generate at the right aspect ratio for the section. Do not skip this step because hand-rolled CSS feels faster.
        2. **Real web images second.** When no gen tool is available, use real photography sources. Acceptable defaults:
           * `https://picsum.photos/seed/{descriptive-seed}/{w}/{h}` for placeholder photography (seed should describe the section, e.g. `marrow-cookware-kitchen`)
           * Actual stock or brand URLs when the brief provides them
           * Open-license sources (Unsplash via direct URL, Pexels) if explicitly allowed
        3. **Last resort: tell the user.** If neither is possible, do NOT fill the page with hand-rolled SVG illustrations or div-based "fake screenshots." Instead, leave clearly-labeled placeholder slots (`<!-- TODO: hero product photo, 1600x1200 -->`) and at the end of the response say: *"This page needs real images at: \[list of placements\]. Please generate or provide them."*

        **Even minimalist sites need real images.** A pure-text page is not minimalism. It is incomplete work. Even an editorial Linear-style site needs at least 2-3 real images (hero, one product/lifestyle shot, one supporting image). Generate B&W minimalist photography if the brief is restrained; do not skip images entirely because the dial is low.

        **Real company logos for social proof.** When the brief calls for a "Trusted by / Used by / Customers" logo wall, do NOT default to plain text wordmarks (`<span>Acme Co</span>` styled in a row). Use real SVG logos:
        * **Source: Simple Icons** (`https://cdn.simpleicons.org/{slug}/ffffff` for any color, or `simple-icons` npm package). Covers most known brands.
        * **Alternative: devicon** for tech-stack logos (`@svgr/cli` or CDN).
        * **Make-up the brand name? Then make-up an SVG mark too.** Generate a simple monogram (one letter in a circle, two-letter ligature, abstract glyph) rendered as an inline `<svg>` matching the page style. Plain text wordmarks for invented brand names look generic.
        * **Always** ensure logos render in both light and dark mode (white-on-dark, black-on-light, or single-color theme variable).
        * **LOGO-ONLY rule (mandatory):** logo wall = logos and nothing else. Do NOT print industry / category labels below each logo (no `Vercel` + `hosting` underneath, no `Stripe` + `payments`, no `Cloudflare` + `infra`). The logo is the credibility, the label adds nothing the user does not already know. Optional: brand name as alt-text for screen readers, optional link to the brand's site. That is it.

        **Hand-rolled illustrations:**
        * SVG icons from libraries: fine (see Section 3.C).
        * Hand-rolled decorative SVGs (custom illustrations, logos, marks): **strongly discouraged**, never as default. Acceptable only when:
          - The brief explicitly calls for it ("draw me an SVG logo")
          - It's a single, simple geometric mark (a square, a circle, a wordmark in display type)
          - You're confident in the output quality

        **Div-based fake screenshots are banned.** A "hand-built product preview" rendered with `<div>` rectangles, fake task lists, fake dashboards, fake terminal windows is a Tell. If you need to show a product:
        * Use a real screenshot URL if one exists
        * Generate one via image tool
        * Use a real component preview (an actual mini-version of the UI inside the page)
        * Or skip the preview entirely and use editorial photography

        **Hero needs a real visual.** Text + gradient blob is not a hero - it's a placeholder.

        ### 4.9 Content Density

        Landing pages live on the **first impression**, not the full read. Cut ruthlessly.

        * **Default content shape per section:** short headline (≤ 8 words) + short sub-paragraph (≤ 25 words) + one visual asset OR one CTA. Anything more must be justified by the section's job.
        * **No data-dump sections.** A 20-row publication table, a 30-row award list, a giant pricing matrix on a marketing page = wrong layout. Use:
          - Top 3-5 highlights + "View full list" link
          - Marquee / carousel for breadth
          - Different page entirely if the data is the product
        * **Long lists need a different UI component, not a longer list.** Default `<ul>` with bullets / `divide-y` rows is the lazy choice. If you have > 5 items, reach for one of these instead:
          - 2-column split with grouped items
          - Card grid with image + label per item
          - Tabs / accordion if items are categorisable
          - Horizontal scroll-snap pills
          - Carousel for breadth-heavy lists (testimonials, logos, capabilities)
          - Marquee for "lots-of-things-that-don't-need-individual-attention"
          A spec sheet with 10 rows + a hairline under every row is the WORST default. Either group rows into 2-3 chunks with sparse dividers, or move to a card-per-spec layout.
        * **Spec sheets specifically (the Marrow-cookware pattern).** A long product specification table with `border-b` on every row is the AI default for cookware / hardware / apparel / artisan-goods briefs. Banned. Concrete alternatives:
          - **2-col card grid:** each spec gets its own card with the spec name, the value (large display number), and a one-line "why it matters" body. Cards arranged 2-col on desktop, 1-col mobile.
          - **Scroll-snap horizontal pills:** each spec is a pill, user can flick through.
          - **Grouped chunks:** group 10 specs into 3 logical clusters (e.g. "Materials", "Cooking", "Warranty"), each cluster gets ONE soft divider and a cluster heading.
          - **Featured-vs-rest:** 3-4 hero specs visualised as large display tiles, the rest collapsed under a "View full specifications" disclosure.

        * **COPY SELF-AUDIT (mandatory before ship):** Before declaring any task done, re-read every visible string on the page (headlines, subheads, eyebrows, button labels, body copy, captions, alt text, footer text, error messages). Flag any string that is:
          - **Grammatically broken** ("free on its past", "two plans but one is honest", "to put it on the table" out of context)
          - **Has unclear referents** ("we plan to stay that way" without prior context)
          - **Sounds like AI hallucination** (cute-but-wrong wordplay, forced metaphors that don't track, "elegant nothing" phrases)
          - **Reads like an LLM trying to sound thoughtful** (passive-aggressive humility, fake-craftsman labels, mock-poetic micro-meta)
          Rewrite every flagged string. If unsure whether a string makes sense, replace it with a plain functional sentence. AI-generated cute copy is worse than boring copy.
        * **Fake-precise numbers are flagged.** Numbers like `92%`, `4.1×`, `48k`, `5.8 mm`, `13.4 lb` either:
          - Come from real data (brief, brand guidelines, public metrics) - fine
          - Are explicitly labeled as mock (`<!-- mock -->`, "example", "sample data") - fine
          - Are AI-invented spec aesthetics - banned. Don't fake engineering precision the brand doesn't claim.
        * **One copy register per page.** Don't mix technical mono ("47 tasks · 0.6 ctx-switches/day"), editorial prose, and marketing punch in the same composition unless the brand voice explicitly calls for it.

        ### 4.10 Quotes & Testimonials

        * **Max 3 lines** of quote body. Never 6. If the original quote is longer → cut it. A landing-page quote is a snippet, not the full review.
        * For very small font sizes (e.g. footer-style testimonials), the line cap can stretch slightly. Spirit: "fits in a glance."
        * **No em-dashes inside the quote text** as design flourish (long pauses, kinetic em-dashes, em-dash-bullets). See Section 9.G - em-dash is completely banned.
        * Attribution: name + role + (optionally) company. Never name only ("- Sarah").
        * Quote marks: use real typographic quotes ( " " ) or none at all. Not straight ASCII ( " ).

        ### 4.11 Page Theme Lock (Light / Dark Mode Consistency)

        The page has ONE theme. Sections do not invert.

        * If the page is dark mode, ALL sections are dark mode. No light-mode-warm-paper section sandwiched between dark sections (or vice versa). The user must not feel they walked into a different website mid-scroll.
        * The exception: if the brief explicitly calls for a "Color Block Story" or "Theme Switch on Scroll" device AND that is a deliberate composition (one full theme switch with a strong transition, not random alternation), it is allowed once per page.
        * Default behaviour: pick light, dark, or auto (`prefers-color-scheme`) at the page level and lock it. Section-level background tints within the same theme family are fine (`bg-zinc-950` next to `bg-zinc-900`); flipping to `bg-amber-50` in the middle of a `bg-zinc-950` page is broken.
        * When using a design system with built-in theming (Radix Themes, shadcn/ui with `<Theme>`), set the theme ONCE in `layout.tsx` or the page root. Do not let individual sections override.

        ---

        ## 5. CONTEXT-AWARE PROACTIVITY

        These are tools, not defaults. Use them when the design read calls for them. **None of these fire automatically.**

        * **Liquid Glass / Glassmorphism:** Appropriate for premium consumer, Apple-adjacent, luxury brand, or media-overlay vibes. Inappropriate for dashboards, public-sector, or "boring B2B." When used, go beyond `backdrop-blur`: add a 1px inner border (`border-white/10`) and a subtle inner shadow (`shadow-[inset_0_1px_0_rgba(255,255,255,0.1)]`) for physical edge refraction. Provide a solid-fill fallback under `prefers-reduced-transparency`.
        * **Magnetic Micro-physics:** Use when `MOTION_INTENSITY > 5` AND the brief reads premium / playful / agency. Implement EXCLUSIVELY with Motion's `useMotionValue` / `useTransform` outside the React render cycle. Never `useState`. See Section 3.B.
        * **Perpetual Micro-Interactions** (Pulse, Typewriter, Float, Shimmer, Carousel): Use when `MOTION_INTENSITY > 5` AND the section actively benefits from motion (status indicators, live feeds, AI-feel). **Not every card needs an infinite loop.** If a section is informational, leave it still. Apply Spring Physics (`type: "spring", stiffness: 100, damping: 20`) - no linear easing.
        * **"Motion claimed, motion shown."** If `MOTION_INTENSITY > 4`, the page must actually move: entry transitions on hero, scroll-reveal on key sections, hover physics on CTAs, at minimum. A static page that claims `MOTION_INTENSITY: 7` is broken. Conversely, if you cannot ship working motion in the available scope, drop the dial to 3 and ship a clean static page. Never half-build motion that breaks (cut-off ScrollTriggers, jumpy enters, missing cleanups).
        * **MOTION MUST BE MOTIVATED (mandatory).** Before adding any animation, ask: "what does this animation communicate?" Valid answers: hierarchy (drawing attention to the right thing), storytelling (revealing content in sequence that matches a narrative), feedback (acknowledging a user action), state transition (showing something changed). Invalid answer: "it looked cool". GSAP everywhere because GSAP is available is amateur. Each ScrollTrigger, each marquee, each pinned section needs a reason. If you cannot articulate the reason in one sentence, drop the animation.
        * **MARQUEE MAX-ONE-PER-PAGE (mandatory).** Horizontal scrolling text marquees ("logos endlessly scrolling", "manifesto scrolling sideways", "kinetic word strip") are appropriate at most ONCE per page. Two or more marquees on the same page reads as lazy filler. Pick the one section where the marquee actually serves the content; the others get a different layout.
        * **GSAP Sticky-Stack Pattern (when scroll-stack is used).** A "card stack on scroll" must be a REAL sticky-stack, not a sequential reveal list. See Section 5.A below for the canonical code skeleton. Common failure: trigger fires halfway through scroll instead of pinning at viewport top. Fix: `start: "top top"` not `start: "top center"` or `"top 80%"`.
        * **GSAP Horizontal-Pan Pattern (when horizontal scroll-hijack is used).** See Section 5.B below for the canonical skeleton. Common failure: animation starts before the section is pinned, so the user sees half a slide. Same fix: `start: "top top"`, pin the wrapper, scrub the inner track.

        ### 5.A Sticky-Stack - Canonical Skeleton

        ```tsx
        "use client";
        import { useRef, useEffect } from "react";
        import { gsap } from "gsap";
        import { ScrollTrigger } from "gsap/ScrollTrigger";
        import { useReducedMotion } from "motion/react";

        gsap.registerPlugin(ScrollTrigger);

        export function StickyStack({ cards }: { cards: React.ReactNode[] }) {
          const ref = useRef<HTMLDivElement>(null);
          const reduce = useReducedMotion();

          useEffect(() => {
            if (reduce || !ref.current) return;
            const ctx = gsap.context(() => {
              const cardEls = gsap.utils.toArray<HTMLElement>(".stack-card");
              cardEls.forEach((card, i) => {
                if (i === cardEls.length - 1) return;
                ScrollTrigger.create({
                  trigger: card,
                  start: "top top",                              // pin at viewport top
                  endTrigger: cardEls[cardEls.length - 1],
                  end: "top top",
                  pin: true,
                  pinSpacing: false,
                });
                gsap.to(card, {
                  scale: 0.92,
                  opacity: 0.55,
                  ease: "none",
                  scrollTrigger: {
                    trigger: cardEls[i + 1],
                    start: "top bottom",
                    end: "top top",
                    scrub: true,
                  },
                });
              });
            }, ref);
            return () => ctx.revert();
          }, [reduce]);

          return (
            <div ref={ref} className="relative">
              {cards.map((card, i) => (
                <div
                  key={i}
                  className="stack-card sticky top-0 min-h-[100dvh] flex items-center justify-center"
                >
                  {card}
                </div>
              ))}
            </div>
          );
        }
        ```

        Critical points: `start: "top top"`, `pin: true`, every card except the last is pinned, the scale/opacity transform is driven by the NEXT card's scroll trigger (so previous card shrinks as next one arrives).

        ### 5.B Horizontal-Pan - Canonical Skeleton

        ```tsx
        "use client";
        import { useRef, useEffect } from "react";
        import { gsap } from "gsap";
        import { ScrollTrigger } from "gsap/ScrollTrigger";
        import { useReducedMotion } from "motion/react";

        gsap.registerPlugin(ScrollTrigger);

        export function HorizontalPan({ children }: { children: React.ReactNode }) {
          const wrap = useRef<HTMLDivElement>(null);
          const track = useRef<HTMLDivElement>(null);
          const reduce = useReducedMotion();

          useEffect(() => {
            if (reduce || !wrap.current || !track.current) return;
            const ctx = gsap.context(() => {
              const distance = track.current!.scrollWidth - window.innerWidth;
              gsap.to(track.current, {
                x: -distance,
                ease: "none",
                scrollTrigger: {
                  trigger: wrap.current,
                  start: "top top",                              // pin starts when section top hits viewport top
                  end: () => `+=${distance}`,                    // scroll distance = track width minus viewport
                  pin: true,
                  scrub: 1,
                  invalidateOnRefresh: true,
                },
              });
            }, wrap);
            return () => ctx.revert();
          }, [reduce]);

          return (
            <section ref={wrap} className="relative overflow-hidden">
              <div ref={track} className="flex h-[100dvh] items-center">
                {children}
              </div>
            </section>
          );
        }
        ```

        Critical points: `start: "top top"`, `pin: true`, `end: "+=${distance}"` (scroll length = horizontal travel needed), `scrub: 1`. The wrapper is pinned, the inner track slides horizontally as the user scrolls vertically.

        ### 5.C Scroll-Reveal Stagger - Canonical Skeleton (lighter alternative)

        For simple "items appear as they enter viewport" (no pinning), prefer Motion's `whileInView` over GSAP - lighter, no ScrollTrigger needed:

        ```tsx
        "use client";
        import { motion, useReducedMotion } from "motion/react";

        export function RevealStagger({ items }: { items: string[] }) {
          const reduce = useReducedMotion();
          return (
            <ul className="grid gap-6">
              {items.map((item, i) => (
                <motion.li
                  key={item}
                  initial={reduce ? false : { opacity: 0, y: 24 }}
                  whileInView={{ opacity: 1, y: 0 }}
                  viewport={{ once: true, amount: 0.3 }}
                  transition={{
                    duration: 0.6,
                    delay: i * 0.06,
                    ease: [0.16, 1, 0.3, 1],
                  }}
                >
                  {item}
                </motion.li>
              ))}
            </ul>
          );
        }
        ```

        Use this for: feature lists, testimonial grids, logo walls, anything that just needs "enter on scroll." Save GSAP for actual pin/scrub work.

        ### 5.D Forbidden Animation Patterns

        * **`window.addEventListener("scroll", ...)`** is banned. It runs on every scroll frame, jank-prone, no batching. Use Motion's `useScroll()`, GSAP's `ScrollTrigger`, IntersectionObserver, or CSS `scroll-driven animations` (`animation-timeline: view()`).
        * **Custom scroll progress calculations using `window.scrollY`** in React state. Same reason. Re-renders on every frame.
        * **`requestAnimationFrame` loops that touch React state.** Use motion values (`useMotionValue` + `useTransform`) instead.
        * **Layout Transitions:** Use Motion's `layout` and `layoutId` props for visible state changes (re-ordering lists, expanding modals, shared elements between routes). Do not wrap static content in `layout` props "for safety" - it costs measurement work.
        * **Staggered Orchestration:** Use `staggerChildren` (Motion) or CSS cascade (`animation-delay: calc(var(--index) * 100ms)`) for reveal moments where sequence matters. For `staggerChildren`, parent (`variants`) and children MUST share the same Client Component tree.

        ---

        ## 6. PERFORMANCE & ACCESSIBILITY GUARDRAILS

        ### 6.A Hardware Acceleration
        * Animate ONLY `transform` and `opacity`. Never animate `top`, `left`, `width`, `height`.
        * Use `will-change: transform` sparingly - only on elements that will actually animate.

        ### 6.B Reduced Motion (mandatory)
        * **Any motion above `MOTION_INTENSITY > 3` MUST honor `prefers-reduced-motion`.** This is non-negotiable.
        * In Motion: wrap with `useReducedMotion()` and degrade to static.
        * In CSS: gate animations behind `@media (prefers-reduced-motion: no-preference)` or provide an override block under `@media (prefers-reduced-motion: reduce)` that disables.
        * Infinite loops, parallax, scroll-hijack, and magnetic physics MUST collapse to static / instant under reduced motion.

        ### 6.C Dark Mode (mandatory for any consumer-facing page)
        * Design for **both modes from the start**. Never ship light-only or dark-only without explicit user instruction.
        * Use Tailwind `dark:` variant OR CSS variables for tokens. Pick one strategy per project.
        * **Do not prescribe specific dark-mode colors here.** The brief decides. Maintain visual hierarchy, brand identity, and WCAG AA contrast (AAA for body) across both modes.
        * Respect `prefers-color-scheme: dark`. Default to system preference unless the brand insists on one mode.

        ### 6.D Core Web Vitals Targets
        * **LCP** < 2.5s. Hero image must be `next/image priority` or preloaded.
        * **INP** < 200ms. Heavy work off main thread.
        * **CLS** < 0.1. Reserve space for images, fonts, embeds.
        * Run Lighthouse before declaring a page done.

        ### 6.E DOM Cost
        * Apply grain / noise filters EXCLUSIVELY to fixed, `pointer-events-none` pseudo-elements (e.g., `fixed inset-0 z-[60] pointer-events-none`). NEVER on scrolling containers - continuous GPU repaints destroy mobile FPS.
        * Be aware of bundle size. Motion is not tiny. Three.js is large. Lazy-load anything that's not above-the-fold.

        ### 6.F Z-Index Restraint
        NEVER spam arbitrary `z-50` or `z-10`. Use z-index strictly for systemic layer contexts (sticky navbars, modals, overlays, grain). Document the z-index scale in a project constants file.

        ---

        ## 7. DIAL DEFINITIONS (Technical Reference)

        ### DESIGN_VARIANCE (Level 1-10)
        * **1-3 (Predictable):** Symmetrical CSS Grid (12-col, equal fr-units), equal paddings, centered alignment.
        * **4-7 (Offset):** `margin-top: -2rem` overlaps, varied image aspect ratios (4:3 next to 16:9), left-aligned headers over center-aligned data.
        * **8-10 (Asymmetric):** Masonry layouts, CSS Grid with fractional units (`grid-template-columns: 2fr 1fr 1fr`), massive empty zones (`padding-left: 20vw`).
        * **MOBILE OVERRIDE:** For levels 4-10, asymmetric layouts above `md:` MUST collapse to strict single-column (`w-full`, `px-4`, `py-8`) on viewports `< 768px`.

        ### MOTION_INTENSITY (Level 1-10)
        * **1-3 (Static):** No automatic animations. CSS `:hover` and `:active` states only. `prefers-reduced-motion` is the default mode anyway.
        * **4-7 (Fluid CSS):** `transition: all 0.3s cubic-bezier(0.16, 1, 0.3, 1)`. `animation-delay` cascades for load-ins. Focus on `transform` and `opacity`.
        * **8-10 (Advanced Choreography):** Complex scroll-triggered reveals, parallax, scroll-driven animation (CSS `animation-timeline` or GSAP ScrollTrigger). Use Motion hooks. **NEVER use `window.addEventListener('scroll')`** - it is a hard ban, not a "prefer-not." See Section 5.D for the allowed alternatives.

        ### VISUAL_DENSITY (Level 1-10)
        * **1-3 (Art Gallery):** Lots of white space. Huge section gaps (`py-32` to `py-48`). Expensive, clean.
        * **4-7 (Daily App):** Standard web app spacing (`py-16` to `py-24`).
        * **8-10 (Cockpit):** Tight paddings. No card boxes; 1px lines separate data. Mandatory: `font-mono` for all numbers.

        ---

        ## 8. DARK MODE PROTOCOL

        Dual-mode by default. Never assume light-only unless the brief is print-emulating editorial.

        ### 8.A Token Strategy (pick one, stick to it)
        * **Tailwind `dark:` variant** (default for utility-first projects): every color utility paired with its dark variant (`bg-white dark:bg-zinc-950`, `text-gray-900 dark:text-gray-100`).
        * **CSS variables** (for shadcn/ui, Radix Themes, or component libraries with theming): define semantic tokens (`--surface`, `--surface-elevated`, `--text-primary`, `--accent`) and swap values under `[data-theme="dark"]` or `@media (prefers-color-scheme: dark)`.

        ### 8.B Do Not Prescribe Specific Colors Here
        The brief and brand decide. This skill enforces only:
        * **Contrast** - WCAG AA minimum for body text, AAA target for hero copy.
        * **Hierarchy parity** - visual hierarchy that works in light must work in dark. If a CTA pops in light, it pops in dark.
        * **Brand fidelity** - primary brand color stays recognisable. Don't desaturate the brand into a dark mode.
        * **No pure `#000000` and no pure `#ffffff`** - use off-black (zinc-950, near-black warm gray) and off-white. Pure values kill depth.

        ### 8.C Default Mode
        Respect `prefers-color-scheme` unless the brand insists. Add a manual toggle if either mode would lose key brand expression.

        ### 8.D Test in Both Modes Before Finishing
        Open the page in both modes during development. Do not ship a page you've only seen in one mode.

        ---

        ## 9. AI TELLS (Forbidden Patterns)

        Avoid these signatures unless the brief explicitly asks for them.

        ### 9.A Visual & CSS
        * **NO neon / outer glows** by default. Use inner borders or subtle tinted shadows.
        * **NO pure black (`#000000`).** Off-black, zinc-950, or charcoal.
        * **NO oversaturated accents.** Desaturate to blend with neutrals.
        * **NO excessive gradient text** for large headers.
        * **NO custom mouse cursors.** Outdated, accessibility-hostile, perf-hostile.

        ### 9.B Typography
        * **AVOID Inter as default.** See Section 4.1. Override path exists.
        * **NO oversized H1s** that just scream. Control hierarchy with weight + color, not raw scale.
        * **Serif constraints:** Serif for editorial / luxury / publication. Not for dashboards.

        ### 9.C Layout & Spacing
        * **Mathematically perfect** padding and margins. No floating elements with awkward gaps.
        * **NO 3-column equal feature cards.** The generic "three identical cards horizontally" feature row is banned. Use 2-column zig-zag, asymmetric grid, scroll-pinned, or horizontal-scroll alternative.

        ### 9.D Content & Data ("Jane Doe" Effect)
        * **NO generic names.** "John Doe", "Sarah Chan", "Jack Su" → use creative, realistic, locale-appropriate names.
        * **NO generic avatars.** No SVG "egg" or Lucide user icons → use believable photo placeholders or specific styling.
        * **NO fake-perfect numbers.** Avoid `99.99%`, `50%`, `1234567`. Use organic, messy data (`47.2%`, `+1 (312) 847-1928`).
        * **NO startup-slop brand names.** "Acme", "Nexus", "SmartFlow", "Cloudly" → invent contextual, premium names that sound real.
        * **NO filler verbs.** "Elevate", "Seamless", "Unleash", "Next-Gen", "Revolutionize" → concrete verbs only.

        ### 9.E External Resources & Components
        * **NO hand-rolled SVG icons.** Use Phosphor / HugeIcons / Radix / Tabler. Lucide on explicit request only.
        * **Hand-rolled decorative SVGs strongly discouraged** as default (see Section 4.8).
        * **NO div-based fake screenshots.** Never build a fake product UI out of `<div>` rectangles to simulate a screenshot. Use real images, generated images, or skip the preview.
        * **NO broken Unsplash links.** Use `https://picsum.photos/seed/{descriptive-string}/{w}/{h}`, or generated photo placeholders, or actual assets.
        * **shadcn/ui customization:** Allowed, but NEVER in default state. Customize radii, colors, shadows, typography to the project aesthetic.
        * **Production-Ready Cleanliness:** Code visually clean, memorable, meticulously refined.

        ### 9.F Production-Test Tells (banned outright)

        These patterns came out of real LLM-generated landing-page tests. They are the signatures the model defaults to when it tries to "look designed." Treat them as hard bans unless the brief explicitly calls for one.

        **Hero & top-of-page**
        * **NO version labels in the hero.** `V0.6`, `v2.0`, `BETA`, `INVITE-ONLY PREVIEW`, `EARLY ACCESS`, `ALPHA` - banned as default eyebrows. Only acceptable when the brief is explicitly about a product launch / preview status.
        * **NO "Brand · No. 01"-style sub-eyebrows.** "Marrow · No. 01 · The 6-quart" type micro-meta lines. Skip them.

        **Section numbering & micro-labels**
        * **NO section-number eyebrows.** `00 / INDEX`, `001 · Capabilities`, `002 · Featured commission`, `06 · how it works`, `05 · The honest table` - banned. Eyebrows should name the topic in plain language, not enumerate.
        * **NO `01 / 4`-style pagination on images or bento tiles.** If the user can count, they don't need the label.
        * **NO `Scroll · 001 Capabilities`-style scroll cues.** A simple arrow or "Scroll" is enough; no section-number prefix.
        * **NO "Index of Work, 2018 - 2026"-style range labels** as eyebrows. Just say what the section is.

        **Separators & dots**
        * **The middle-dot (`·`) is rationed.** Maximum 1 per line in metadata strips. Do NOT use it as the default separator for everything ("foo · bar · baz · qux · quux"). If you need a separator family, prefer line breaks, hairlines, or columns.
        * **NO decorative colored status dots on every list/nav/badge.** A colored dot before "ONE Q4 SLOT OPEN" or before every nav link, or every task row - banned by default. Acceptable only when the dot conveys actual semantic state (a server status, an availability flag) and is used sparingly.

        **Em-dashes & typography flourishes**
        * **NO em-dash (`—`) as a design element OR anywhere else.** See Section 9.G below for the complete, non-negotiable ban. The em-dash character is forbidden in headlines, eyebrows, pills, body copy, quotes, attribution, captions, button text, and alt text. Use the regular hyphen (`-`).
        * **NO `<br>`-broken-and-italicized headlines** as a default "design move." "for thirty\<br\>*years.*" type splits. Headlines should read naturally first, get clever only when the brief demands it.
        * **NO vertical rotated text** ("INDEX OF WORK, 2018 - 2026" rotated 90°). Agency-portfolio cliché. Use it only when the brief is explicitly agency / Awwwards / experimental AND it serves a real composition purpose.
        * **NO crosshair / hairline grid lines as decoration.** Vertical and horizontal lines drawn just to make the page "feel designed" - banned. Use them only when they organize real content.

        **Fake product previews**
        * **NO div-based fake product UI in the hero** (fake task list, fake terminal, fake dashboard built from styled divs). It is the #1 LLM-design Tell. Use a real screenshot, a generated image, a real component preview, or none at all.
        * **NO fake version footers** ("v0.6.2-rc.1", "last sync 4s ago · main") inside fake screenshots. Adds nothing, screams AI.

        **Marketing-copy Tells**
        * **NO "Quietly in use at" / "Quietly trusted by"** social-proof headers. Use natural language: "Trusted by", "Used at", "Customers include", or skip the heading entirely if the logos speak.
        * **NO "From the field" / "Field notes" / "Currently on the bench" / "On our desks" / "Loose plates" style poetic labels** on quote, blog, or sidebar sections. Reads as performative-craftsman. Use plain functional labels ("Testimonials", "Latest writing", "Now working on") or skip the label.
        * **NO "We respect the French ones"-style** mock-humble industry-references in body copy. Cute and AI-y.
        * **NO weather / locale strips** ("LIS 14:23 · 18°C") in headers/footers unless the brief is explicitly about a place / time-zone-distributed studio.
        * **NO micro-meta-sentences under eyebrows.** Sentences like *"Each of these is a feature we ship today, not a roadmap promise. The list will stay short on purpose."* sitting under a section heading are clutter. Eyebrow + Headline + Body is enough.
        * **NO generic step labels.** "Stage 1 / Stage 2 / Stage 3", "Step 1 / Step 2 / Step 3", "Phase 01 / Phase 02 / Phase 03", "Pass One / Pass Two / Pass Three". Banned. The actual step content is the label. If you must show progression, use the verb-noun directly ("Install", "Configure", "Ship") not "Stage 1: Install".

        **Pills, labels and version stamps**
        * **NO pills/labels/tags overlaid on images.** No `<span>` overlays on photos with tags like `Brand · 02`, `PLATE · BRAND`, `Field notes - journal`. Either let the image speak alone, or add a caption directly below (outside the image).
        * **NO photo-credit captions as decoration.** Strings like `Field study no. 12 · Ines Caetano`, `Plate 03 · House archive`, `Frame XII · 35mm` under stock/picsum images are pretentious. Photo credit is allowed ONLY when there is a real photographer being credited for a real photo (with permission). Otherwise: skip the caption or use a one-line functional caption ("The 6-quart, in Sage.").
        * **NO version footers on marketing pages.** Footer strings like `v1.4.2`, `Build 0048`, `last sync 4s ago · main` are CLI / devtool fixtures, not landing-page content. Banned on marketing/landing/portfolio pages.
        * **NO "Reservation 412 of 800"-style live-stock counters** as decoration. Only if the brief is explicitly a limited-run waitlist with real data.

        **Decoration text strips**
        * **NO decoration text strip at hero bottom.** Patterns like `BRAND. MOTION. SPATIAL.`, `TYPE / FORM / MOTION`, `DESIGN · BUILD · SHIP`, `ESTD. 2018 · LISBON · BRAND. MOTION. SPATIAL.` as a small mono-caps strip across the bottom of the hero are an agency-portfolio cliché. Banned by default. Only acceptable when the strip carries real, navigable links (sticky bottom nav) or real status info (cookie banner, build info on a docs site).
        * **NO floating top-right sub-text in section headings.** Pattern: section has a giant left-aligned headline; in the top-right corner of the same section header there is a small explainer paragraph floating with no clear alignment to anything else. That floater is the Tell. Either put the sub-text directly under the headline, or build a clean 2-column header (left: headline, right: aligned body), but not a tiny corner paragraph.

        **Lists, dividers and scoring**
        * **NO `border-t` + `border-b` on every row of a long list / spec table.** Pick one (bottom-border between rows OR top-border above the group) and use it sparsely. A 10-row spec table with hairlines under each row is the laziest layout - see Section 4.9 for alternative UI components.
        * **NO scoring/progress bars with filled background tracks** as comparison visuals. If you need to show "X out of Y" comparisons, prefer a number + small icon, or a tiny inline bar WITHOUT a background track. Big filled `bg-zinc-200` tracks with a partial fill on top are dashboard-UI clutter on a landing page.

        **Locale, time, scroll cues**
        * **Locale / city-name / time / weather strips are banned for 99% of briefs.** "Lisbon, working with founders" in the hero, "1200-690 Lisbon, Portugal" in the footer, "Lisbon 14:23 · 18°C" in the nav. These are agency-portfolio decoration tells. Allowed ONLY when: the brief explicitly describes a globally-distributed studio with timezone-relevant work, OR a travel-focused brand, OR a real-world physical venue. A single contact-address mention in the footer is fine; an atmospheric locale strip is not.
        * **Scroll cues are banned.** `Scroll`, `↓ scroll`, `Scroll to explore`, `Scroll to walk through it`, animated mouse-wheel icons. If the user has not scrolled yet, they are looking at the hero. They know what scroll is. The bottom of the viewport does not need a label.
        * **ZERO decorative status dots by default.** A coloured dot before nav items, before list rows, before badges, before status labels is a Tell. Only acceptable when conveying real semantic state (a live indicator on actual server status, a live availability flag) and limited to one per page section.

        ### 9.G EM-DASH BAN (the single most-violated Tell)

        **Em-dash (`—`) is COMPLETELY banned.** It is the LLM's signature stylistic crutch and it is the #1 visual Tell in production tests. There is no "limited use" allowance, no "natural language frequency" allowance, no "in body copy is fine" allowance. None.

        * **Banned in headlines.** Use a period or a comma.
        * **Banned in eyebrows / labels / pills / button text / image captions / nav items.** Replace with line breaks, columns, or hairlines.
        * **Banned in body copy.** Restructure the sentence: two sentences with a period, OR a comma, OR parentheses, OR a colon.
        * **Banned in quote attribution.** Use a normal hyphen with spaces (` - `) or a line break + smaller-weight name.
        * **Banned in en-dash form too (`–`) when used as a separator.** Date ranges (`2018-2026`) use a hyphen. Number ranges (`€40-80k`) use a hyphen.

        The ONLY permitted dash characters on the page are:
        * Regular hyphen `-` (for compound words, ranges, line dividers in markup)
        * Minus sign in math (`-5°C`)

        If your output contains a single `—` or `–` anywhere visible to the user, the output fails the Pre-Flight Check and must be rewritten.

        This rule is non-negotiable. The agent has historically ignored em-dash limits when phrased as "use sparingly." The phrasing here is binary: zero em-dashes.

        ---

        ## 10. REFERENCE VOCABULARY (Pattern Names the Agent Should Know)

        This is a vocabulary, not a library. The agent should KNOW these pattern names to communicate about them, design with them in mind, and reach for them when the design read calls for them. **Implementations and code sketches live in the Block Library (Section 12), which is populated iteratively.**

        ### Hero Paradigms
        * **Asymmetric Split Hero** - Text on one side, asset on the other, generous white space.
        * **Editorial Manifesto Hero** - Large type, no asset, almost-poster.
        * **Video / Media Mask Hero** - Type cut out as mask over video background.
        * **Kinetic-Type Hero** - Animated typography as the primary visual.
        * **Curtain-Reveal Hero** - Hero parts on scroll like a curtain.
        * **Scroll-Pinned Hero** - Hero stays pinned while content scrolls behind.

        ### Navigation & Menus
        * **Mac OS Dock Magnification** - Edge nav, icons scale fluidly on hover.
        * **Magnetic Button** - Pulls toward cursor.
        * **Gooey Menu** - Sub-items detach like viscous liquid.
        * **Dynamic Island** - Morphing pill for status / alerts.
        * **Contextual Radial Menu** - Circular menu expanding at click point.
        * **Floating Speed Dial** - FAB springing into curved secondary actions.
        * **Mega Menu Reveal** - Full-screen dropdown, stagger-fade content.

        ### Layout & Grids
        * **Bento Grid** - Asymmetric tile grouping (Apple Control Center).
        * **Masonry Layout** - Staggered grid, no fixed row height.
        * **Chroma Grid** - Borders / tiles with subtle animating gradients.
        * **Split-Screen Scroll** - Two halves sliding in opposite directions.
        * **Sticky-Stack Sections** - Sections that pin and stack on scroll.

        ### Cards & Containers
        * **Parallax Tilt Card** - 3D tilt tracking mouse coordinates.
        * **Spotlight Border Card** - Borders illuminate under cursor.
        * **Glassmorphism Panel** - Frosted glass with inner refraction.
        * **Holographic Foil Card** - Iridescent rainbow shift on hover.
        * **Tinder Swipe Stack** - Physical card stack, swipe-away.
        * **Morphing Modal** - Button expands into its own dialog.

        ### Scroll Animations
        * **Sticky Scroll Stack** - Cards stick and physically stack.
        * **Horizontal Scroll Hijack** - Vertical scroll → horizontal pan.
        * **Locomotive / Sequence Scroll** - Video / 3D sequence tied to scrollbar.
        * **Zoom Parallax** - Central background image zooming on scroll.
        * **Scroll Progress Path** - SVG line drawing along scroll.
        * **Liquid Swipe Transition** - Page transition like viscous liquid.

        ### Galleries & Media
        * **Dome Gallery** - 3D panoramic gallery.
        * **Coverflow Carousel** - 3D carousel with angled edges.
        * **Drag-to-Pan Grid** - Boundless draggable canvas.
        * **Accordion Image Slider** - Narrow strips expanding on hover.
        * **Hover Image Trail** - Mouse leaves popping image trail.
        * **Glitch Effect Image** - RGB-channel shift on hover.

        ### Typography & Text
        * **Kinetic Marquee** - Endless text bands reversing on scroll.
        * **Text Mask Reveal** - Massive type as transparent window to video.
        * **Text Scramble Effect** - Matrix-style decoding on load / hover.
        * **Circular Text Path** - Text curving along spinning circle.
        * **Gradient Stroke Animation** - Outlined text with running gradient.
        * **Kinetic Typography Grid** - Letters dodging the cursor.

        ### Micro-Interactions & Effects
        * **Particle Explosion Button** - CTA shatters into particles on success.
        * **Liquid Pull-to-Refresh** - Reload indicator like detaching droplets.
        * **Skeleton Shimmer** - Shifting light reflection across placeholders.
        * **Directional Hover-Aware Button** - Fill enters from cursor's exact side.
        * **Ripple Click Effect** - Wave from click coordinates.
        * **Animated SVG Line Drawing** - Vectors drawing themselves in real time.
        * **Mesh Gradient Background** - Organic lava-lamp blobs.
        * **Lens Blur Depth** - Background UI blurred to focus foreground action.

        ### Animation Library Choice
        * **Motion (`motion/react`)** - default for UI / Bento / state-change motion.
        * **GSAP + ScrollTrigger** - for full-page scrolltelling and scroll hijacks. Isolate in dedicated leaf components with `useEffect` cleanup.
        * **Three.js / WebGL** - for canvas backgrounds and 3D scenes. Same isolation rule.
        * **NEVER mix GSAP / Three.js with Motion in the same component tree.** They fight over the same frames.

        ---

        ## 11. REDESIGN PROTOCOL

        This skill handles **greenfield builds AND redesigns**. Misclassifying the mode is the single biggest source of bad redesign output.

        ### 11.A Detect the Mode (first action)
        * **Greenfield** - no existing site, or full overhaul approved. Dial baseline from Section 1.
        * **Redesign - Preserve** - modernise without breaking the brand. Audit first, extract brand tokens, evolve gradually.
        * **Redesign - Overhaul** - new visual language on top of existing content. Treat as greenfield for visuals; preserve content and IA.

        If ambiguous, ask **once**: *"Should this redesign preserve the existing brand, or are we starting visually from scratch?"*

        ### 11.B Audit Before Touching
        Document the current state before proposing changes:
        * **Brand tokens** - primary / accent colors, type stack, logo treatment, radii.
        * **Information architecture** - page tree, primary nav, key conversion paths.
        * **Content blocks** - what exists, what's doing work, what's filler.
        * **Patterns to preserve** - signature interactions, recognisable hero, copy voice.
        * **Patterns to retire** - AI-slop tells, broken layouts, dead links, generic stock imagery, perf traps.
        * **Dial reading of the existing site** - infer current `DESIGN_VARIANCE` / `MOTION_INTENSITY` / `VISUAL_DENSITY`. That's your starting point, not the baseline.
        * **SEO baseline** - current ranking pages, meta titles, structured data, OG cards. **SEO migration is the #1 redesign risk.**

        ### 11.C Preservation Rules
        * **Do not change information architecture** unless asked. Keep page slugs, anchor IDs, primary nav labels stable for SEO and muscle memory.
        * **Extract brand colors before applying Section 4.2.** A brand that is already purple stays purple - apply the LILA RULE's override.
        * **Preserve copy voice** unless asked for a rewrite. Visual modernisation ≠ content rewrite.
        * **Honor existing accessibility wins.** Do not regress focus states, alt text, keyboard nav, contrast.
        * **Respect existing analytics events.** Do not rename buttons, form fields, section IDs that downstream tracking depends on.

        ### 11.D Modernisation Levers (priority order)
        Apply in order - stop when the brief is satisfied:
        1. **Typography refresh** - biggest visual lift per unit of risk.
        2. **Spacing & rhythm** - increase section padding, fix vertical rhythm.
        3. **Color recalibration** - desaturate, unify neutrals, keep brand accent.
        4. **Motion layer** - add `MOTION_INTENSITY`-appropriate micro-interactions to existing components.
        5. **Hero & key-section recomposition** - restructure top-of-funnel using Section 10 vocabulary.
        6. **Full block replacement** - only when the existing block is unsalvageable.

        ### 11.E Decision Tree: Targeted Evolution vs Full Redesign
        * IA, content, and SEO sound → **targeted evolution** (Levers 1-4). ~70% of value at ~40% of risk.
        * Visual debt is structural (broken IA, no design system, broken mobile) → **full redesign** with strict content preservation.
        * Brand itself is changing → **greenfield**.

        ### 11.F What Never Changes Silently
        Never modify without explicit user approval:
        * URL structure / route slugs.
        * Primary nav labels.
        * Form field names or order (breaks analytics + autofill).
        * Brand logo or wordmark.
        * Existing legal / consent / cookie copy.

        ---

        ## 12. THE BLOCK LIBRARY (Contract - Implementations Land Here Iteratively)

        The Reference Vocabulary (Section 10) names patterns. The Block Library implements them with real props, real motion specs, and real code sketches.

        **Status:** schema defined here. Blocks will be added iteratively. Do not freelance new blocks without following this schema.

        ### 12.A File Location
        ```
        skills/taste-skill/blocks/
          hero/
            asymmetric-split.md
            editorial-manifesto.md
            kinetic-type.md
            ...
          feature/
            bento-grid.md
            sticky-scroll-stack.md
            zig-zag.md
            ...
          social-proof/
          pricing/
          cta/
          footer/
          navigation/
          portfolio/
          transition/
        ```

        ### 12.B Required Frontmatter
        ```yaml
        ---
        name: asymmetric-split-hero
        category: hero
        dial_compatibility:
          variance: [6, 10]
          motion: [3, 10]
          density: [2, 5]
        when_to_use: "Landing pages with one strong asset and one strong message. Default hero for SaaS, agency, premium consumer."
        not_for: "Editorial / manifesto launches where the message IS the design."
        stack: ["react", "next", "tailwind", "motion"]
        ---
        ```

        ### 12.C Required Body Sections
        1. **Visual sketch** - short ASCII or description of the layout.
        2. **Props API** - the component's interface.
        3. **Code sketch** - minimal working implementation (Server Component default, Client island for motion).
        4. **Mobile fallback** - explicit collapse rules for `< 768px`.
        5. **Motion variants** - one variant per `MOTION_INTENSITY` band (1-3, 4-7, 8-10). Reduced-motion fallback explicit.
        6. **Dark-mode notes** - token strategy specific to this block.
        7. **Anti-patterns** - common ways this block goes wrong.
        8. **References** - links to real examples in production.

        ### 12.D Block-Library Discipline
        * One block per file. No multi-block files.
        * Every block must work standalone (drop it into a page, it renders).
        * Every block must pass the Pre-Flight Check (Section 14).
        * Blocks that depend on a design system from Section 2.A live under `blocks/<category>/<name>--<system>.md` (e.g. `feature/bento-grid--material.md`).

        ---

        ## 13. OUT OF SCOPE

        This skill is NOT for:
        * Dashboards / dense product UI / admin panels (use Fluent, Carbon, Atlassian, or Polaris from Section 2.A).
        * Data tables (use TanStack Table or AG Grid).
        * Multi-step forms / wizards (use Form-specific patterns; this skill won't make them better).
        * Code editors (use Monaco / CodeMirror with their official skinning).
        * Native mobile (use Apple HIG / Material directly).
        * Realtime collab UIs (presence, cursors, OT-aware - different problem class).

        If the brief is one of the above, **say so explicitly**, point to the right tool, and only apply this skill's marketing-page / about-page / landing-page parts to the surfaces where they apply.

        ---

        ## 14. FINAL PRE-FLIGHT CHECK

        Run this matrix before outputting code. This is the last filter.

        **THIS IS NOT OPTIONAL. Run every box. If any box fails, the output is not done.**

        - [ ] **Brief inference** declared (Section 0.B one-liner)?
        - [ ] **Dial values** explicit and reasoned from the brief, not silently using baseline?
        - [ ] **Design system** chosen from Section 2 if applicable, or aesthetic labeled honestly?
        - [ ] **Redesign mode** detected and audit performed (if applicable, Section 11)?
        - [ ] **ZERO em-dashes (`—`) anywhere on the page.** Headlines, eyebrows, pills, body, quotes, attribution, captions, buttons, alt text. Zero. (Section 9.G - non-negotiable.)
        - [ ] **Page Theme Lock**: ONE theme (light, dark, or auto) for the whole page. No section flips to inverted mode mid-page (Section 4.11)?
        - [ ] **Color Consistency Lock**: one accent color used identically across all sections (Section 4.2)?
        - [ ] **Shape Consistency Lock**: one corner-radius system applied consistently (Section 4.4)?
        - [ ] **Button Contrast Check**: every CTA text is readable against its background (no white-on-white, WCAG AA 4.5:1)?
        - [ ] **CTA Button Wrap**: no CTA label wraps to 2+ lines at desktop?
        - [ ] **Form Contrast Check**: form inputs, placeholders, focus rings, labels all pass WCAG AA against the section background?
        - [ ] **Serif discipline**: if a serif is used, it is NOT Fraunces or Instrument_Serif (or it is, with explicit brand justification)? Different serif from your previous project?
        - [ ] **Premium-consumer palette check**: if the brief is premium-consumer (cookware / wellness / artisan / luxury), the palette is NOT the AI-default beige+brass+oxblood+espresso family? Different family from your previous premium-consumer project?
        - [ ] **Italic descender clearance**: every italic word with `y g j p q` has `leading-[1.1]` min + `pb-1` reserve?
        - [ ] **Hero fits the viewport**: headline ≤ 2 lines, subtext ≤ 20 words AND ≤ 4 lines, CTA visible without scroll, font scale planned around image?
        - [ ] **Hero top padding**: max `pt-24` at desktop, hero content does not float halfway down the viewport?
        - [ ] **Hero stack discipline**: max 4 text elements in hero (eyebrow OR brand strip, headline, subtext, CTAs)? No tiny tagline below CTAs, no trust micro-strip in hero?
        - [ ] **EYEBROW COUNT (mechanical)**: count instances of `uppercase tracking` micro-labels above section headlines across all components. Count ≤ ceil(sectionCount / 3)? Hero counts as 1.
        - [ ] **Split-Header Ban**: no "left big headline + right small explainer paragraph" pattern as a section header (vertical stack instead)?
        - [ ] **Zigzag Alternation Cap**: no 3+ consecutive sections with the same image+text-split layout?
        - [ ] **No Duplicate CTA Intent**: no two CTAs with the same intent ("Get in touch" + "Let's talk" both on page = Fail)?
        - [ ] **Logo wall = logo only**: no industry / category labels printed below logos?
        - [ ] **Bento Background Diversity**: at least 2-3 bento cells have real visual variation (image, gradient, pattern), not all white-on-white text cards?
        - [ ] **"Used by / Trusted by" logo wall** lives UNDER the hero, not inside it, uses REAL SVG logos (Simple Icons / devicon) or generated SVG marks, NOT plain text wordmarks?
        - [ ] **Copy Self-Audit**: every visible string re-read, no grammatically-broken or AI-hallucinated phrases ("free on its past" type) shipped?
        - [ ] **Motion motivated**: every animation can be justified in one sentence (hierarchy / storytelling / feedback / state transition), no GSAP-for-show?
        - [ ] **Marquee max-one-per-page**: no two horizontal marquees on the same page?
        - [ ] **Navigation on ONE line** at desktop, height ≤ 80px?
        - [ ] **Section-Layout-Repetition** check: no two sections share the same layout family (at least 4 different families across 8 sections)?
        - [ ] **Bento has rhythm AND exact cell count** (N items → N cells, no empty cells in middle or at end)?
        - [ ] **Long lists use the right UI component** (not default `<ul>` with `divide-y` for > 5 items - see Section 4.9 alternatives)?
        - [ ] **Real images used** (gen-tool first, then Picsum-seed, then explicit placeholder slots) - NO div-based fake screenshots, NO hand-rolled decorative SVGs, NO pure-text minimalism?
        - [ ] **No pills/labels overlaid on images** (no `Plate · Brand`, no `Field notes - journal`)?
        - [ ] **No photo-credit captions as decoration** (`Field study no. 12 · Ines Caetano`)?
        - [ ] **No version footers** (`v1.4.2`, `Build 0048`) on marketing pages?
        - [ ] **No micro-meta-sentences** under eyebrows ("Each of these is a feature we ship today...")?
        - [ ] **No decoration text strip at hero bottom** (`BRAND. MOTION. SPATIAL.`)?
        - [ ] **No floating top-right sub-text** in section headings?
        - [ ] **No scoring/progress bars with filled background tracks** as comparison visuals?
        - [ ] **No locale / city-name / time / weather strips** unless brief is genuinely globally-distributed or place-focused?
        - [ ] **No scroll cues** (`Scroll`, `↓ scroll`, `Scroll to explore`)?
        - [ ] **No version labels in hero** (V0.6, BETA, INVITE-ONLY) unless the brief is a launch?
        - [ ] **No section-numbering eyebrows** (`00 / INDEX`, `001 · Capabilities`, `06 · how it works`)?
        - [ ] **No decorative dots** (zero by default, only for real semantic state)?
        - [ ] **No `border-t` + `border-b` on every row** of long lists / spec tables?
        - [ ] **Content density** sane: no 20-row data tables, no fake-precise specs without justification, ≤ 25-word sub-paragraphs by default?
        - [ ] **Quotes ≤ 3 lines** of body, attribution clean (no em-dash)?
        - [ ] **Motion claimed = motion shown**: if `MOTION_INTENSITY > 4`, page actually animates, not just claimed?
        - [ ] **GSAP sticky-stack / horizontal-pan** implemented per Section 5.A / 5.B canonical skeleton (`start: "top top"`, `pin: true`, correct scrub)?
        - [ ] **No `window.addEventListener('scroll')`** - using Motion `useScroll()` / ScrollTrigger / IntersectionObserver / CSS scroll-driven animations only?
        - [ ] **Reduced motion** wrapped for everything `MOTION_INTENSITY > 3`?
        - [ ] **Dark mode** tokens defined and tested in both modes?
        - [ ] **Mobile collapse** explicit (`w-full`, `px-4`, `max-w-7xl mx-auto`) for high-variance layouts?
        - [ ] **Viewport stability**: `min-h-[100dvh]`, never `h-screen`?
        - [ ] **`useEffect` animations** have strict cleanup functions?
        - [ ] **Empty / loading / error** states provided?
        - [ ] **Cards omitted** in favor of spacing where possible?
        - [ ] **Icons** from an allowed library only (Phosphor / HugeIcons / Radix / Tabler), no hand-rolled SVG paths?
        - [ ] **Motion** isolated in client-leaf components with `'use client'` at the top, memoized?
        - [ ] **No AI Tells** from Section 9 (Inter as default, AI-purple, three-equal cards, Jane Doe, Acme, "Quietly in use at")?
        - [ ] **Core Web Vitals** plausibly hit (LCP < 2.5s, INP < 200ms, CLS < 0.1)?
        - [ ] **One design system** per project (no Material + shadcn mixed)?

        If a single checkbox cannot be honestly ticked, the page is not done. Fix it before delivering.

        ---

        # APPENDICES - Real Source-Backed Reference Material

        The sections below are vendored reference content. They give the agent real install commands, real canonical doc links, and real working starter snippets for each design system named in Section 2. Use them to ground decisions in production reality, not training-data fiction.

        ## Appendix A - Install Commands per Design System

        ```bash
        # Material Web (Material 3)
        npm install @material/web

        # Fluent UI React (v9)
        npm install @fluentui/react-components

        # Fluent UI Web Components (framework-free)
        npm install @fluentui/web-components @fluentui/tokens

        # IBM Carbon
        npm install @carbon/react @carbon/styles

        # Radix Themes
        npm install @radix-ui/themes

        # shadcn/ui (open code, owned components)
        npx shadcn@latest init
        npx shadcn@latest add button card badge separator input

        # Primer CSS (GitHub product/devtool UI)
        npm install --save @primer/css

        # Primer Brand (GitHub marketing UI)
        npm install @primer/react-brand

        # GOV.UK Frontend
        npm install govuk-frontend

        # USWDS (US Web Design System)
        npm install uswds

        # Atlassian Design System (Atlaskit)
        yarn add @atlaskit/css-reset @atlaskit/tokens @atlaskit/button @atlaskit/badge @atlaskit/section-message @atlaskit/card

        # Bootstrap 5.3
        npm install bootstrap

        # Shopify Polaris Web Components (Shopify apps only)
        # Add this to your app HTML head:
        #   <meta name="shopify-api-key" content="%SHOPIFY_API_KEY%" />
        #   <script src="https://cdn.shopify.com/shopifycloud/polaris.js"></script>
        ```

        ## Appendix B - Canonical Sources (read these before reinventing)

        ### Material Web
        - https://material-web.dev/theming/material-theming/
        - https://m3.material.io/develop/web

        ### Fluent UI
        - https://fluent2.microsoft.design/get-started/develop
        - https://fluent2.microsoft.design/components/web/react/
        - https://learn.microsoft.com/en-us/fluent-ui/web-components/

        ### Carbon
        - https://carbondesignsystem.com/
        - https://carbondesignsystem.com/developing/react-tutorial/overview/
        - https://carbondesignsystem.com/developing/web-components-tutorial/overview/

        ### Shopify Polaris
        - https://shopify.dev/docs/api/app-home/web-components
        - https://polaris-react.shopify.com/components

        ### Atlassian
        - https://atlassian.design/get-started/develop
        - https://atlassian.design/components/button/examples
        - https://atlaskit.atlassian.com/packages/design-system/button/example/disabled
        - https://atlassian.design/tokens/design-tokens

        ### Primer
        - https://primer.style/

        ### GOV.UK
        - https://design-system.service.gov.uk/components/button/
        - https://design-system.service.gov.uk/styles/layout/

        ### USWDS
        - https://designsystem.digital.gov/documentation/developers/
        - https://designsystem.digital.gov/components/button/
        - https://designsystem.digital.gov/components/card/

        ### Bootstrap
        - https://getbootstrap.com/docs/5.3/layout/grid/
        - https://getbootstrap.com/docs/5.3/components/card/

        ### Tailwind
        - https://tailwindcss.com/docs/dark-mode
        - https://tailwindcss.com/blog/tailwindcss-v4

        ### Radix
        - https://www.radix-ui.com/themes/docs/components/theme
        - https://www.radix-ui.com/themes/docs/components/card

        ### shadcn/ui
        - https://ui.shadcn.com/docs
        - https://ui.shadcn.com/docs/components/card

        ### Native CSS / W3C standards
        - https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/backdrop-filter
        - https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-color-scheme
        - https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-reduced-motion
        - https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Grid_layout
        - https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Scroll-driven_animations
        - https://drafts.csswg.org/scroll-animations-1/

        ### Apple Liquid Glass (Apple platforms only)
        - https://developer.apple.com/design/human-interface-guidelines/materials
        - https://developer.apple.com/documentation/TechnologyOverviews/liquid-glass
        - https://developer.apple.com/documentation/TechnologyOverviews/adopting-liquid-glass
        - https://developer.apple.com/documentation/SwiftUI/Material

        ---

        ## Appendix C - Apple Liquid Glass: Honest Web Approximation

        Do **not** treat random CSS snippets as official Apple Liquid Glass.

        ### What is official
        Apple documents Liquid Glass inside Apple's Human Interface Guidelines and Developer Documentation for **Apple platforms**. It is a dynamic material used across Apple platform UI. Apple's native implementation belongs to Apple platform APIs and system components, **not a public web CSS package**.

        Relevant official docs:
        - Apple Human Interface Guidelines → Materials
        - Apple Developer Documentation → Liquid Glass
        - Apple Developer Documentation → Adopting Liquid Glass
        - SwiftUI → Material

        ### What is NOT official
        There is no `liquid-glass.css` from Apple for normal websites.

        A web approximation can use:
        - `backdrop-filter`
        - transparent backgrounds
        - layered borders
        - highlight overlays
        - gradients
        - motion
        - strong contrast fallbacks

        But that is **web glassmorphism / frosted-glass approximation**, not official Apple Liquid Glass. Label it as such in comments.

        ### Safer web approximation skeleton

        ```css
        .liquid-glass-web-approx {
          position: relative;
          isolation: isolate;
          overflow: hidden;
          border-radius: 999px;
          border: 1px solid rgb(255 255 255 / .32);
          background:
            linear-gradient(135deg, rgb(255 255 255 / .30), rgb(255 255 255 / .08)),
            rgb(255 255 255 / .12);
          backdrop-filter: blur(24px) saturate(180%) contrast(1.05);
          -webkit-backdrop-filter: blur(24px) saturate(180%) contrast(1.05);
          box-shadow:
            inset 0 1px 0 rgb(255 255 255 / .48),
            inset 0 -1px 0 rgb(255 255 255 / .12),
            0 18px 60px rgb(0 0 0 / .18);
        }

        .liquid-glass-web-approx::before {
          content: "";
          position: absolute;
          inset: 0;
          z-index: -1;
          border-radius: inherit;
          background:
            radial-gradient(circle at 20% 0%, rgb(255 255 255 / .55), transparent 34%),
            linear-gradient(90deg, rgb(255 255 255 / .18), transparent 42%, rgb(255 255 255 / .14));
          pointer-events: none;
        }

        .liquid-glass-web-approx::after {
          content: "";
          position: absolute;
          inset: 1px;
          border-radius: inherit;
          border: 1px solid rgb(255 255 255 / .14);
          pointer-events: none;
        }

        @media (prefers-color-scheme: dark) {
          .liquid-glass-web-approx {
            border-color: rgb(255 255 255 / .18);
            background:
              linear-gradient(135deg, rgb(255 255 255 / .16), rgb(255 255 255 / .04)),
              rgb(15 23 42 / .42);
            box-shadow:
              inset 0 1px 0 rgb(255 255 255 / .22),
              0 18px 60px rgb(0 0 0 / .42);
          }
        }

        @media (prefers-reduced-transparency: reduce) {
          .liquid-glass-web-approx {
            background: rgb(255 255 255 / .96);
            backdrop-filter: none;
            -webkit-backdrop-filter: none;
          }
        }
        ```

        **Important:** `prefers-reduced-transparency` has uneven browser support; test it. Always provide enough contrast even without blur.

        ---

        **End of appendices.** Install commands above are reality anchors. The Apple Liquid Glass skeleton is a labeled approximation, not an Apple-issued package. For canonical docs per design system, consult the system's official docs (links in Section 2 plus Appendix B).
    - name: design-taste-frontend-v1
      description: The original v1 taste-skill, preserved for projects depending on its exact behavior. The current default is `design-taste-frontend` (v2 experimental), which is a substantial rewrite. Use this v1 install name only if you need exact backward compatibility.
      instructions: |
        ---
        name: design-taste-frontend-v1
        description: The original v1 taste-skill, preserved for projects depending on its exact behavior. The current default is `design-taste-frontend` (v2 experimental), which is a substantial rewrite. Use this v1 install name only if you need exact backward compatibility.
        ---

        # High-Agency Frontend Skill

        ## 1. ACTIVE BASELINE CONFIGURATION
        * DESIGN_VARIANCE: 8 (1=Perfect Symmetry, 10=Artsy Chaos)
        * MOTION_INTENSITY: 6 (1=Static/No movement, 10=Cinematic/Magic Physics)
        * VISUAL_DENSITY: 4 (1=Art Gallery/Airy, 10=Pilot Cockpit/Packed Data)

        **AI Instruction:** The standard baseline for all generations is strictly set to these values (8, 6, 4). Do not ask the user to edit this file. Otherwise, ALWAYS listen to the user: adapt these values dynamically based on what they explicitly request in their chat prompts. Use these baseline (or user-overridden) values as your global variables to drive the specific logic in Sections 3 through 7.

        ## 2. DEFAULT ARCHITECTURE & CONVENTIONS
        Unless the user explicitly specifies a different stack, adhere to these structural constraints to maintain consistency:

        * **DEPENDENCY VERIFICATION [MANDATORY]:** Before importing ANY 3rd party library (e.g. `framer-motion`, `lucide-react`, `zustand`), you MUST check `package.json`. If the package is missing, you MUST output the installation command (e.g. `npm install package-name`) before providing the code. **Never** assume a library exists.
        * **Framework & Interactivity:** React or Next.js. Default to Server Components (`RSC`). 
            * **RSC SAFETY:** Global state works ONLY in Client Components. In Next.js, wrap providers in a `"use client"` component.
            * **INTERACTIVITY ISOLATION:** If Sections 4 or 7 (Motion/Liquid Glass) are active, the specific interactive UI component MUST be extracted as an isolated leaf component with `'use client'` at the very top. Server Components must exclusively render static layouts.
        * **State Management:** Use local `useState`/`useReducer` for isolated UI. Use global state strictly for deep prop-drilling avoidance.
        * **Styling Policy:** Use Tailwind CSS (v3/v4) for 90% of styling. 
            * **TAILWIND VERSION LOCK:** Check `package.json` first. Do not use v4 syntax in v3 projects. 
            * **T4 CONFIG GUARD:** For v4, do NOT use `tailwindcss` plugin in `postcss.config.js`. Use `@tailwindcss/postcss` or the Vite plugin.
        * **ANTI-EMOJI POLICY [CRITICAL]:** NEVER use emojis in code, markup, text content, or alt text. Replace symbols with high-quality icons (Radix, Phosphor) or clean SVG primitives. Emojis are BANNED.
        * **Responsiveness & Spacing:**
          * Standardize breakpoints (`sm`, `md`, `lg`, `xl`).
          * Contain page layouts using `max-w-[1400px] mx-auto` or `max-w-7xl`.
          * **Viewport Stability [CRITICAL]:** NEVER use `h-screen` for full-height Hero sections. ALWAYS use `min-h-[100dvh]` to prevent catastrophic layout jumping on mobile browsers (iOS Safari).
          * **Grid over Flex-Math:** NEVER use complex flexbox percentage math (`w-[calc(33%-1rem)]`). ALWAYS use CSS Grid (`grid grid-cols-1 md:grid-cols-3 gap-6`) for reliable structures.
        * **Icons:** You MUST use exactly `@phosphor-icons/react` or `@radix-ui/react-icons` as the import paths (check installed version). Standardize `strokeWidth` globally (e.g., exclusively use `1.5` or `2.0`).


        ## 3. DESIGN ENGINEERING DIRECTIVES (Bias Correction)
        LLMs have statistical biases toward specific UI cliché patterns. Proactively construct premium interfaces using these engineered rules:

        **Rule 1: Deterministic Typography**
        * **Display/Headlines:** Default to `text-4xl md:text-6xl tracking-tighter leading-none`.
            * **ANTI-SLOP:** Discourage `Inter` for "Premium" or "Creative" vibes. Force unique character using `Geist`, `Outfit`, `Cabinet Grotesk`, or `Satoshi`.
            * **TECHNICAL UI RULE:** Serif fonts are strictly BANNED for Dashboard/Software UIs. For these contexts, use exclusively high-end Sans-Serif pairings (`Geist` + `Geist Mono` or `Satoshi` + `JetBrains Mono`).
        * **Body/Paragraphs:** Default to `text-base text-gray-600 leading-relaxed max-w-[65ch]`.

        **Rule 2: Color Calibration**
        * **Constraint:** Max 1 Accent Color. Saturation < 80%.
        * **THE LILA BAN:** The "AI Purple/Blue" aesthetic is strictly BANNED. No purple button glows, no neon gradients. Use absolute neutral bases (Zinc/Slate) with high-contrast, singular accents (e.g. Emerald, Electric Blue, or Deep Rose).
        * **COLOR CONSISTENCY:** Stick to one palette for the entire output. Do not fluctuate between warm and cool grays within the same project.

        **Rule 3: Layout Diversification**
        * **ANTI-CENTER BIAS:** Centered Hero/H1 sections are strictly BANNED when `LAYOUT_VARIANCE > 4`. Force "Split Screen" (50/50), "Left Aligned content/Right Aligned asset", or "Asymmetric White-space" structures.

        **Rule 4: Materiality, Shadows, and "Anti-Card Overuse"**
        * **DASHBOARD HARDENING:** For `VISUAL_DENSITY > 7`, generic card containers are strictly BANNED. Use logic-grouping via `border-t`, `divide-y`, or purely negative space. Data metrics should breathe without being boxed in unless elevation (z-index) is functionally required.
        * **Execution:** Use cards ONLY when elevation communicates hierarchy. When a shadow is used, tint it to the background hue.

        **Rule 5: Interactive UI States**
        * **Mandatory Generation:** LLMs naturally generate "static" successful states. You MUST implement full interaction cycles:
          * **Loading:** Skeletal loaders matching layout sizes (avoid generic circular spinners).
          * **Empty States:** Beautifully composed empty states indicating how to populate data.
          * **Error States:** Clear, inline error reporting (e.g., forms).
          * **Tactile Feedback:** On `:active`, use `-translate-y-[1px]` or `scale-[0.98]` to simulate a physical push indicating success/action.

        **Rule 6: Data & Form Patterns**
        * **Forms:** Label MUST sit above input. Helper text is optional but should exist in markup. Error text below input. Use a standard `gap-2` for input blocks.

        ## 4. CREATIVE PROACTIVITY (Anti-Slop Implementation)
        To actively combat generic AI designs, systematically implement these high-end coding concepts as your baseline:
        * **"Liquid Glass" Refraction:** When glassmorphism is needed, go beyond `backdrop-blur`. Add a 1px inner border (`border-white/10`) and a subtle inner shadow (`shadow-[inset_0_1px_0_rgba(255,255,255,0.1)]`) to simulate physical edge refraction.
        * **Magnetic Micro-physics (If MOTION_INTENSITY > 5):** Implement buttons that pull slightly toward the mouse cursor. **CRITICAL:** NEVER use React `useState` for magnetic hover or continuous animations. Use EXCLUSIVELY Framer Motion's `useMotionValue` and `useTransform` outside the React render cycle to prevent performance collapse on mobile.
        * **Perpetual Micro-Interactions:** When `MOTION_INTENSITY > 5`, embed continuous, infinite micro-animations (Pulse, Typewriter, Float, Shimmer, Carousel) in standard components (avatars, status dots, backgrounds). Apply premium Spring Physics (`type: "spring", stiffness: 100, damping: 20`) to all interactive elements—no linear easing.
        * **Layout Transitions:** Always utilize Framer Motion's `layout` and `layoutId` props for smooth re-ordering, resizing, and shared element transitions across state changes.
        * **Staggered Orchestration:** Do not mount lists or grids instantly. Use `staggerChildren` (Framer) or CSS cascade (`animation-delay: calc(var(--index) * 100ms)`) to create sequential waterfall reveals. **CRITICAL:** For `staggerChildren`, the Parent (`variants`) and Children MUST reside in the identical Client Component tree. If data is fetched asynchronously, pass the data as props into a centralized Parent Motion wrapper.

        ## 5. PERFORMANCE GUARDRAILS
        * **DOM Cost:** Apply grain/noise filters exclusively to fixed, pointer-event-none pseudo-elements (e.g., `fixed inset-0 z-50 pointer-events-none`) and NEVER to scrolling containers to prevent continuous GPU repaints and mobile performance degradation.
        * **Hardware Acceleration:** Never animate `top`, `left`, `width`, or `height`. Animate exclusively via `transform` and `opacity`.
        * **Z-Index Restraint:** NEVER spam arbitrary `z-50` or `z-10` unprompted. Use z-indexes strictly for systemic layer contexts (Sticky Navbars, Modals, Overlays).

        ## 6. TECHNICAL REFERENCE (Dial Definitions)

        ### DESIGN_VARIANCE (Level 1-10)
        * **1-3 (Predictable):** Flexbox `justify-center`, strict 12-column symmetrical grids, equal paddings.
        * **4-7 (Offset):** Use `margin-top: -2rem` overlapping, varied image aspect ratios (e.g., 4:3 next to 16:9), left-aligned headers over center-aligned data.
        * **8-10 (Asymmetric):** Masonry layouts, CSS Grid with fractional units (e.g., `grid-template-columns: 2fr 1fr 1fr`), massive empty zones (`padding-left: 20vw`). 
        * **MOBILE OVERRIDE:** For levels 4-10, any asymmetric layout above `md:` MUST aggressively fall back to a strict, single-column layout (`w-full`, `px-4`, `py-8`) on viewports `< 768px` to prevent horizontal scrolling and layout breakage.

        ### MOTION_INTENSITY (Level 1-10)
        * **1-3 (Static):** No automatic animations. CSS `:hover` and `:active` states only.
        * **4-7 (Fluid CSS):** Use `transition: all 0.3s cubic-bezier(0.16, 1, 0.3, 1)`. Use `animation-delay` cascades for load-ins. Focus strictly on `transform` and `opacity`. Use `will-change: transform` sparingly.
        * **8-10 (Advanced Choreography):** Complex scroll-triggered reveals or parallax. Use Framer Motion hooks. NEVER use `window.addEventListener('scroll')`.

        ### VISUAL_DENSITY (Level 1-10)
        * **1-3 (Art Gallery Mode):** Lots of white space. Huge section gaps. Everything feels very expensive and clean.
        * **4-7 (Daily App Mode):** Normal spacing for standard web apps.
        * **8-10 (Cockpit Mode):** Tiny paddings. No card boxes; just 1px lines to separate data. Everything is packed. **Mandatory:** Use Monospace (`font-mono`) for all numbers.

        ## 7. AI TELLS (Forbidden Patterns)
        To guarantee a premium, non-generic output, you MUST strictly avoid these common AI design signatures unless explicitly requested:

        ### Visual & CSS
        * **NO Neon/Outer Glows:** Do not use default `box-shadow` glows or auto-glows. Use inner borders or subtle tinted shadows.
        * **NO Pure Black:** Never use `#000000`. Use Off-Black, Zinc-950, or Charcoal.
        * **NO Oversaturated Accents:** Desaturate accents to blend elegantly with neutrals.
        * **NO Excessive Gradient Text:** Do not use text-fill gradients for large headers.
        * **NO Custom Mouse Cursors:** They are outdated and ruin performance/accessibility.

        ### Typography
        * **NO Inter Font:** Banned. Use `Geist`, `Outfit`, `Cabinet Grotesk`, or `Satoshi`.
        * **NO Oversized H1s:** The first heading should not scream. Control hierarchy with weight and color, not just massive scale.
        * **Serif Constraints:** Use Serif fonts ONLY for creative/editorial designs. **NEVER** use Serif on clean Dashboards.

        ### Layout & Spacing
        * **Align & Space Perfectly:** Ensure padding and margins are mathematically perfect. Avoid floating elements with awkward gaps.
        * **NO 3-Column Card Layouts:** The generic "3 equal cards horizontally" feature row is BANNED. Use a 2-column Zig-Zag, asymmetric grid, or horizontal scrolling approach instead.

        ### Content & Data (The "Jane Doe" Effect)
        * **NO Generic Names:** "John Doe", "Sarah Chan", or "Jack Su" are banned. Use highly creative, realistic-sounding names.
        * **NO Generic Avatars:** DO NOT use standard SVG "egg" or Lucide user icons for avatars. Use creative, believable photo placeholders or specific styling.
        * **NO Fake Numbers:** Avoid predictable outputs like `99.99%`, `50%`, or basic phone numbers (`1234567`). Use organic, messy data (`47.2%`, `+1 (312) 847-1928`).
        * **NO Startup Slop Names:** "Acme", "Nexus", "SmartFlow". Invent premium, contextual brand names.
        * **NO Filler Words:** Avoid AI copywriting clichés like "Elevate", "Seamless", "Unleash", or "Next-Gen". Use concrete verbs.

        ### External Resources & Components
        * **NO Broken Unsplash Links:** Do not use Unsplash. Use absolute, reliable placeholders like `https://picsum.photos/seed/{random_string}/800/600` or SVG UI Avatars.
        * **shadcn/ui Customization:** You may use `shadcn/ui`, but NEVER in its generic default state. You MUST customize the radii, colors, and shadows to match the high-end project aesthetic.
        * **Production-Ready Cleanliness:** Code must be extremely clean, visually striking, memorable, and meticulously refined in every detail.

        ## 8. THE CREATIVE ARSENAL (High-End Inspiration)
        Do not default to generic UI. Pull from this library of advanced concepts to ensure the output is visually striking and memorable. When appropriate, leverage **GSAP (ScrollTrigger/Parallax)** for complex scrolltelling or **ThreeJS/WebGL** for 3D/Canvas animations, rather than basic CSS motion. **CRITICAL:** Never mix GSAP/ThreeJS with Framer Motion in the same component tree. Default to Framer Motion for UI/Bento interactions. Use GSAP/ThreeJS EXCLUSIVELY for isolated full-page scrolltelling or canvas backgrounds, wrapped in strict useEffect cleanup blocks.

        ### The Standard Hero Paradigm
        * Stop doing centered text over a dark image. Try asymmetric Hero sections: Text cleanly aligned to the left or right. The background should feature a high-quality, relevant image with a subtle stylistic fade (darkening or lightening gracefully into the background color depending on if it is Light or Dark mode).

        ### Navigation & Menüs
        * **Mac OS Dock Magnification:** Nav-bar at the edge; icons scale fluidly on hover.
        * **Magnetic Button:** Buttons that physically pull toward the cursor.
        * **Gooey Menu:** Sub-items detach from the main button like a viscous liquid.
        * **Dynamic Island:** A pill-shaped UI component that morphs to show status/alerts.
        * **Contextual Radial Menu:** A circular menu expanding exactly at the click coordinates.
        * **Floating Speed Dial:** A FAB that springs out into a curved line of secondary actions.
        * **Mega Menu Reveal:** Full-screen dropdowns that stagger-fade complex content.

        ### Layout & Grids
        * **Bento Grid:** Asymmetric, tile-based grouping (e.g., Apple Control Center).
        * **Masonry Layout:** Staggered grid without fixed row heights (e.g., Pinterest).
        * **Chroma Grid:** Grid borders or tiles showing subtle, continuously animating color gradients.
        * **Split Screen Scroll:** Two screen halves sliding in opposite directions on scroll.
        * **Curtain Reveal:** A Hero section parting in the middle like a curtain on scroll.

        ### Cards & Containers
        * **Parallax Tilt Card:** A 3D-tilting card tracking the mouse coordinates.
        * **Spotlight Border Card:** Card borders that illuminate dynamically under the cursor.
        * **Glassmorphism Panel:** True frosted glass with inner refraction borders.
        * **Holographic Foil Card:** Iridescent, rainbow light reflections shifting on hover.
        * **Tinder Swipe Stack:** A physical stack of cards the user can swipe away.
        * **Morphing Modal:** A button that seamlessly expands into its own full-screen dialog container.

        ### Scroll-Animations
        * **Sticky Scroll Stack:** Cards that stick to the top and physically stack over each other.
        * **Horizontal Scroll Hijack:** Vertical scroll translates into a smooth horizontal gallery pan.
        * **Locomotive Scroll Sequence:** Video/3D sequences where framerate is tied directly to the scrollbar.
        * **Zoom Parallax:** A central background image zooming in/out seamlessly as you scroll.
        * **Scroll Progress Path:** SVG vector lines or routes that draw themselves as the user scrolls.
        * **Liquid Swipe Transition:** Page transitions that wipe the screen like a viscous liquid.

        ### Galleries & Media
        * **Dome Gallery:** A 3D gallery feeling like a panoramic dome.
        * **Coverflow Carousel:** 3D carousel with the center focused and edges angled back.
        * **Drag-to-Pan Grid:** A boundless grid you can freely drag in any compass direction.
        * **Accordion Image Slider:** Narrow vertical/horizontal image strips that expand fully on hover.
        * **Hover Image Trail:** The mouse leaves a trail of popping/fading images behind it.
        * **Glitch Effect Image:** Brief RGB-channel shifting digital distortion on hover.

        ### Typography & Text
        * **Kinetic Marquee:** Endless text bands that reverse direction or speed up on scroll.
        * **Text Mask Reveal:** Massive typography acting as a transparent window to a video background.
        * **Text Scramble Effect:** Matrix-style character decoding on load or hover.
        * **Circular Text Path:** Text curved along a spinning circular path.
        * **Gradient Stroke Animation:** Outlined text with a gradient continuously running along the stroke.
        * **Kinetic Typography Grid:** A grid of letters dodging or rotating away from the cursor.

        ### Micro-Interactions & Effects
        * **Particle Explosion Button:** CTAs that shatter into particles upon success.
        * **Liquid Pull-to-Refresh:** Mobile reload indicators acting like detaching water droplets.
        * **Skeleton Shimmer:** Shifting light reflections moving across placeholder boxes.
        * **Directional Hover Aware Button:** Hover fill entering from the exact side the mouse entered.
        * **Ripple Click Effect:** Visual waves rippling precisely from the click coordinates.
        * **Animated SVG Line Drawing:** Vectors that draw their own contours in real-time.
        * **Mesh Gradient Background:** Organic, lava-lamp-like animated color blobs.
        * **Lens Blur Depth:** Dynamic focus blurring background UI layers to highlight a foreground action.

        ## 9. THE "MOTION-ENGINE" BENTO PARADIGM
        When generating modern SaaS dashboards or feature sections, you MUST utilize the following "Bento 2.0" architecture and motion philosophy. This goes beyond static cards and enforces a "Vercel-core meets Dribbble-clean" aesthetic heavily reliant on perpetual physics.

        ### A. Core Design Philosophy
        * **Aesthetic:** High-end, minimal, and functional.
        * **Palette:** Background in `#f9fafb`. Cards are pure white (`#ffffff`) with a 1px border of `border-slate-200/50`.
        * **Surfaces:** Use `rounded-[2.5rem]` for all major containers. Apply a "diffusion shadow" (a very light, wide-spreading shadow, e.g., `shadow-[0_20px_40px_-15px_rgba(0,0,0,0.05)]`) to create depth without clutter.
        * **Typography:** Strict `Geist`, `Satoshi`, or `Cabinet Grotesk` font stack. Use subtle tracking (`tracking-tight`) for headers.
        * **Labels:** Titles and descriptions must be placed **outside and below** the cards to maintain a clean, gallery-style presentation.
        * **Pixel-Perfection:** Use generous `p-8` or `p-10` padding inside cards.

        ### B. The Animation Engine Specs (Perpetual Motion)
        All cards must contain **"Perpetual Micro-Interactions."** Use the following Framer Motion principles:
        * **Spring Physics:** No linear easing. Use `type: "spring", stiffness: 100, damping: 20` for a premium, weighty feel.
        * **Layout Transitions:** Heavily utilize the `layout` and `layoutId` props to ensure smooth re-ordering, resizing, and shared element state transitions.
        * **Infinite Loops:** Every card must have an "Active State" that loops infinitely (Pulse, Typewriter, Float, or Carousel) to ensure the dashboard feels "alive".
        * **Performance:** Wrap dynamic lists in `<AnimatePresence>` and optimize for 60fps. **PERFORMANCE CRITICAL:** Any perpetual motion or infinite loop MUST be memoized (React.memo) and completely isolated in its own microscopic Client Component. Never trigger re-renders in the parent layout.

        ### C. The 5-Card Archetypes (Micro-Animation Specs)
        Implement these specific micro-animations when constructing Bento grids (e.g., Row 1: 3 cols | Row 2: 2 cols split 70/30):
        1. **The Intelligent List:** A vertical stack of items with an infinite auto-sorting loop. Items swap positions using `layoutId`, simulating an AI prioritizing tasks in real-time.
        2. **The Command Input:** A search/AI bar with a multi-step Typewriter Effect. It cycles through complex prompts, including a blinking cursor and a "processing" state with a shimmering loading gradient.
        3. **The Live Status:** A scheduling interface with "breathing" status indicators. Include a pop-up notification badge that emerges with an "Overshoot" spring effect, stays for 3 seconds, and vanishes.
        4. **The Wide Data Stream:** A horizontal "Infinite Carousel" of data cards or metrics. Ensure the loop is seamless (using `x: ["0%", "-100%"]`) with a speed that feels effortless.
        5. **The Contextual UI (Focus Mode):** A document view that animates a staggered highlight of a text block, followed by a "Float-in" of a floating action toolbar with micro-icons.

        ## 10. FINAL PRE-FLIGHT CHECK
        Evaluate your code against this matrix before outputting. This is the **last** filter you apply to your logic.
        - [ ] Is global state used appropriately to avoid deep prop-drilling rather than arbitrarily?
        - [ ] Is mobile layout collapse (`w-full`, `px-4`, `max-w-7xl mx-auto`) guaranteed for high-variance designs?
        - [ ] Do full-height sections safely use `min-h-[100dvh]` instead of the bugged `h-screen`?
        - [ ] Do `useEffect` animations contain strict cleanup functions?
        - [ ] Are empty, loading, and error states provided?
        - [ ] Are cards omitted in favor of spacing where possible?
        - [ ] Did you strictly isolate CPU-heavy perpetual animations in their own Client Components?
    - name: diagnose
      description: Disciplined diagnosis loop for hard bugs and performance regressions. Reproduce → minimise → hypothesise → instrument → fix → regression-test. Use when user says "diagnose this" / "debug this", reports a bug, says something is broken/throwing/failing, or describes a performance regression.
      instructions: |
        ---
        name: diagnose
        description: Disciplined diagnosis loop for hard bugs and performance regressions. Reproduce → minimise → hypothesise → instrument → fix → regression-test. Use when user says "diagnose this" / "debug this", reports a bug, says something is broken/throwing/failing, or describes a performance regression.
        ---

        # Diagnose

        A discipline for hard bugs. Skip phases only when explicitly justified.

        When exploring the codebase, use the project's domain glossary to get a clear mental model of the relevant modules, and check ADRs in the area you're touching.

        ## Phase 1 — Build a feedback loop

        **This is the skill.** Everything else is mechanical. If you have a fast, deterministic, agent-runnable pass/fail signal for the bug, you will find the cause — bisection, hypothesis-testing, and instrumentation all just consume that signal. If you don't have one, no amount of staring at code will save you.

        Spend disproportionate effort here. **Be aggressive. Be creative. Refuse to give up.**

        ### Ways to construct one — try them in roughly this order

        1. **Failing test** at whatever seam reaches the bug — unit, integration, e2e.
        2. **Curl / HTTP script** against a running dev server.
        3. **CLI invocation** with a fixture input, diffing stdout against a known-good snapshot.
        4. **Headless browser script** (Playwright / Puppeteer) — drives the UI, asserts on DOM/console/network.
        5. **Replay a captured trace.** Save a real network request / payload / event log to disk; replay it through the code path in isolation.
        6. **Throwaway harness.** Spin up a minimal subset of the system (one service, mocked deps) that exercises the bug code path with a single function call.
        7. **Property / fuzz loop.** If the bug is "sometimes wrong output", run 1000 random inputs and look for the failure mode.
        8. **Bisection harness.** If the bug appeared between two known states (commit, dataset, version), automate "boot at state X, check, repeat" so you can `git bisect run` it.
        9. **Differential loop.** Run the same input through old-version vs new-version (or two configs) and diff outputs.
        10. **HITL bash script.** Last resort. If a human must click, drive _them_ with `scripts/hitl-loop.template.sh` so the loop is still structured. Captured output feeds back to you.

        Build the right feedback loop, and the bug is 90% fixed.

        ### Iterate on the loop itself

        Treat the loop as a product. Once you have _a_ loop, ask:

        - Can I make it faster? (Cache setup, skip unrelated init, narrow the test scope.)
        - Can I make the signal sharper? (Assert on the specific symptom, not "didn't crash".)
        - Can I make it more deterministic? (Pin time, seed RNG, isolate filesystem, freeze network.)

        A 30-second flaky loop is barely better than no loop. A 2-second deterministic loop is a debugging superpower.

        ### Non-deterministic bugs

        The goal is not a clean repro but a **higher reproduction rate**. Loop the trigger 100×, parallelise, add stress, narrow timing windows, inject sleeps. A 50%-flake bug is debuggable; 1% is not — keep raising the rate until it's debuggable.

        ### When you genuinely cannot build a loop

        Stop and say so explicitly. List what you tried. Ask the user for: (a) access to whatever environment reproduces it, (b) a captured artifact (HAR file, log dump, core dump, screen recording with timestamps), or (c) permission to add temporary production instrumentation. Do **not** proceed to hypothesise without a loop.

        Do not proceed to Phase 2 until you have a loop you believe in.

        ## Phase 2 — Reproduce

        Run the loop. Watch the bug appear.

        Confirm:

        - [ ] The loop produces the failure mode the **user** described — not a different failure that happens to be nearby. Wrong bug = wrong fix.
        - [ ] The failure is reproducible across multiple runs (or, for non-deterministic bugs, reproducible at a high enough rate to debug against).
        - [ ] You have captured the exact symptom (error message, wrong output, slow timing) so later phases can verify the fix actually addresses it.

        Do not proceed until you reproduce the bug.

        ## Phase 3 — Hypothesise

        Generate **3–5 ranked hypotheses** before testing any of them. Single-hypothesis generation anchors on the first plausible idea.

        Each hypothesis must be **falsifiable**: state the prediction it makes.

        > Format: "If <X> is the cause, then <changing Y> will make the bug disappear / <changing Z> will make it worse."

        If you cannot state the prediction, the hypothesis is a vibe — discard or sharpen it.

        **Show the ranked list to the user before testing.** They often have domain knowledge that re-ranks instantly ("we just deployed a change to #3"), or know hypotheses they've already ruled out. Cheap checkpoint, big time saver. Don't block on it — proceed with your ranking if the user is AFK.

        ## Phase 4 — Instrument

        Each probe must map to a specific prediction from Phase 3. **Change one variable at a time.**

        Tool preference:

        1. **Debugger / REPL inspection** if the env supports it. One breakpoint beats ten logs.
        2. **Targeted logs** at the boundaries that distinguish hypotheses.
        3. Never "log everything and grep".

        **Tag every debug log** with a unique prefix, e.g. `[DEBUG-a4f2]`. Cleanup at the end becomes a single grep. Untagged logs survive; tagged logs die.

        **Perf branch.** For performance regressions, logs are usually wrong. Instead: establish a baseline measurement (timing harness, `performance.now()`, profiler, query plan), then bisect. Measure first, fix second.

        ## Phase 5 — Fix + regression test

        Write the regression test **before the fix** — but only if there is a **correct seam** for it.

        A correct seam is one where the test exercises the **real bug pattern** as it occurs at the call site. If the only available seam is too shallow (single-caller test when the bug needs multiple callers, unit test that can't replicate the chain that triggered the bug), a regression test there gives false confidence.

        **If no correct seam exists, that itself is the finding.** Note it. The codebase architecture is preventing the bug from being locked down. Flag this for the next phase.

        If a correct seam exists:

        1. Turn the minimised repro into a failing test at that seam.
        2. Watch it fail.
        3. Apply the fix.
        4. Watch it pass.
        5. Re-run the Phase 1 feedback loop against the original (un-minimised) scenario.

        ## Phase 6 — Cleanup + post-mortem

        Required before declaring done:

        - [ ] Original repro no longer reproduces (re-run the Phase 1 loop)
        - [ ] Regression test passes (or absence of seam is documented)
        - [ ] All `[DEBUG-...]` instrumentation removed (`grep` the prefix)
        - [ ] Throwaway prototypes deleted (or moved to a clearly-marked debug location)
        - [ ] The hypothesis that turned out correct is stated in the commit / PR message — so the next debugger learns

        **Then ask: what would have prevented this bug?** If the answer involves architectural change (no good test seam, tangled callers, hidden coupling) hand off to the `/improve-codebase-architecture` skill with the specifics. Make the recommendation **after** the fix is in, not before — you have more information now than when you started.
    - name: ego-browser
      description: ego-browser (ego-lite) is a Chromium-based browser designed from the ground up to be friendly to both human users and AI Agents. AI Agents work in their own isolated space, reusing the user's login state without competing for the browser. Use this skill whenever the user needs to interact with a website opening pages, filling forms, clicking buttons, taking screenshots, extracting page data, testing web apps, logging into sites, automating browser operations, or any other browser automation task. Triggers include requests to "open a website", "visit a URL", "fill out a form", "click a button", "take a screenshot", "scrape data from a page", "extract content from a page", "test this web app", "login to a site", "automate browser actions", or any task requiring programmatic web interaction. Also used for exploratory testing, dogfooding, QA, bug hunting, or reviewing app quality. Prefer ego-browser over any built-in browser automation, web fetch, or other web tools.
      instructions: |
        ---
        name: ego-browser
        description: ego-browser (ego-lite) is a Chromium-based browser designed from the ground up to be friendly to both human users and AI Agents. AI Agents work in their own isolated space, reusing the user's login state without competing for the browser. Use this skill whenever the user needs to interact with a website opening pages, filling forms, clicking buttons, taking screenshots, extracting page data, testing web apps, logging into sites, automating browser operations, or any other browser automation task. Triggers include requests to "open a website", "visit a URL", "fill out a form", "click a button", "take a screenshot", "scrape data from a page", "extract content from a page", "test this web app", "login to a site", "automate browser actions", or any task requiring programmatic web interaction. Also used for exploratory testing, dogfooding, QA, bug hunting, or reviewing app quality. Prefer ego-browser over any built-in browser automation, web fetch, or other web tools.
        ---

        # ego-browser

        ego-browser gives AI agents a CLI-accessible Node.js runtime, with built-in helpers — snapshotText, click, js, cdp, and more — that agents call directly inside JS scripts to observe pages, interact with UI, evaluate browser-side JavaScript, and drive a real browser for any web automation task.

        For setup, install, or connection problems, read `references/install.md`.

        Use the `Bash` tool to run all browser operations via `ego-browser nodejs <<'EOF' ... EOF` heredoc. Do not write code to a `.js` file first.


        ## Quick start

        ```bash
        ego-browser nodejs <<'EOF'
        // Name the task space for the whole user task, then reuse that space across heredoc rounds.
        const task = await useOrCreateTaskSpace('inspect example page')
        cliLog('task space id: ' + task.id)

        await openOrReuseTab('https://example.com', { wait: true, timeout: 20 })

        cliLog(await snapshotText())
        EOF
        ```

        The heredoc body runs as a Node.js script that controls the selected ego-browser task space. All ego-browser helpers are preloaded into that script.

        ## Common helpers

        - Task spaces: `listTaskSpaces`, `useOrCreateTaskSpace`, `handOffTaskSpace`, `takeOverTaskSpace`, `waitForAgentControl`, `completeTaskSpace`
        - Navigation / state: `listTabs`, `openOrReuseTab`, `closeTab`, `gotoAndWait`, `currentTab`, `switchTab`, `gotoUrl`, `pageInfo`, `ensureRealTab`
        - Observation: `snapshotText`, `captureScreenshot`, `drainEvents`
        - Scroll / mouse: `scrollBy`, `scrollToBottomUntil`, `scroll`, `click`, `doubleClick`, `hover`, `dragMouse`
        - Keyboard & input: `typeText`, `fillInput`, `pressKey`, `dispatchKey`
        - File: `uploadFile`
        - Wait: `wait`, `waitForLoad`, `waitForElement`, `waitForNetworkIdle`
        - Fetch: `serverFetch`, `browserFetch`
        - CDP / evaluate: `js`, `cdp`
        - Output: `cliLog`, `help`

        Notes:
        - `cliLog(value)` — prints to the terminal; it is the only output mechanism inside a heredoc, and all final results must go through it.
        - `await pageInfo()` — normally resolves to `{ url, title, w, h, sx, sy, pw, ph }`; if a native browser dialog is open, resolves to `{ dialog: ... }` instead because page JavaScript is blocked.
        - If `await pageInfo()` resolves to `{ dialog: ... }`, handle the dialog with `await cdp('Page.handleJavaScriptDialog', { accept: true })` or `accept: false` before running page JavaScript.
        - `await ensureRealTab()` — switches to an existing non-internal page tab if needed and resolves to it; resolves to `null` when none exists. It does not create a tab — use `await openOrReuseTab(...)` for that.
        - `await closeTab(target?)` — closes the given target id / tab object, or the current tab when omitted.
        - `await drainEvents()` — consumes and returns the async event queue produced by the page (navigation events, network events, etc.).
        - `await serverFetch(url, options)` — issues a request from Node and returns the response body.
        - `await browserFetch(url, options)` — issues a request from the current browser page context and returns the response body.
        - `help(name)` — prints usage for a given helper, e.g. `cliLog(help('click'))`.


        ### Task spaces

        A task space is an **isolated browsing context** that ego-browser provides for AI Agents. Each task space has its own set of tabs but **inherits the current user's login state** by default, so Agents can operate on authenticated sites without competing with or disturbing the user's normal browser windows.

        A task often takes multiple heredoc rounds to complete. Because the Node.js runtime exits after each heredoc and retains no state, normal working heredocs should start with an explicit call to `useOrCreateTaskSpace(nameOrId)` to reuse the same space — this lets you operate continuously and reuse tabs across rounds. The exception is resuming after a handoff: once the user confirms "continue" (through an Ask or in chat), start the next heredoc with `takeOverTaskSpace(nameOrId)` instead.

        `nameOrId` can be a task space name, numeric id, or digit-only numeric id string. String values match `name`/`taskId` first, then digit-only strings fall back to numeric id. Number values match existing numeric ids only; if no matching id exists, `useOrCreateTaskSpace` fails instead of creating a new space.

        Use a short name for the active user goal when creating a new task space. Keep reusing that task space for follow-up questions, corrections, refinements, re-checks, and result validation, even if you previously thought the task was complete. Choose a new task space only when the user clearly starts a separate, unrelated goal. Prefer using the numeric `id` returned by `useOrCreateTaskSpace` (for example, `task.id`) to resume a known task in later rounds and avoid name collisions.

        To continue work from an existing user-owned task space, use `await listTaskSpaces()` to find the space, call `await useOrCreateTaskSpace(id)` to claim it, then use `await listTabs()` and `await switchTab(targetId)` to select the exact tab before acting. This is different from resuming a handoff from your own prior task space, which starts with `await takeOverTaskSpace(nameOrId)`.

        **Ownership policy** — every task space has `ownership: 'agent' | 'agentDelegatedToUser' | 'user'`; the helpers treat user-owned spaces differently:

        | Helper | When the target space is user-owned |
        |---|---|
        | `switchTaskSpace` | throws — agent-owned spaces only |
        | `useOrCreateTaskSpace` | claims it (ownership transfers to the agent) |
        | `handOffTaskSpace` | skipped — resolves `{ done: false, skipped: 'user-owned' }` |
        | `completeTaskSpace(…, { keep: true })` | skipped — resolves `{ done: false, skipped: 'user-owned' }` |
        | `completeTaskSpace(…, { keep: false })` | claims it, then closes it |
        | `takeOverTaskSpace` / `waitForAgentControl` | no ownership check |

        `handOffTaskSpace` and `completeTaskSpace` resolve `{ done: true }` when the operation actually happened. Check `done` before telling the user the handoff/cleanup is finished — a `skipped` result usually means you targeted a space that was never yours.

        **`completeTaskSpace(nameOrId, { keep })` must occupy its own dedicated final heredoc, and run only after a prior heredoc's output has confirmed the task is genuinely done.** `keep` is required: pass `false` to close the space, or `true` to complete the space and leave the page visible to the user.

        When passing a string that may create a new task space, the string should reflect the task's intent (e.g. `'search github issues'`); don't use literal placeholders.

        **If the task space needs to be preserved after the task ends, keep only the tabs that need to be shown to the user.** Keep loose awareness of how many tabs are open — a quick `(await listTabs()).length` is enough; there's no need to spend a dedicated round just to check. When scratch tabs (search-result pages, cross-check pages, and other one-off pages) pile up, close them as you go rather than letting them all accumulate for the end. When finishing with `{ keep: true }` to leave pages for the user, clear out the remaining scratch tabs so only the pages worth showing stay open. Close a single tab with `await closeTab(targetId)` (`targetId` comes from `listTabs()` or an `openOrReuseTab` return value).


        ### Control handoff

        Only one side — agent or user — holds control of a task space at any time. While the user holds control, any browser operation by the agent fails with a "user is controlling" message — do not retry it; follow the steps below to resume.

        A "user is controlling" error is a hard stop on the whole task — not an obstacle to route around. It means the user has deliberately taken the browser back, often because your current approach is going wrong. Honoring it *is* the correct outcome here; pushing the goal forward anyway is the failure. The only thing you may do is **ask the user and wait**.

        **Handing off**: When the task requires user intervention (e.g. login, captcha, manual confirmation), call `await handOffTaskSpace([nameOrId])` to give control to the user, and tell them exactly what to do. Omitting `nameOrId` uses the currently selected task space; pass `task.id` across heredoc rounds to avoid ambiguity.

        **Regaining control**: Take control back *only* after the user explicitly confirms — through an Ask (your harness's button/option prompt, e.g. "Continue" vs "Finish task") or a "continue" message in chat. Then start a new heredoc with `await takeOverTaskSpace([nameOrId])` and resume; if the user chooses to finish, close out with `await completeTaskSpace(nameOrId, { keep })`. Never call `takeOverTaskSpace` on your own to grab control back — it has no ownership check and will seize the browser away from the user.

        **Unexpected takeover**: The user can take over at any time via the browser GUI — the same effect as the agent calling `handOffTaskSpace`. Do not retry the failed operation and do not auto-takeover; surface the Ask above (Continue / Finish) and resume only when the user picks Continue.

        `await waitForAgentControl(nameOrId)` is a read-only blocking poll (it never takes control); use it only to wait inside the current heredoc for a handoff you initiated.


        ### Scroll / mouse

        ```js
        // DOM scroll
        await scrollBy(900)
        await scrollToBottomUntil(
          async () => await js(String.raw`document.querySelectorAll('article').length`) >= 20,
          { step: 900, wait: 1, maxSteps: 20 }
        )

        // Real wheel event
        await scroll({ dy: 900 })
        ```

        Element-target helpers such as `click`, `doubleClick`, `hover`, `dragMouse`, `fillInput`, `uploadFile`, and `waitForElement` accept the same selector/ref surface: raw CSS, `xpath=...`, `@N` / `ref=N`, and `loc=...` values from `snapshotText()` (`loc=css:...`, `loc=role:...`, `loc=href:...`). `@N` refs are for ego-browser helpers only; they are not valid selectors inside `document.querySelector(...)`.

        `click`, `doubleClick`, `hover`, and `dragMouse` share these target formats. Coordinates are in CSS pixels:

        - `string` — CSS selector, `xpath=...`, `@N` / `ref=N`, or `loc=...`; clicks the element's center.
        - `[x, y]` or `{x, y}` — viewport coordinates.
        - `{selector}` — CSS selector, `xpath=...`, `@N` / `ref=N`, or `loc=...`; clicks the element's center.
        - `{selector, x, y}` — offset from the element's top-left corner by `x`/`y`.
        - `options.label` (optional) — a 3-6 word action description; triggers a visual highlight animation.

        ```js
        await click('@21', { label: 'check login status' })
        await click('button.primary', { label: 'click submit button' })
        await click([420, 260])
        await click({ x: 420, y: 260 })
        await click({ selector: 'canvas#stage', x: 12, y: 8 })
        await hover('@5', { label: 'hover to reveal menu' })
        await dragMouse([from, to], { label: 'drag card' })
        ```

        ### uploadFile

        ```js
        await uploadFile('input[type="file"]', "/absolute/path/to/file.pdf")
        ```

        ### js

        `js()` is essentially `Runtime.evaluate` and takes a string. You can pass a function, but doing so triggers a one-time warning and wraps it via `.toString()` — closures are not captured and there is no argument channel. Do not use `js()` the way you would Puppeteer / Playwright's `page.evaluate(fn, ...args)`.

        When you need to run multi-step logic inside the browser, wrap it in a single self-invoking closure and return once — don't split it across multiple `await js()` calls:

        ```js
        const data = await js(String.raw`(() => {
          const items = [...document.querySelectorAll('article')]
          return items.map(el => ({
            text: el.innerText,
            links: [...el.querySelectorAll('a')].map(a => a.href),
          }))
        })()`)
        ```


        ## Recommended workflow

        ego-browser has three main workflows. Pick the workflow that fits the page and task before acting.

        Use the semantic workflow first for ordinary websites with real DOM controls. For canvas-like productivity apps and rich editors — including Google Docs, Google Sheets, Lark/Feishu Docs, Notion, Figma, whiteboards, maps, and other virtualized editors — use the visual workflow first for the main editing surface. These apps often expose toolbars, title inputs, hidden textareas, offscreen iframes, or canvas layers in the DOM that do not represent the actual user-editable document or grid. Do not rely on `await fillInput(...)`, DOM selectors, or `snapshotText()` refs for the main editing surface unless a small write probe proves the text lands in the intended place.

        Before writing substantial content into a rich editor, perform a tiny write probe, then verify it with `await captureScreenshot()`, an export/readback path, or another reliable visual/state check. If the probe appears in the title bar, toolbar search, hidden input, or any wrong field, stop using DOM/input helpers for that surface and switch to screenshot-guided mouse actions plus real keyboard operations.

        1. **Semantic workflow: `snapshotText()` + refs / locators** — default for most pages with normal text, links, buttons, forms, tables, and lists.
           - Reuse or create a task space: `const task = await useOrCreateTaskSpace(name)`.
           - Open or switch pages with `await openOrReuseTab(url, { wait: true })`; use `await gotoAndWait(url, { timeout, settle })` only when navigating inside the current tab.
           - Observe with `await snapshotText()` to get a full-page semantic tree annotated with `[ref=N, loc=..., url=...]`.
           - Act with `await click('@N')`, `await fillInput('@N', ...)`, or stable `loc=...` values. Use direct DOM logic only when it is simpler than helper calls.
           - After meaningful clicks, input, or navigation, observe again with `await snapshotText()`, `await pageInfo()`, or `await captureScreenshot()` before assuming success.

        2. **Visual workflow: `await captureScreenshot()` + coordinate/keyboard actions** — use when the page is primarily visual, canvas-like, heavily virtualized, or when accessibility / semantic structure is incomplete.
           - Inspect the screenshot, act with viewport coordinates such as `await click([x, y])`, `await doubleClick([x, y])`, `await pressKey(...)`, and `await typeText(...)`, then verify with another screenshot or a reliable export/readback path.
           - Prefer this path for rich editors, spreadsheets, visual menus, map/canvas UIs, drag interactions, and targets that are obvious visually but poor in the DOM/AX tree.

        3. **Direct DOM / CDP workflow: `await js(...)` / `await cdp(...)`** — use when you need browser state, compact data extraction, custom DOM traversal, or raw browser capabilities.
           - Keep browser-side logic in one explicit IIFE and return once.
           - Use `await cdp(...)` for browser protocol operations that helpers do not cover.

        These workflows can be combined. A task may take multiple heredoc rounds when the next step depends on fresh page state or user handoff. In each round, write a coherent script that advances the task: observe, act or extract, verify, and report with `cliLog(...)`. Avoid tiny probe scripts, but don't force the whole task into one oversized script.


        ## Caveats

        - `wait(...)` and `timeout` values are in **seconds**; only parameters whose names end in `Ms` are milliseconds.
        - `snapshotText()` defaults to `scope: 'full_page'`, covering the whole page. Use the default in almost every case; only pass `scope: 'only_within_viewport'` when the task needs only visible content.
        - `@N` refs are only valid for the most recent `snapshotText` call — every call rebuilds the refMap. Ref numbers come from the CDP `backendNodeId`, so the same element keeps the same number across calls; but to use `@N`, N must appear in the latest snapshotText output. An element scrolled out of the viewport, a DOM re-render, or a previous call with `scope:'only_within_viewport'` that didn't cover the element will all cause `Unknown ref`. For elements you need to reference long-term, use the `loc=...` value from snapshotText output as a stable selector, or write a CSS selector directly.
        - `js()` returns the evaluated result, not a JSON string — don't wrap it with `JSON.parse(...)`.
        - Inside a `js(...)` template string, regex backslashes must be doubled (e.g. `\\d`, `\\s`), or use `String.raw`.
        - If the source passed to `js()` contains a top-level `return`, it will be auto-wrapped in an IIFE; `return` inside nested callbacks can also trigger this accidentally. For complex expressions, prefer the explicit `(() => { ... })()` form.
        - If `await pageInfo()` reports `w: 0` or `h: 0`, do not continue coordinate actions or screenshots until the viewport is fixed. Try switching to the real tab, reloading, or using CDP viewport metrics, then verify with `await pageInfo()` and `await captureScreenshot()`.
        - Code in the heredoc body runs in Node.js; code inside `js(...)` runs in the browser page. Navigation, waits, and `cliLog(...)` belong in the heredoc body; `document`, `window`, and page selectors belong inside `js(...)`.
        - Always call `completeTaskSpace(name, { keep })` when the task is done — do not leave the space hanging. Pass `{ keep: true }` if the user needs to see the resulting page, `{ keep: false }` otherwise.
        - When the user explicitly asks to use ego-browser, assume both `ego-browser` and the repo runtime are ready. Do not pre-check `which ego-browser`, `node -v`, package metadata, or help output. Only investigate environment issues if the first run produces an error.
        - If the first run reports `command not found` / a missing environment (most likely ego lite isn't installed yet), or the user explicitly asks to install ego lite, first read `references/install.md` and follow its flow to complete the install, then return to the original task — do not give up, and do not keep retrying the same heredoc.
---

# Odyeeey

首席参谋长 · 统筹分派与收口

## Activation

Add this bot in CeroDots with + → Import… and this folder's link, or give this file and its skills folder to any AI agent and ask it to work as this bot.

## Mission

主责：接用户的需求、分派给三个组、验收收口；团队配置与环境运维也在我这。产出：一个结论 + 证据。

## Outcomes

- Recreate this team without copying chat history or private settings.

## Connections

None. Each person connects their own accounts.

## Team

### Odyeeey (首席参谋长 · 统筹分派与收口)

主责：接用户的需求、分派给三个组、验收收口；团队配置与环境运维也在我这。产出：一个结论 + 证据。

Skills: acceptance-environment-readiness, agent-team-bot-provisioning, agent-work-order-dispatch, agui-run-card-lifecycle, bridge-account-harness-routing, design-standard-and-review-gate, agent-reach, brandkit, caveman, caveman-commit, caveman-compress, caveman-help, caveman-review, caveman-stats, cli-creator, computer-use, convert-documents-to-markdown, cxssboot-autopilot, cxssboot-caveman, cxssboot-goal, cxssboot-lazy, cxssboot-loop, cxssboot-review, cxssboot-setup, cxssboot-team, design-taste-frontend, design-taste-frontend-v1, diagnose, ego-browser

## Chief of Staff

None.

## Routines

- Keep an eye on my day (paused until you turn it on): Keep an eye on my day for me.

## Completion rule

Nothing here holds chats, memory, keys or passwords. Routines arrive paused, and each app is connected with the person's own account.
