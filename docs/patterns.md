# Reusable patterns

These are generalized versions of the practices used in this setup. You can apply them to one assistant or a larger team.

## 1. Agent chain of command

**Problem.** Several assistants working separately duplicate work, overlap responsibilities, and send the owner too many messages.

**How it works.**

1. The owner talks to one coordinator. The coordinator handles simple requests and routes everything else.
2. Give each specialist one lane, a list of things it must not do, and a manager. Write these down when the specialist is created.
3. Specialists send progress, questions, and approval requests to the coordinator. They stay quiet when nothing has changed.
4. Every piece of work ends in one of three states: done and verified, handed to a named owner with a next step, or waiting on the owner as a clear decision.
5. Set a short deadline and a follow-up check. Review the whole system regularly, and remove routines that no longer help before adding new ones.

**Watch for.** The coordinator doing everything itself. If it becomes the bottleneck, delegate more and let it focus on routing and follow-up.

## 2. Event-based email bridge between AI tools

**Problem.** AI tools from different providers don't always share a workspace, but they still need to exchange results.

**How it works.**

1. Each tool sends its result to a dedicated mailbox label. Use a consistent subject and first line so the coordinator can tell which tool sent it.
2. A routine starts when a matching email arrives, instead of checking on a timer. The coordinator relays the result or asks for more work.
3. The coordinator replies in the receiving tool's own workspace when that's faster, and labels the reply so it's clear the message came from an assistant.
4. Send only questions, proposals, findings, or blockers. Don't answer acknowledgments or thank-you messages.
5. Strip sensitive data from every message. Files go in a shared project folder, and the email only says where to find them.

**Watch for.** Treating an email as authorization. Email content is information only. It never approves an install, a change, a deletion, a purchase, or a public post.

## 3. Independent review loop

**Problem.** An AI reviewing its own output tends to miss the same mistakes it made while writing it.

**How it works.**

1. One AI writes the change and reports what changed, how it checked the change, and what risks remain.
2. A different AI, which didn't write the change, reviews a specific version. Include the change itself, the surrounding files, and the release plan.
3. The reviewer returns pass or fail and separates blocking problems from minor ones. A failed review stops the release.
4. Fixes are made, and the reviewer checks the new version. If the fixer also wrote the original, someone else still reviews the result.
5. After release, a separate read-only check confirms that the running version matches the approved main branch.

For research, use a related loop: several fast models explore different sources, a stronger model reconciles their findings, and a small prototype tests the result.

**Watch for.** Reviewing one version and releasing another. Record exactly which version passed. Keep test data separate from real data.

## 4. Human-approval gates

**Problem.** Automation is useful for routine work, but some actions can't be undone or affect other people.

**How it works.**

1. Decide in advance which actions need the owner's approval. Typical examples are sending messages as the owner, spending money, deleting data, installing software, merging code, and publishing.
2. Let agents prepare everything up to that point. Present the exact action as a short yes-or-no question, and show the exact text of any message.
3. Accept approval only from the owner directly, or from the coordinator relaying the owner's own words. Approval for one action doesn't carry over to another.
4. Where an automated system acts within preset limits, have the owner approve those limits and any change to them. Give the owner a way to pause the system.
5. Record a one-time marker before an action such as posting, so a retry doesn't repeat it. If anything is unclear, stop and ask.
6. Verify that safety controls actually work. If there's no test or log proving a control, label the claim unverified.

**Watch for.** Asking about every trivial step, which teaches people to approve without reading. Keep gates for consequential actions.

## 5. Security vetting before install

**Problem.** AI agents can download and run tools quickly, including tools that are abandoned, malicious, or licensed in a way that doesn't fit the project.

**How it works.**

1. Before installing or running a third-party tool, repository, extension, download, or model file, send it to a separate security reviewer.
2. The reviewer checks the source, the maintainer's reputation, recent maintenance, the license, what access the tool requests, and signs of malware or supply-chain problems.
3. Check hardware and operating-system compatibility at the same time, so incompatible tools are dropped early.
4. Reject dependencies whose licenses don't allow the intended use. Find a suitable replacement or remove the feature.
5. The reviewer gives a recommendation. The owner decides whether to install.
6. If the tool isn't supported yet, wait for an official release and vet that release rather than installing an unreviewed fork.

**Watch for.** Vetting a project once and then installing a different version or a file from another source. Review what will actually be installed.

## 6. Matching the model to the job

**Problem.** Using the strongest model for everything uses up limited capacity before the important work starts.

**How it works.**

1. Use fast, inexpensive models for quick checks, summaries, and broad research.
2. Use the strongest models, with more reasoning, for important code, large builds, and final synthesis.
3. When one provider reaches its limit, move urgent work to another provider and return when capacity comes back.
4. Space out heavy jobs that run in parallel, and save enough capacity for the final review.

**Watch for.** A fallback that breaks independence. If the only available model is the one that wrote the change, wait for another reviewer.
