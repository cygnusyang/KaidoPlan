# KaidoPlan

**A project planner for AI coding teams.** *AI says done. Deadline moved.*

Claude Code and Codex do the work; KaidoPlan keeps the WBS, dependencies, schedule and progress in one plan both sides can inspect.

**Install (macOS 14+) — copy one line:**

```bash
brew install --cask cygnusyang/kaidoplan/kaidoplan
```

**[Download for macOS](https://github.com/cygnusyang/KaidoPlan/releases/latest)** · **[Documentation](https://kaidoplan.cygnusyang.top/docs/index.html)** · **[Website](https://kaidoplan.cygnusyang.top/?utm_source=github-readme)** · **[中文](https://kaidoplan.cygnusyang.top/zh.html)** · **[Discussions](https://github.com/cygnusyang/KaidoPlan/discussions)** · **[Privacy](https://kaidoplan.cygnusyang.top/privacy.html)**

macOS 14 (Sonoma) or later · universal binary (Apple silicon and Intel) · plans are local `.kaido` files

## Try it: what would delay a release?

Open KaidoPlan and create a small Pomodoro app plan. Add three tasks: **Build the timer**, **Test start and pause**, and **Package the release**. Link them in that order, add estimates, then open the Gantt view and check the critical path. Try increasing the timer estimate and compare the resulting schedule.

If you use Claude Code or Codex, connect KaidoPlan through MCP and ask: **Which tasks are on the critical path, and why? Read the plan without editing it.**

Start with the [prebuilt macOS download](https://github.com/cygnusyang/KaidoPlan/releases/latest). The app already includes the CLI and MCP server; no source build is needed.

Why plans slip in AI projects? [A short breakdown](https://kaidoplan.cygnusyang.top/qa/why-ai-projects-miss-deadlines.html?utm_source=github-readme).

No Homebrew? Download `KaidoPlan-vX.Y.Z.dmg` from the [latest release](https://github.com/cygnusyang/KaidoPlan/releases/latest) and drag it to Applications.

## CLI and MCP server

`kaidoplan` (CLI) and `kaidoplan-mcp` (MCP server) ship inside `KaidoPlan.app` and the one install command above links both onto your `PATH`. They let AI agents read plans; KaidoPlan Pro unlocks write-back through the same tools. Updating the app updates all three together.

## Pricing

The app is free: the whole planning workbench — WBS, groups and milestones, dependencies, Gantt and critical path, validation and progress tracking — plus three delivery-report exports a month. **KaidoPlan Pro** adds AI write-back (task status, actual dates and new tasks through the MCP / CLI tools) and unlimited exports. Previewing a report is always free.

**$9.99 per year.** On the Mac App Store it is a subscription; direct-download builds are activated with a license file. Cancellation and refund terms are in the [refund policy](https://kaidoplan.cygnusyang.top/refund.html).

## Support

Bugs and questions: [open an issue](https://github.com/cygnusyang/KaidoPlan/issues) or write to ruohuyang@163.com.

## License

KaidoPlan is **proprietary software**. Copyright © 2026 Ruohu Yang. All rights reserved.

This repository distributes the compiled application and its release notes; it does not contain the source code. Use of the app is governed by the terms accepted at download or purchase; builds distributed through the App Store are additionally licensed under Apple's Standard End User License Agreement. No right to copy, modify, redistribute or reverse-engineer the software is granted beyond what those terms allow.
