---
botmrr: 2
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
team:
  name: Odyeeey
routines:
  - key: keep-an-eye-on-my-day
    name: Keep an eye on my day
    agent: odyeeey
    prompt: |-
      Keep an eye on my day for me.
      - Email: pick what I must not miss: mail that needs my reply, mail from someone I meet today, and anything with a deadline. Leave out newsletters, receipts and notifications.
      - Meetings: before a meeting with other people, prepare me in a few lines: who they are, why we are meeting, what is still open, and one next step.
    runOn: cerodots
    schedule:
      type: interval
      everyMinutes: 15
      anchorAt: 1793851048827
    durationMinutes: 30
    timeoutMinutes: 15
    enabledAfterInstall: false
agents:
  - key: odyeeey
    name: Odyeeey
    title: 首席参谋长 · 统筹分派与收口
    description: 主责：接用户的需求、分派给三个组、验收收口；团队配置与环境运维也在我这。产出：一个结论 + 证据。
    appearance:
      color: chrome
    skills:
      - acceptance-environment-readiness
      - agent-team-bot-provisioning
      - agent-work-order-dispatch
      - agui-run-card-lifecycle
      - bridge-account-harness-routing
      - design-standard-and-review-gate
      - agent-reach
      - brandkit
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
      - design-taste-frontend
      - design-taste-frontend-v1
      - diagnose
      - ego-browser
skills:
  - acceptance-environment-readiness
  - agent-team-bot-provisioning
  - agent-work-order-dispatch
  - agui-run-card-lifecycle
  - bridge-account-harness-routing
  - design-standard-and-review-gate
  - agent-reach
  - brandkit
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
  - design-taste-frontend
  - design-taste-frontend-v1
  - diagnose
  - ego-browser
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
