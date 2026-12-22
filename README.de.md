🌐 [English](README.md) | [Español](README.es.md) | [Français](README.fr.md) | [Italiano](README.it.md) | [Português](README.pt.md) | [Deutsch](README.de.md)

# Prompt Translator

Ein Claude-Code-Skill, der deine echte Sprechweise (wirres Diktat, Stottern, „das Ding da“) in die präzisen Begriffe übersetzt, die ein erfahrener Ingenieur, Designer, Produktmanager oder Marketer verwenden würde, und dann damit baut. Er funktioniert für Anfragen zu Software, Design, Produkt, Business und Marketing.

## Warum

Ich bin kein englischer Muttersprachler: Beim Diktieren stottere ich viel, und mir fehlt oft das genaue Wort. Dieser Skill schließt diese Lücke.

Per Stimme mit einer KI zu sprechen ist der schnellste Weg, ihr reichen Kontext zu geben, aber Diktat kommt unordentlich an, und vage Worte liefern mittelmäßige Ergebnisse. „Mein Button ist langsam“ ergibt eine Vermutung; „nutze Optimistic UI, um die wahrgenommene Latenz zu senken“ ergibt ein echtes Produkt. „Die Leute springen ab“ ergibt Aufmunterung; „senke den monatlichen Churn“ ergibt einen Plan. Dafür solltest du kein Jargon-Wörterbuch auswendig lernen müssen.

## So funktioniert es

1. **Liest dein Glossar** (`docs/GLOSSARY.md`) mit Wörtern, die du schon benutzt hast.
2. **Bereinigt das Diktat**: entfernt Stottern, korrigiert falsch erkannte Wörter und behält Meinungsänderungen mitten im Satz (die letzte Version gilt).
3. **Formuliert** die Anfrage als einzeilige Spezifikation in präzisen Begriffen, ohne etwas hinzuzufügen, das du nicht verlangt hast.
4. **Erklärt** bis zu 5 neue Begriffe, je eine Zeile.
5. **Baut** sofort, oder stellt eine einzige Frage, wenn eine Vermutung das Ergebnis ändern würde.
6. **Erweitert das Glossar** mit jeder neuen Formulierung und lernt so, wie du sprichst.

## Echte Beispiele (mit einer Sprache-zu-Text-App diktiert)

*Die Beispiele bleiben auf Englisch, so wie sie diktiert wurden.*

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

## Installation

```bash
git clone https://github.com/entpnomad/prompt-translator.git ~/.claude/skills/prompt-translator
```

Oder für ein bestimmtes Projekt:

```bash
git clone https://github.com/entpnomad/prompt-translator.git .claude/skills/prompt-translator
```

Damit er bei jeder vagen Anfrage ohne Befehl läuft, füge eine Zeile in deine `CLAUDE.md` (oder `AGENTS.md`) ein:

```
Vague or dictated request → translate it first with the prompt-translator skill (reads docs/GLOSSARY.md), then build.
```

## Verwendung

```
/prompt-translator the the login thing is kind of slow and and janky on phones
```

Oder sprich einfach; mit der Zeile in der `CLAUDE.md` läuft er von selbst. Starte ein Glossar mit [`examples/GLOSSARY.md`](examples/GLOSSARY.md).

## Lizenz

MIT
