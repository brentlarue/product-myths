# Product Myths

An agent skill that checks your PRD, strategy doc, roadmap, pitch or hiring plan against the
evidence-backed myths at [productmyths.com](https://productmyths.com), and flags each line that
rests on a belief the evidence doesn't support.

For each flag you get the line it found, why the evidence disagrees, and one question to answer
before you commit. A flag is a question, not a verdict: several myths have real exceptions, and a
plan that states its reasons can be right to go against the evidence.

The skill is a single [`SKILL.md`](product-myths/SKILL.md) file in the open
[Agent Skills](https://agentskills.io) format. It carries every published myth, a summary of its
evidence and a link to the full page.

## Install

**Claude Code plugin**: in Claude Code, run `/plugin marketplace add brentlarue/product-myths`,
then `/plugin install product-myths@product-myths`. The skill runs as `/product-myths:product-myths`.

**Claude Code, without the plugin**

```sh
mkdir -p ~/.claude/skills/product-myths && curl -fsSL https://productmyths.com/skill/SKILL.md -o ~/.claude/skills/product-myths/SKILL.md
```

Then type `/product-myths docs/prd.md`, or ask: "check my PRD against product myths."

**Claude.ai and the Claude desktop app**: download
[product-myths.zip](https://productmyths.com/skill/product-myths.zip) and upload it in
Settings → Capabilities → Skills.

**Codex, Gemini CLI, Cursor and other coding agents**: copy the `product-myths` folder from this
repo into your agent's skills folder; its documentation says where.

**ChatGPT, Gemini, Grok and other chat assistants**: paste `SKILL.md` into a custom GPT, a Gem, a
project or your custom instructions, or attach it to the chat with your document. Then ask it to
check the document against product myths.

## Example

From a real run on Bill Gates's 1995 "Internet Tidal Wave" memo to Microsoft's executive staff
(excerpt, word for word):

> Leans on 1 of 12 myths.
>
> **⚠ 06. More features means more value**
> "I want every product plan to try and go overboard on Internet features." (Next Steps)
>
> **Ask instead:** For each product group, which one or two missing Internet capabilities are
> losing customers or deals to Netscape, Sun or Lotus today? Which features on the list are for show?

## The myths

The current list, with the full evidence for each, is at
[productmyths.com](https://productmyths.com). This repo is rebuilt from the site whenever a myth is
added or changed; `SKILL.md` says how many myths it carries and when their sources were last checked.

## Corrections and suggestions

[Report a correction](https://github.com/brentlarue/product-myths/issues/new?template=report-a-correction.yml),
[suggest a myth](https://github.com/brentlarue/product-myths/issues/new?template=suggest-a-myth.yml),
or email [brent@productmyths.com](mailto:brent@productmyths.com).

## Licence

MIT. By [Brent LaRue](https://brentlarue.me).
