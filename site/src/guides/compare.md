---
title: Compare frontends
headline: "Compare T3 Code\ncustom frontends"
summary: Choose a T3 Code frontend for reading long replies, watching agents or switching projects. Check which ones install from the CLI and which need a custom build.
description: Compare T3 Code desktop frontends by task, from Blood Code and Focus to Agent Map and Dot Moon. Check setup, compatibility and how to switch back.
---

## Can I combine two frontends?

T3 Code desktop uses one frontend at a time. Each replaces the whole interface. If two listings change the sidebar, installing both in sequence leaves you using the second one.

## Which frontend fits my workflow?

| What you need | Frontend and features |
| --- | --- |
| Review a large diff while agents stream replies | [Blood Code](/decocereus/blood-code) renders messages and diffs against your existing T3 Code server. |
| Read a long answer without losing your place | [Focus](/decocereus/focus) uses larger text and shorter lines. |
| Find decisions and tasks inside one answer | [Sorted Reply](/bhekanik/sorted-reply) separates decisions, tasks and details. |
| See which agents are waiting for input | [Dot Moon](/404-nan/dot-moon) shows running agents together on one page. |
| Trace a particular session’s subagents | [Agent Map](/tzachbon/agent-map) shows side chats and subagents in the sidebar. |
| Switch between work and personal projects | [Sidebar Profiles](/t3-curated/sidebar-profiles) saves groups of projects for the sidebar. |
| Work in split panes using Vim keys | [vi3code](/mba380/vi3code) adds keyboard navigation and split panes. |

For example, if you leave a meeting with six agents running, start with Dot Moon to see which ones need you. If you already know the thread and want to follow its child sessions, try Agent Map.

## Can I install it with the CLI?

Look for **Install in terminal** on the listing. For a packaged frontend, check the source and tested versions first. For example, to inspect Blood Code without installing it, run

```sh
npx t3extensions info @decocereus/blood-code
```

Compare the versions with **About T3 Code** on your machine. A Nightly build and a stable release can differ even when their version numbers start the same way. If yours isn’t listed, check with the author before installing.

If the listing links to **Author’s setup guide** instead, it needs the author’s setup steps. For example, [Vim Mode](/t3-curated/vim-mode) focuses on editing prompts and navigating with Vim motions. Its guide is separate from the packaged vi3code frontend.

## How do I switch safely?

Frontends can read conversations and run commands with your permissions. Review the source before trusting one. Follow the [installation steps](/docs#connect-t3-code) to connect the active folder to T3 Code desktop.

To return to the built-in interface, use the restore option in the desktop **View** menu. To go back to the previous custom build instead, follow the [rollback steps](/docs/updates#roll-back-a-change).
