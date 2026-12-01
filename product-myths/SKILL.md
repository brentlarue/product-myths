---
name: product-myths
description: Check a PRD, product plan, strategy doc, roadmap, pitch or hiring plan against the Product Myths catalogue (productmyths.com) and flag where it rests on a belief the evidence does not support, quoting the line and linking the evidence. Use when the user asks to check, review or pressure-test a product document for product myths, false beliefs or common product misconceptions.
---

# Product Myths check

Check a product document against the myths catalogued at https://productmyths.com: beliefs product teams act on
that the evidence does not support. A flag is a question for the author, not a verdict.

This copy carries 12 myths, sources last checked 2026-12-01. The latest version is
always at https://productmyths.com/skill/.

## How to run the check

1. Get the document. If the user started this with the `/product-myths` slash command, whatever
   follows it (a file path, a link or pasted text) is the document. If they have not shared one, ask
   for it: pasted text, a file, or a link you can open.
2. Read all of it before judging. Note what it is (PRD, strategy, pitch, roadmap, hiring plan) and
   the decision it is meant to support.
3. For each myth below, decide whether the document **relies on** the belief: a decision, number or
   plan in it only makes sense if the belief is true. Mentioning a topic is not relying on it.
4. Check the exception. Several myths name when the belief does hold (the last heading under
   "What the evidence shows" usually says when). If the document states that condition and its
   reasoning, it is clear.
5. Quote the exact line or lines. No quote, no flag.
6. Write the result in the format below. If nothing applies, say so plainly; never stretch a match
   to have something to report.

## Output

Start with one line: `Leans on N of 12 myths.` or `No myths found.`

Then, for each flag:

> **⚠ 03. If we're cheaper, we'll win more customers**
> "We will price 30% below Acme to win share in year one." (Pricing, p. 4)
> **Why it matters:** one or two sentences from "What's true", in the document's own terms.
> **Ask instead:** one question the author can answer with evidence.
> **Read:** the myth's page link.

Then a short **Clear** list: each myth you checked and found the document does not rely on, by
number and title, with a few words on why where it is close.

Keep it short and specific. Do not rewrite the document unless asked.

## Rules

- Use only the evidence summarised here and on the linked pages. Never invent a study, figure or
  quote. If you can open a myth's page, you may cite one of its sources by name and link.
- Judge what the document commits to, not its tone. A bold claim backed by its own data is clear.
- Be direct. No lectures, no scores, no praise padding.

## The myths

### 01. If you build it, they will come

**What's true:** Products rarely find their users on their own; founders have to go and get the first ones by hand, and distribution has to be built as deliberately as the product.

**What the evidence shows:**
- Startups that took off were usually pushed
- Good products stall for want of distribution
- Distribution is built, and it wears out
- When it does work, the market did the pulling

**Signs in a document:**
- "Once it's live, users will find it" or "word of mouth will carry it"
- A launch plan that is a launch date, with no named channel, list of first customers or person who owns getting them
- Growth forecasts that rest on product quality alone

**Page, with every source:** https://productmyths.com/myths/if-you-build-it-they-will-come/

### 02. Users know what they want

**What's true:** Users are reliable witnesses to their problems and unreliable designers of their solutions, so ask what they did and watch what they do rather than asking which features to build.

**What the evidence shows:**
- People can't reliably say why they choose what they choose
- The biggest wins are things nobody asked for
- Ask about the problem, then test the answer

**Signs in a document:**
- "Customers asked for X, so we're building X"
- A roadmap taken straight from a feature-request vote or survey ranking
- Validation by hypothetical questions: "would you use", "would you pay for"
- "Users told us they'd pay" with no payment, pre-order or behaviour behind it

**Page, with every source:** https://productmyths.com/myths/users-know-what-they-want/

### 03. If we're cheaper, we'll win more customers

**What's true:** A price cut rarely buys enough extra volume to pay for itself, a low price reads as low quality, and a startup that never loses a deal on price is undercharging.

**What the evidence shows:**
- The extra volume rarely pays for the discount
- A low price tells buyers something
- Startups undercharge, and cost-plus is how they do it
- Losing some deals on price is the point

**Signs in a document:**
- "Undercut competitor X" or "price below the market to win share"
- Cost-plus pricing (cost plus a margin) with no test of what buyers will pay
- Volume forecasts that assume a price cut pays for itself
- "We never lose a deal on price" presented as good news

**Page, with every source:** https://productmyths.com/myths/lower-prices-win-customers/

### 04. We just need more people to ship faster

**What's true:** Extra hands speed up only work that splits cleanly; on coupled work every person, or agent, you add brings coordination cost that can cancel the gain.

**What the evidence shows:**
- Coordination grows faster than the team
- Leaders who lived it now hire later
- It works when the work splits, or when people arrive early
- Agents change the price of a head, not the cost of coordination

**Signs in a document:**
- Recovering a slipping date by adding engineers, contractors or agents
- A hiring plan that maps headcount to delivery speed in a straight line
- Adding people to coupled work late in a project

**Page, with every source:** https://productmyths.com/myths/more-people-ship-faster/

### 05. Good products don't have troubled times

**What's true:** Nearly every product with real fit goes through quarters of churn, stalled acquisition or falling use; whether it recovers depends on whether its core users are still deeply engaged.

**What the evidence shows:**
- Products with undeniable fit have bad quarters
- Sometimes the trouble is inside the building
- Most of them came back
- Judge the core, not the average

**Signs in a document:**
- "Churn rose this quarter, so we've lost product-market fit"
- A pivot, kill or rewrite decision based on one or two bad quarters of averages
- Health judged on all users, with no look at whether the core users are still engaged

