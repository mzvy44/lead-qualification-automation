# Automated Lead Qualification Software: What It Automates, What Each Message Costs, and When a Form Score Is Enough (CloseBot Plans Compared)

Automated lead qualification software decides which inbound leads get a human reply, and the better tools now run the first conversation themselves. CloseBot is the second kind: an AI agent that answers on the text channels inside your CRM, asks your qualifying questions, works through objections, follows up and books the meeting on your calendar. Two meters drive your bill — agent messages and the AI provider tokens you pay for directly. Get both numbers before you compare subscriptions, because a cheap-looking plan with heavy message volume costs more than a mid-tier one with light volume.

> **Most readers should start on Free, then move to Business.** Free includes 100 agent messages a month with no card, enough to test one channel and one offer. Business folds message costs into the subscription, so a working flow doesn't turn into a surprise per-message invoice. Agencies reselling AI agents to clients want Agency: white-label portal, unlimited seats, re-billable message costs, 7-day trial. 👉 [Check CloseBot's current plans and message limits](https://app.closebot.com/a?fpr=li87)

## CloseBot plans at a glance

| Plan | Who it's for | What you get | Price & billing | Link |
| --- | --- | --- | --- | --- |
| **Free** | Testing one agent on one channel, low volume | 100 agent messages a month included, no credit card | $0; $0.08 per message beyond 100 | [Start on the Free plan](https://app.closebot.com/a?fpr=li87) |
| **Business** | In-house teams qualifying and booking from their own CRM | No per-message charge inside your allowance; wallet-based overage protection when you exceed it | Monthly subscription priced by message volume; overage drawn from a wallet | [See the Business plan](https://app.closebot.com/a?fpr=li87) |
| **Agency** | Agencies building done-for-you AI agent services to resell | White-label client portal, unlimited team seats, unlimited training uploads, re-bill all costs, up to 100k AI replies, 50+ extra templates, 24/7 human support | Monthly subscription plus a flat per-message cost you re-bill at your own markup; 7-day trial, no refunds | [Start the Agency plan trial](https://app.closebot.com/a?fpr=li87) |

Three things sit outside those numbers. CloseBot V2 requires your own AI provider API key, so Anthropic or OpenAI token costs are billed to you, not to CloseBot. Knowledge library storage is billed on the text size of what you upload (1 MB of text is roughly 1,000 pages). And one message equals one segment unless you use the Agent Node with tools and long instructions, which switches that agent to token billing — heavier agents can burn more than one segment per reply.

## What automated lead qualification actually automates

The category runs a six-stage pipeline: receive a lead from a form, API, webhook or CSV; normalize and dedupe it against existing records; enrich company and contact data; score it against your ideal customer profile; route it or sync the result to the CRM; notify whoever needs to act. Most tools stop at stage four and hand back a number.

CloseBot pushes into the conversation instead. Its agent replies to a new lead on the text channels your CRM already supports — SMS, email, web chat, Facebook Messenger, Instagram DM, WhatsApp — asks the qualifying questions you wrote, answers from your knowledge base, handles objections, and checks your connected calendar for open slots before creating the event. It can cancel and reschedule, update contact properties, add tags in HighLevel or lists in HubSpot, send an email, or call an outside system through a custom tool.

Follow-up is where most inbound leaks. CloseBot allows up to four cadences per job flow, each with its own timing and extra instructions, and the agent can move a lead between cadences based on how they behave. The rules reset when a lead replies, and it respects your source's follow-up windows so nobody gets a message at 2am or on a Sunday.

Handoff matters as much as booking. When the agent hits a question it can't answer, it flags you, and after you supply the answer it can go back to the lead with it. Before going live, the Testing Portal lets you preview responses and see exactly which properties, lists and calendars the agent will touch.

## Score or qualification? The difference shows up in your CRM

A high score does not mean the lead is ready to buy, and a thin record does not mean they're a bad fit. Scoring ranks opportunities. Qualification answers a different question: is the evidence you have sufficient and relevant enough to justify a specific next step.

That distinction has practical consequences for how you read the agent's output. Evidence-based qualification uses what the lead actually said — budget, timing, need, fit — plus trusted context from your business. When something is unknown, it stays unknown; the agent asks one more question that would change the decision, waits for more signal, or pushes the case to a person. Missing data never gets quietly treated as a positive.

So when you evaluate any tool in this category, ask what it does with a lead who answers two questions and goes silent. If the answer is "scores them 71 and routes to sales," you've bought a ranking engine with a chat window. If the answer is "keeps asking, then leaves the gap visible in the CRM and flags it," you've bought qualification.

## What it really costs per month

CloseBot's pricing is metered by conversation volume, not by lead count, so the arithmetic you need is messages, not records. On the free plan, 100 messages are included and anything beyond runs $0.08 per message: a campaign that pushes 600 extra messages costs $48 in CloseBot fees before your provider charges a cent for tokens. Business absorbs message costs inside the subscription until you pass your allowance, then draws overage from a wallet you top up. Agency adds a flat per-message rate you re-bill to clients at whatever markup you set, with client wallet payments landing in your own Stripe account.

Two caveats on Agency math. CloseBot's plans page currently lists $0.012 per message for agency billing while its help documentation still shows $0.006, so confirm the live rate before you build a margin model on it. And CloseBot states plainly that it does not issue refunds; the 7-day trial on paid plans is the risk-free window.

Compare that with per-lead pricing and the trade-off becomes obvious. QuickOn, a qualification tool that scores records rather than holding conversations, publishes Free at 100 leads a month, Starter at $49 for 1,000 leads ($0.05 per lead over), Growth at $149 for 5,000 ($0.03 over) and Scale at $499 for 25,000 ($0.02 over), with enrichment billed separately. If you take 5,000 form fills a month but only 300 of them ever reply, per-message pricing fits you better. If you run thousands of real conversations, a per-lead meter will usually come out cheaper. Estimate the right unit before you compare headline prices.

## Where CloseBot stops

It's a text agent. If your inbound is phone calls, CloseBot won't answer them; the documented approach is running a voice provider alongside it and saving transcripts to contact fields for the agent to read.

Native CRM coverage is HubSpot and HighLevel. On HubSpot, contact data stays in HubSpot and the agent works through the app's webhook events and API. If you run Salesforce, Pipedrive, Zoho or Freshsales, check integration support before you plan a rollout, because the native path isn't there.

Base subscription prices for Business and Agency scale with message volume, so the figure you'll pay depends on the allowance you pick at checkout. Confirm that number for your actual monthly volume rather than budgeting from the per-message rate alone.

## Who should skip it

If you only need to rank form submissions against a rubric and route them, a scoring tool or your CRM's built-in scoring does the job for less. Salesforce's own lead qualification guidance describes AI scoring that updates continuously from behavioral, firmographic and intent signals, with an outbound agent that drafts outreach and updates opportunities inside permissions you set — that's a reasonable path if you already live in Sales Cloud.

If your automation needs are glue rather than conversation, Zapier-style workflows will score form fields, verify emails and fire Slack alerts without a new platform. And if your qualification logic is a fixed checklist with no dialogue, a conversational agent is overkill; you're paying for objection handling and follow-up you won't use.

## Before you connect anything: a setup checklist

1. **Write the qualification criteria down.** Industries, company size, titles, geography, disqualifiers, and the behaviors that usually precede a purchase.
2. **Pick the channels you'll actually answer.** Every channel you switch on is one the agent must handle well on day one.
3. **Load the knowledge base.** Pricing objections, feature questions and policy answers all come from here, and storage is billed by text volume, so trim what you upload.
4. **Connect the calendar and check timezones.** The agent offers slots conversationally and falls back to the source timezone when the CRM has none.
5. **Map CRM fields, tags and lists.** Decide which properties the agent may write before it writes them.
6. **Rehearse in the Testing Portal.** Preview replies and confirm which properties, lists and calendars get touched.
7. **Agree with sales on what "qualified" means.** Otherwise the agent books meetings nobody follows up on.

## How to measure it after 90 days

Score accuracy alone tells you little. Track MQL-to-SQL conversion, time to first contact, cost per qualified lead, sales acceptance rate of what the agent hands over, and pipeline velocity. If high-scoring conversations aren't converting, the fix is usually in your questions and thresholds, not the model. Re-check quarterly.

## FAQ

**Can it qualify without a long form?** Yes. The agent asks one question at a time inside the conversation, which is the point of running qualification in a chat channel rather than behind a 12-field gate.

**What happens when a lead goes quiet?** Up to four follow-up cadences per flow, each with its own timing, with the agent switching cadences based on behavior and respecting quiet hours.

**Can it book, reschedule and cancel meetings?** Yes, against a connected calendar, and it can tag the contact when the calendar returns nothing.

**Does it sync to my CRM?** Natively to HubSpot and HighLevel, including contact properties and lists. Other CRMs need checking first.

**Is there a free trial?** The Free plan is $0 with no card and 100 messages a month. Paid plans get a 7-day trial. CloseBot does not refund.

**How is the bill calculated?** Messages the agent sends, plus your own AI provider tokens, plus knowledge storage. Model choice and instruction length both move the token line.

## Picking the right setup

Low inbound volume, one channel, one offer: stay on Free until the agent books something, then move to Business. Multiple channels with real conversation volume: Business, and budget the token line separately from the subscription. Agency work with client-facing branding and re-billing: Agency, with the 7-day trial used to test one live client flow before you commit.

Two things to confirm before you pay: the base subscription for your monthly message volume, and whether your CRM is on the native integration list. 👉 [Start with CloseBot's Free plan and see the paid tiers](https://app.closebot.com/a?fpr=li87)
