# David Greer: building with Grok

I'm a restaurant general manager at Jersey Mike's in Reno, Nevada, and I own a small snow-removal and junk-hauling business, Sierra Snow and Junk. I don't have a computer science degree. Between shifts and family life, I've built a personal team of about 20 specialist bots on Grok Bot, and I direct it mostly from my phone.

[GitHub](https://github.com/davidraygun) · [X](https://x.com/davidraygunn)

This repository describes how that system is organized. The working system is private.

## What I've built on Grok

As I handed Grok Bot repeated jobs, I split them among specialists, each with a written role and limits. I talk to one front-door bot, Boss, and Boss assigns the work.

- **Trading desk.** A multi-lane system with paper tests, nightly planning runs, and independent audits. Every buy must pass a risk check within limits I set, and I approve changes to the system. Strategies and financial data are private.
- **Apps with Grok Build.** Grok Build Buddy helps me build apps and sites. A private trading dashboard is in progress, planned as a Grok Build app, and won't go live until it passes independent review.
- **3D work.** Blender and Unreal Engine 5 scenes, image-to-3D game assets, game prototypes, and an animated zoom from the universe down to atoms.
- **Local AI.** I run open models on my Windows PC with LM Studio and a local agent, and I've experimented with fine-tuning.
- **Family support.** A dedicated bot helps my family with Type 1 diabetes, without replacing medical advice.

## The bot team

| Bot | Role |
| --- | --- |
| Boss | Front door; routes requests, collects results, and brings me decisions |
| JM Assistant | Helps with restaurant management, interviews, and daily planning |
| GroupMe Poster | Posts team messages only after I approve the exact text |
| AI Crew Lead | Coordinates Claude, ChatGPT/Codex, Gemini, and Antigravity on builds, reviews, and retests |
| Brand Deals | Tracks creator partnerships, from pitches to filming plans and deliverables |
| ETF Trader | Handles fund-focused lanes of the trading desk |
| 3D Studio | Works on Blender, Unreal Engine 5, and game assets |
| Weekly Sync | Group check-in where several bots review the week and plan the next one |
| Cyber Security | Watches for security issues and vets tools, repositories, and model files before use |
| Stock Research | Read-only market research; never places trades |
| Trend Trader | Runs one dedicated trading lane |
| Repo Guard | Read-only watcher for code changes and differences between live code and the main branch |
| Group Grok Bot | Shared assistant in a family group chat |
| Family History | Researches family history from public records; currently paused |
| Sierra Snow | Handles quotes, weather watch, and job scheduling for Sierra Snow and Junk |
| Finance | Helps with personal budgeting and spending decisions |
| Equity Trader | Handles another trading lane and works within the same desk risk checks |
| Xterra | Advises on vehicle maintenance, modifications, and off-road trips |
| Inbox Triage | Sorts email and forwards actionable items to the right specialist |
| T1D Family | Provides general organizational support for managing Type 1 diabetes at home |
| Grok Build Buddy | Builds and maintains apps and repositories with Grok Build |
| Local AI Lab | Manages local models and fine-tuning experiments |

## Orchestration patterns

- **One front door.** Each specialist has a clear lane and reports to Boss. I get one stream of updates on my phone, and bots stay quiet when nothing changed.
- **Events and schedules.** Gmail triggers wake bots when relevant email arrives. Scheduled routines handle briefs, nightly planning, and weekly reviews. New routines stay off until I enable them.
- **A cross-model AI crew.** Grok Bot directs Claude, ChatGPT/Codex, Gemini, and Antigravity. Those tools send results by email, and Grok replies in each tool's workspace.
- **Independent review.** The author never reviews its own code. A failed review stops the release until a fix passes rechecking.
- **Swarm, then synthesize.** Fast models investigate different angles on a hard question, a top model combines their findings, and small prototypes test the best ideas.
- **Security before install.** Cyber Security vets every third-party tool for maintainer reputation, license, and supply-chain risks. Non-commercial and research-only components aren't allowed.
- **Live code matches main.** Repo Guard checks this after merges and every weekday morning. Merges need my approval.

More detail is in [reusable patterns](docs/patterns.md).

## Architecture

```mermaid
flowchart TD
    D["David, mostly on phone"] <--> B["Boss: front door"]
    E["Email events and schedules"] --> B
    E --> S["Specialist bots"]
    B <--> S
    S --> W["Work, business, home"]
    S --> T["Trading desk: research, planning, risk checks"]
    B --> C["Cyber Security: vet before install"]
    B <--> A["AI Crew Lead"]
    A <--> M["Claude, ChatGPT/Codex, Gemini, Antigravity"]
    M --> R["Independent review by a different AI"]
    R --> G["David approves release"]
    G --> L["Live system"]
    B --> RG["Repo Guard: live code matches main"]
    RG -.-> L
```

## Lessons learned and feedback for Grok

- **Delegate properly.** The coordinator becomes a bottleneck if it does too much itself. Clear lanes and handoffs with a named owner helped more than adding bots.
- **Require evidence.** A bot once reported a limit as enforced when it wasn't. Now safety claims need a test or log entry. It would help if Grok attached verification evidence to completed tasks.
- **Follow up quickly.** Work can finish fast and then sit between steps. I now set deadlines around an hour, with a backup check. A shared board showing each task's owner and due time would help.
- **Usage limits.** Parallel work can exhaust limits mid-review. I'd like one view of remaining usage across providers, a warning before long jobs, and a queue that resumes work when a limit resets.
- **Browser sign-ins.** One agent can be signed in to a site while another sees it as signed out. I'd like to choose which agents share a signed-in browser session.
- **Multi-agent coordination.** Connecting to other AI tools relies on a homemade email bridge. Native handoffs to outside models, with results returned to the coordinator, would remove that plumbing.
- **Approval controls.** Phone approval cards are useful. I'd like one shared history of those approvals across all my bots.

## What I'd build with Ultra and early access

- **Finish the private dashboard** with Grok Build, with phone access and strict privacy controls.
- **Move more of the AI crew's work to Grok**, using the Grok API and early models for independent reviews and research, and compare the results.
- **Publish a starter setup for non-engineers**: reusable bot roles and approval rules for small-business owners.
- **Use Grok image, video, and voice features** for concept art, storyboards, and narration in my 3D projects.
- **Send back regular feedback** from daily use, as someone who came to this without a software background.

## License

The text in this repository is available under the [MIT License](LICENSE).