**Page, with every source:** https://productmyths.com/myths/good-products-dont-have-troubled-times/

### 06. More features means more value

**What's true:** Most features in a typical product go unused and extra capability can leave buyers less satisfied; parity matters where a missing item disqualifies you, and stops paying beyond that.

**What the evidence shows:**
- Most features go unused
- Features win the shelf and lose the user
- Parity is a floor, not a strategy
- Incumbents overshoot, and the next tool comes in underneath

**Signs in a document:**
- "Add X for parity" with no evidence that its absence loses deals
- A roadmap measured in features shipped
- Value promised through more options, settings or modes
- A checklist of every competitor feature, to be matched

**Page, with every source:** https://productmyths.com/myths/more-features-more-value/

### 07. If it works for big tech, it'll work for us

**What's true:** A famous company's practice is its answer to its own problem at its own scale; copying the visible form without the conditions behind it rarely brings the result along.

**What the evidence shows:**
- You copy the winners' form, not what made it work
- The AI-first playbook is being tested in public
- Their numbers come from their context
- Copying works when you copy the reason

**Signs in a document:**
- "Spotify, Amazon or Google does X, so we will"
- Adopting a famous practice (squads, six-page memos, AI-first mandates) without naming the problem it solved there
- Another company's benchmark used as a target with no account of its context

**Page, with every source:** https://productmyths.com/myths/copy-what-works/

### 08. You can ship it fast or you can ship it right

**What's true:** Over time the fastest teams are also the most stable; speed comes from smaller scope, smaller changes and safer rollouts, while skipped quality comes back as rework that slows you down.

**What the evidence shows:**
- Breaking things turned out to be slow
- The fastest teams break the least
- Speed comes from smaller bets, not lower standards
- The true part: polish can wait, and some trades are real
- AI makes code cheap and checking expensive

**Signs in a document:**
- "We'll fix it after launch" or "we can clean it up in v2", said about defects rather than features
- A date held by cutting testing, review or staged rollout instead of cutting scope
- Quality work (tests, monitoring, rollback) planned as a phase after the release
- AI-assisted speed reported as PRs, tasks or lines shipped, with no change-failure or incident number beside it

**Page, with every source:** https://productmyths.com/myths/speed-over-quality/

### 09. Good process makes good products

**What's true:** Process makes good work repeatable and known failures rarer, but it cannot supply the judgment about what to build; once a team is measured on following it, process starts to stand in for the result it was meant to serve.

**What the evidence shows:**
- Process turns into a proxy for the result
- It tunes you for the market you already have
- More gates rarely buy more safety
- Process works when people own it
- Agents make process cheap to run, not judgment cheap to have

**Signs in a document:**
- "We followed the process" offered as the explanation for a bad outcome
- A missed deadline, bug or incident answered with a new approval step, sign-off or template, with no account of what the existing ones failed to catch
- Success defined as stages passed, rituals held or documents completed, rather than as a change for users
- One heavyweight workflow (stage gates, a spec template, an agent pipeline) mandated for every piece of work regardless of its size

**Page, with every source:** https://productmyths.com/myths/good-process-makes-good-products/

### 10. Technical debt is always bad

**What's true:** Taking on some technical debt on purpose helps you ship sooner and learn faster. The debt that hurts is the kind nobody chose and nobody tracks.

**What the evidence shows:**
- The man who coined it wanted you to borrow
- Prudent debt and reckless debt are different loans
- Pay it down where the interest is
- AI makes borrowing cheaper, and repaying too

**Signs in a document:**
- "Zero tech debt" or "clean it all up before launch" as a goal in its own right
- A standing tech-debt sprint or percentage with no named area, payoff or reason
- Shortcuts taken with no record of what was borrowed or when it falls due
- A from-scratch rewrite proposed to "get rid of the debt"
- "The agents can clean it up later" as the repayment plan

**Page, with every source:** https://productmyths.com/myths/tech-debt-is-always-bad/

### 11. The roadmap is a promise

**What's true:** A feature-and-date roadmap is a stack of guesses that will mostly change; keep the few real commitments separate, make them after discovery, and let the rest of the roadmap say where you are heading and why.

**What the evidence shows:**
- Half the features on it won't do what they were for
- Dates fail in the tail, not on average
- Some commitments are right; make them late and few
- AI makes long feature lists go stale faster

**Signs in a document:**
- A roadmap that is a list of features, each with a ship date or quarter, and no problem or outcome attached
- Dates given to sales or customers before any discovery or design work has been done
- "It's on the roadmap" used as an answer to a customer or deal
- A twelve-month plan of AI features written against the models available today
- Success measured as items shipped on date, not as results the items were meant to produce

**Page, with every source:** https://productmyths.com/myths/roadmap-is-a-promise/

### 12. If someone's already doing it, there's no room for you

**What's true:** Competitors are usually evidence that a market exists, and startups die far more often of finding no market than of rivals; the fear is right about commodity markets and, in AI, about the model supplier who can ship your product itself.

**What the evidence shows:**
- Competitors mean the market is real
- Startups rarely die of their competitors
- Crowded markets are won by the unhappy customer
- What the fear gets right: commodities, and the supplier next door

**Signs in a document:**
- "There are already five companies doing this" given as the reason to drop an idea
- A competitor slide that reads "no direct competitors"
- A niche chosen because nobody else is in it, with no evidence that anyone in it wants the product
- A roadmap reshuffled after a rival announces funding or a feature

**Page, with every source:** https://productmyths.com/myths/someone-is-already-doing-it/
