---
title: "Checking the Agent Costs 8 Cents a Session. That Is the Part That Pays."
date: 2026-12-28
categories:
  - blog
tags:
  - tech
  - agents
  - cost
  - verification
---

Most conversations about the cost of an AI agent are really about the model bill: tokens in, tokens out, price per million. This post is about the other line item — the check that decides whether the work was right — and why it is the one that pays.

Three teams published numbers on that check recently. Replit pointed two swarms of coding agents at its billing ledger, cut database statements by 77%, then had to prove that the speed-up hadn't changed what it charged. Google DeepMind priced a security check at eight cents per coding session. Perplexity set an agent on its own latency metrics every weekday morning and cut the time a session takes to open.

None of them got there with a better model. All of them built something that could tell whether the work was right, and the returns showed up in support tickets, revert rates and load times rather than on the model bill.

## A balance can be right while the charge is wrong

Replit rebuilt its usage billing in-house rather than buy the platform it was evaluating, which it [says would have cost seven figures a year](https://frontier.replit.com/rebuilding-replit-billing/), and pointed two swarms of coding agents at the new ledger: one to make it faster, one to check that making it faster had not changed what it charged.

The first swarm found a way to cut the number of database statements used to debit an account by 77%, with a 74% cut in p99 latency for batch writes and about 5% end to end — most of the wait, it turned out, happened before the write began. (An earlier attempt, one transaction per customer, pushed database CPU from 15% to 95-99% and built a three-minute backlog, and the agents reverted to one commit per batch.) The speed-up came from settling a whole batch at once: the ledger calculates what each of ten calls spent, then writes the grant's new balance once, instead of walking the calls one at a time.

That change is what raised the question their benchmark could not answer. The billing rules say a call draws from the customer's plan credits first, and only then from the top-ups they bought — so which kind of credit pays for a call depends on how much plan credit is left when that call arrives. A batch settles many calls at once, and the same total is compatible with a different answer for each one.

Here it is in its smallest form. An account holds 15 cents of plan credits and $5 of purchased credits, and two calls arrive that cost 10 cents each.

The specification — the rule the ledger is meant to follow, applied one call at a time — charges them in arrival order: the first call takes 10 cents from the plan, leaving 5, and the second takes the last 5 cents of the plan plus 5 cents from the top-up. The grouped calculation the agents wrote can land on a different split: the first call 5 cents plan and 5 cents top-up, the second 10 cents plan. Both end at $4.95 with the plan at zero. Every balance matches. What differs is the per-call charge: the 5 cents of top-up that the specification assigns to the second call has been charged to the first.

<figure>
  <img src="/assets/images2/balance-vs-charge.svg" alt="Worked example: 15 cents of plan credits plus 5 dollars of top-up, two calls at 10 cents each. One-at-a-time charges call B 5 cents plan plus 5 cents top-up; the grouped calculation charges call A that split instead. Both end at the same 4 dollar 95 cent balance">
  <figcaption>Same ending balance, different per-call debit. A benchmark that checks balances passes both; the Lean proof checks the ordering.</figcaption>
</figure>

Replit's benchmark, Slatebench, simulated thousands of accounts and rejected any change whose balances disagreed with an independent calculation. It would pass the split above, because the balance is an invariant the error preserves. What separates the two versions is an ordering rule, stated per call, and no total can express it.

So a second swarm built [tolean](https://github.com/shihangw/tolean), which translates the production Go debit loop into Lean, a proof assistant, and wrote proofs that the grouped calculation charges every call in the same order a one-at-a-time specification would. The proofs now run in continuous integration whenever the Go changes. "If we'd asked only for matching balances, a perfectly valid proof could have missed the error," the engineers wrote. Their own summary of the quarter: "What surprised us was how much more we could afford to verify."

Customers felt it. Between August and November, monthly billing support tickets fell 45%, and reports from customers who had paid but could not resume work fell 70%. The mechanism is how early the ledger notices a balance is empty. In a side-by-side run against the old system, the new ledger flagged an empty balance first about 98% of the time, typically several minutes earlier. That difference decides whether an automatic top-up arrives in time: a balance that lasts one agent five minutes lasts ten agents thirty seconds, so the payment only helps if the system notices the balance is low while there is still time for it to clear. Noticed earlier, the payment starts while the agents keep working instead of after they have stopped. Credit lookups on the usage page were also more than 40 times faster at the 95th percentile, so a customer could check their spending before it became a support ticket.

## The check has a price, and it is small

Google DeepMind put a price on the same kind of check. Its [security oversight agent](https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/) sits at the tool-call boundary of internal coding agents and reviewed more than 30 million tool calls over seven days. 65.5% of them settled in deterministic rules without a language model, at a median under a millisecond and a mean of 1.20 seconds. It flagged 1.43% of calls for review at an [average of $0.0014 per call](https://deepmind.google/documents/63/SecurityOversightAgent.pdf) — nothing on the rule-decided calls, about $0.0040 on the ones that got an LLM check, and $0.08 per coding session. 98.8% of calls in benign replays were approved, with no drop reported in coding utility.

<figure>
  <img src="/assets/images2/what-a-check-costs.svg" alt="Google DeepMind security oversight agent: 30 million tool calls in 7 days, 65.5 percent settled by deterministic rules, 1.43 percent flagged, 0.0014 dollars average per call and 0.08 dollars per session; rule-first hybrid attack success 19.2 percent against 76.9 percent for an LLM-only classifier">
  <figcaption>Rules decide first, the model is asked last — and the version that can be afforded on every call is also the one that catches more.</figcaption>
</figure>

Cheap here is a design decision rather than a discount. Deterministic code owns the control flow and the verdicts, and the model is asked only about what the rules could not settle: 1.43% of calls were flagged for review. That division is also why the slow tail stays short — a 12.4 second p99 against a one millisecond median — because only a small share of calls ever queues for a model. A monitor that sent every tool call to a model would pay the $0.0040 the paper prices an LLM-checked call at, not its $0.0014 blended average: about three times as much over 30 million calls in seven days.

The decision each of those calls asks for is one bit — allow this tool call, or block it. On the paper's red-team tests the rule-first version made that call better as well as cheaper: 19.2% of attacks got through, against 76.9% when a model graded every call on its own.

## A check you can rerun is the one agents can work against

Replit needed an engineer to write the specification and a second swarm to write the proof. Perplexity's check is one an agent can run by itself: a number it can measure again, on the same harness, without asking anyone.

Its engineers use [Teammates](https://www.perplexity.ai/hub/blog/how-perplexity-made-sessions-faster) — agents that can own ongoing work rather than answer a single prompt. Each Teammate has a persistent workspace with its own terminal, codebase checkout and real browser, plus connections to Snowflake, Datadog, GitHub and Slack; it keeps memory across weeks of experiments and runs scheduled automations without waiting for a human prompt. The engineer picks a metric a user would recognise and reviews what ships. The Teammate builds the harness and tests one change at a time against it.

The loop: an engineer chooses the user-facing metric; the Teammate builds a replay harness, measures the baseline and the run-to-run noise floor, then makes one change and reruns the same workload, checking that the metric moved and the output is identical. Rejected changes go back for the next idea. A kept change is reviewed by an engineer, shipped behind a feature flag, then checked with a held-out experiment.

<figure>
  <img src="/assets/images2/perplexity-loop.svg" alt="The performance loop: an engineer picks the user-facing metric, a Teammate agent builds a replay harness and measures the noise floor, tests one change at a time against the same workload, and every weekday morning compares yesterday with the same weekday a week earlier, walks merged pull requests, reproduces a suspected regression and opens a draft PR. An engineer reviews and ships behind a flag.">
  <figcaption>Engineer picks the metric and merges; the Teammate builds the harness, tests one change at a time, and files the draft PR.</figcaption>
</figure>

Two of those metrics are new: `thread-loaded`, the time from navigation until the first viewable content renders, and `thread-blocking`, main-thread blocking in the ten seconds after. Every weekday morning a Teammate pulls the previous day's numbers for signed-in users against the same weekday a week earlier, walks the pull requests merged in that window, reproduces any suspected regression in its harness, and opens a draft PR with before-and-after figures. An engineer still reviews and merges every fix.

On web for signed-in users, since early September, median session load fell from 1.34 s to 1.14 s (15%), in-app navigation from 860 ms to 545 ms (37%), and p95 blocking from 3.35 s to 2.65 s (21%). A long-session simulator test on iOS put median tap-to-position at 1.28 s against 4.68 s before. Co-founder Johnny Ho [said](https://thenewstack.io/perplexity-engineering-coding-agent/) that merged pull requests grew 3.7-fold over six months and that the revert rate fell more than 55% in three.

## Compare the bill per accepted task, not per token

A check also changes what you can measure. Two systems can land on the same score and cost very different amounts per finished task, and the per-token price tells you nothing about which is which. A [MiniMax paper](https://arxiv.org/abs/2612.13801) runs the same M4 checkpoint through eight mainstream coding harnesses on 230 tasks: top-tier scores converge and per-task token cost varies nearly threefold. Its target is "accepted work per unit of scarce resource under a non-inferiority quality gate," and it claims its own harness matches Claude Code's quality with 57% fewer tokens. The [code is MIT-licensed](https://github.com/MiniMax-AI/minimax-code) and the paper is written by the team that built the harness it evaluates, so treat that clause as a vendor claim — one a quality gate is supposed to make checkable. The public version of the same problem is on a leaderboard this month: Artificial Analysis put Perplexity's CLI joint first on its coding agent index at a score of 60, but at an average $10.92 of API cost per task against $4.13 for GitHub's Copilot Fusion, which scored the same, [as The New Stack reported](https://thenewstack.io/perplexity-engineering-coding-agent/). A threefold spread in cost between scaffolds that score the same is why per-token arithmetic cannot rank them, and why the cases above line up: the gate is what turns a token bill into a cost per accepted task.

<figure>
  <img src="/assets/images2/same-score-cost.svg" alt="Perplexity CLI and GitHub Copilot Fusion both score 60 on the Artificial Analysis coding agent index but cost 10.92 dollars and 4.13 dollars per task; the MiniMax paper finds per-task token cost varies nearly threefold across eight harnesses">
  <figcaption>Same score, 2.6&times; the bill — and the wider paper shows a ~3&times; spread across eight harnesses on one checkpoint.</figcaption>
</figure>

## What this means if you run agents

I would budget the check as a line, not an afterthought. In Google's numbers it is eight cents a session. In Replit's it was a second agent swarm and a Lean proof wired into CI. The expensive part is not running the check but having anything checkable: a benchmark that can distinguish a correct balance from a correct charge, a metric a user would recognise, a specification short enough to state and precise enough to prove.

Then expect the return in operational lines rather than in headcount — support tickets down 45%, revert rate down 55%, a session opening in 545 ms instead of 860. None of those numbers would appear on a model bill, and none of them came from a better model.

## If this is the work in front of you

If you are shipping agents into an enterprise and want to work through this layer deliberately rather than by trial and error, I teach [Build AI Agents for Enterprises](https://maven.com/skanda/ai-agents-enterprises). Everyone teaches you to build an agent. Almost no one teaches you to make it reliable in production.
