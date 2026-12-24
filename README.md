<img width="100%" src="./assets/andrey.svg?v=2" alt="Andrey Girin (@Nupke) — Software Engineer · AI agents, web and desktop">

<p align="center">
  <a href="#what-i-build">Work</a> · <a href="#tech-stack">Stack</a> · <a href="#selected-projects">Projects</a> · <a href="#writing">Writing</a>
</p>

## About me

I’m Andrey, a software engineer based in Almaty, Kazakhstan. I build **developer tools for the web and desktop**. When I run several AI coding agents in parallel, I want to see which one needs my input without checking every terminal.

I built a shared canvas where I can launch agents, watch their terminals and send a reply to the right session. If the background service restarts, I can pick up where I left off.

## What I build

- **Agent workflows.** I use Go and Temporal to run independent tasks in parallel, wait for their results and pause for human approval.
- **Real-time interfaces.** I build shared boards that show who’s looking at a task. If an update fails, the client rolls back just that change.
- **Desktop performance.** I use Playwright and Chrome traces to find out why a board drops frames when someone scrolls through a long list.
- **Design systems.** I turn Figma designs into reusable React components, from editable fields and filters to progress indicators.

## Tech stack

<p align="center">
  <a href="https://github.com/tandpfun/skill-icons"><img src="./assets/languages.svg" alt="TypeScript, React, Next.js, Electron, Vite, Go, Python, Dart, Flutter"><br><img src="./assets/tools.svg" alt="PostgreSQL, Redis, Docker, Git, GitHub Actions, GitLab, Figma, Vitest, Linux"></a>
</p>

## Selected projects

<a href="https://github.com/Nupke/react-claude-skills"><picture><source media="(max-width: 700px)" srcset="./assets/react-skills-mobile.svg"><img width="100%" src="./assets/react-skills.svg" alt="React Skills for Claude Code"></picture></a>

I built **[React Skills](https://github.com/Nupke/react-claude-skills)** to help Claude Code refactor large React components. Run [`/component-decompose`](https://github.com/Nupke/react-claude-skills/blob/main/commands/component-decompose.md#workflow) on a checkout page that mixes UI, validation and API calls. One agent plans the split. Another extracts components and hooks, then runs the project checks.

[22 skills](https://github.com/Nupke/react-claude-skills/tree/main/skills) · [10 commands](https://github.com/Nupke/react-claude-skills/tree/main/commands) · [4 agents](https://github.com/Nupke/react-claude-skills/tree/main/agents)

<a href="https://github.com/BAITC-Hacks/hack-810705c9-bgk-team"><picture><source media="(max-width: 700px)" srcset="./assets/ai-sana-mobile.svg"><img width="100%" src="./assets/ai-sana.svg" alt="AI-Sana — Matching student teams with projects"></picture></a>

For **[AI-Sana](https://github.com/BAITC-Hacks/hack-810705c9-bgk-team)**, I built a system that recommends business projects to student teams. My [ranking algorithm](https://github.com/BAITC-Hacks/hack-810705c9-bgk-team/blob/main/apps/presentation-layer/src/features/recommendations/model/rank.ts#L26-L50) weighs team fit (70%) and project readiness (30%). Students can see which roles and skills they’re missing before they apply.

[Scoring](https://github.com/BAITC-Hacks/hack-810705c9-bgk-team/pull/6) · [Matching](https://github.com/BAITC-Hacks/hack-810705c9-bgk-team/pull/7) · [Chat with files](https://github.com/BAITC-Hacks/hack-810705c9-bgk-team/pull/19)

<details>
<summary><strong>Five more projects</strong></summary>

- **[Logic game](https://github.com/Nupke/logic-game)** — A React game that gives you one minute to solve a set of random arithmetic problems.
- **[BLE dashboard](https://github.com/Nupke/Person_tracking_system)** — A Flask app that [streams Bluetooth signal readings](https://github.com/Nupke/Person_tracking_system/blob/master/app/detection.py) from three MQTT scanners to a browser over Socket.IO.
- **[Flutter timer](https://github.com/Nupke/flutter-bloc-getx-timer)** — I built the same countdown [three ways](https://github.com/Nupke/flutter-bloc-getx-timer/tree/main/lib/src) to compare state management in StatefulWidget, BLoC and GetX.
- **[Daily dashboard](https://github.com/Nupke/test-skill-claude-app)** — A [React dashboard](https://github.com/Nupke/test-skill-claude-app/blob/main/src/pages/dashboard/DashboardPage.tsx) with Almaty’s five-day forecast, exchange rates and crypto price charts.
- **[Go task API](https://github.com/Nupke/todo-golang)** — A REST API built with Gin and PostgreSQL. [One transaction](https://github.com/Nupke/todo-golang/blob/main/pkg/repository/todo_item_postgres.go#L16-L39) creates a task and adds it to a list.

</details>

## Writing

### [Why cards disappeared when I scrolled back up ↗](https://github.com/Nupke/Nupke/blob/main/writing/scroll-reversals.md)

What looks like a slow network request can be a list discarding cards too soon. Here’s how I adjusted a virtualized React board and wrote a test that can tell whether a card stayed mounted.

**React guides from my Claude Code plugin**

- [How do you keep a page from jumping while data loads?](https://github.com/Nupke/react-claude-skills/blob/main/skills/08-react-loading-and-error-states/SKILL.md)
- [When is it worth memoizing a component or virtualizing a list?](https://github.com/Nupke/react-claude-skills/blob/main/skills/15-react-performance/SKILL.md)
- [Where should filters, drafts and server data live?](https://github.com/Nupke/react-claude-skills/blob/main/skills/18-react-state-management/SKILL.md)

## On GitHub

<picture>
  <source media="(max-width: 700px)" srcset="./assets/milestones-small.svg">
  <img width="100%" src="./assets/milestones.svg" alt="Joined GitHub in 2019 · 22 React skills · 10 Claude commands · 16 pull requests merged in AI-Sana">
</picture>

<p align="center"><a href="https://github.com/Nupke?tab=repositories">All repositories ↗</a> · <a href="https://github.com/Nupke/react-claude-skills/issues">Plugin issues ↗</a></p>
