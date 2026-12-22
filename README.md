🌐 [English](README.md) | [Español](README.es.md) | [Français](README.fr.md) | [Italiano](README.it.md) | [Português](README.pt.md) | [Deutsch](README.de.md)

# Prompt Translator

A Claude Code skill that turns how you actually talk (rambling voice dictation, stutters, "the thingy") into the precise words a senior engineer, designer, product manager or marketer would use, then builds from that. It works for software, design, product, business and marketing requests.

## Why

I'm not a native English speaker: I stutter a lot when I dictate, and I don't always have the exact word. This skill fills that gap.

Talking to an AI by voice is the fastest way to give it rich context, but dictation comes out messy, and vague words get average results. "My button feels slow" gets a guess; "use optimistic UI to cut the perceived latency" gets a real product. "People keep leaving" gets a pep talk; "cut monthly churn" gets a plan. You shouldn't have to memorise a dictionary of jargon to get the second one.

## How it works

1. **Reads your glossary** (`docs/GLOSSARY.md`) of words you've used before.
2. **Cleans the dictation**: drops stutters, fixes misheard words, and keeps your mid-sentence changes of mind (the later version wins).
3. **Rewrites** the request as a one-line spec in precise terms, adding nothing you didn't ask for.
4. **Teaches** up to 5 new terms, one line each.
5. **Builds** at once, or asks one question if a guess would change the result.
6. **Grows the glossary** with each new phrase, so it learns how you talk.

## Real examples (dictated with a voice-to-text app)

**Design: spacing**
> **Heard:** "leave a little bit more margin between the mini map and the bottom bar because currently it's stuck to the bar … as in it it should have the same margin to the bar than to the side"
>
> **Means:** Give the minimap the same **inset** from the bottom bar as from the screen edge, using one **spacing token**.
> - **inset**: the gap between a panel and the edge of its container
> - **spacing token**: one named margin value reused everywhere, so gaps stay consistent
>
> **Building:** one margin value, applied to both sides of the minimap.

**Product: disabled states**
> **Heard:** "I need you to analyse all of the … icons because I see that some have the lock and some have the forbidden forbidden should be when you don't have the resources to build it. Lock is when you haven't you don't have the the level"
>
> **Means:** Audit every item's **disabled state**: **locked** when a requirement (level) isn't met, **unaffordable** when resources are short.
> - **disabled state**: a control that is shown but can't be used right now
> - **locked vs unaffordable**: two different reasons, so two different icons
>
> **Building:** an audit of every icon against the two rules, then the fixes.

**Web: cookie consent**
> **Heard:** "we need to have the same implementation in meta pixel as we have in Google Analytics. So if they don't accept cookies. we don't trigger if if they do not consent, if they decline, no meta events are sent, right?"
>
> **Means:** Put the **Meta Pixel** behind the same **opt-in consent gate** as Google Analytics: no Meta events until the visitor accepts.
> - **Meta Pixel**: Meta's tracking script for ads and conversions
> - **opt-in consent gate**: a tag fires only after the visitor says yes to cookies
>
> **Building:** the pixel wired to the consent banner, plus a test that a decline sends nothing.

**Business: support offers**
> **Heard:** "my final draft as you can see was the do-it-yourself first, do done for you second. Please save this as a policy … we basically want to offer both solutions both both ways in the drafts."
>
> **Means:** Save a reply policy: offer the **self-serve** fix first and the **done-for-you** service second, in every draft where both apply.
> - **self-serve**: the customer fixes it with your instructions
> - **done-for-you**: your team does it for them
>
> **Building:** the policy, saved where future drafts read it.

**Hardware: flight controller**
> **Heard:** "How do I check it on battery? I think it might be because it's turned around. I have to I have to turn the pixel upwards and unstick it or is it unhealthy as it as in it's received a crash? … Maybe maybe that's it."
>
> **Means:** Is the **Pixhawk** (misheard as "pixel") mounted the wrong way round (**board orientation**), or was a sensor damaged in the crash? How do I check on battery power?
> - **board orientation**: the setting that tells the flight controller how it is mounted
> - **pre-arm checks**: the self-test that reports failing sensors
>
> **Question:** do you have a ground-station link (telemetry radio) to read the checks without USB?

## Install

```bash
git clone https://github.com/entpnomad/prompt-translator.git ~/.claude/skills/prompt-translator
```

Or for a specific project:

```bash
git clone https://github.com/entpnomad/prompt-translator.git .claude/skills/prompt-translator
```

To run it on every vague request without typing the command, add one line to your `CLAUDE.md` (or `AGENTS.md`):

```
Vague or dictated request → translate it first with the prompt-translator skill (reads docs/GLOSSARY.md), then build.
```

## Use

```
/prompt-translator the the login thing is kind of slow and and janky on phones
```

Or just talk; with the `CLAUDE.md` line it runs by itself. Start a glossary from [`examples/GLOSSARY.md`](examples/GLOSSARY.md).

## License

MIT
