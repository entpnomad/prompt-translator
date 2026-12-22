🌐 [English](README.md) | [Español](README.es.md) | [Français](README.fr.md) | [Italiano](README.it.md) | [Português](README.pt.md) | [Deutsch](README.de.md)

# Prompt Translator

Un skill Claude Code qui transforme ta façon réelle de parler (dictée vocale décousue, bégaiements, « le truc ») en mots précis qu'utiliserait un ingénieur, un designer, un product manager ou un marketeur expérimenté, puis construit à partir de là. Il marche pour les demandes de logiciel, design, produit, business et marketing.

## Pourquoi

Je ne suis pas anglophone de naissance : je bégaie beaucoup quand je dicte, et je n'ai pas toujours le mot exact. Ce skill comble ce manque.

Parler à une IA de vive voix est le moyen le plus rapide de lui donner un contexte riche, mais la dictée sort en désordre et les mots vagues donnent des résultats moyens. « Mon bouton est lent » donne une supposition ; « utilise une optimistic UI pour réduire la latence perçue » donne un vrai produit. « Les gens partent » donne des encouragements ; « réduis le churn mensuel » donne un plan. Tu ne devrais pas avoir à apprendre un dictionnaire de jargon pour obtenir le second.

## Comment ça marche

1. **Lit ton glossaire** (`docs/GLOSSARY.md`) des mots que tu as déjà utilisés.
2. **Nettoie la dictée** : supprime les bégaiements, corrige les mots mal transcrits et garde tes changements d'avis en cours de phrase (la dernière version gagne).
3. **Réécrit** la demande en une spécification d'une ligne aux termes précis, sans rien ajouter que tu n'aies demandé.
4. **Enseigne** jusqu'à 5 nouveaux termes, une ligne chacun.
5. **Construit** tout de suite, ou pose une seule question si une supposition changerait le résultat.
6. **Enrichit le glossaire** à chaque nouvelle expression, pour apprendre ta façon de parler.

## Exemples réels (dictés avec une app de reconnaissance vocale)

*Les exemples restent en anglais, tels qu'ils ont été dictés.*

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

Ou pour un projet précis :

```bash
git clone https://github.com/entpnomad/prompt-translator.git .claude/skills/prompt-translator
```

Pour l'appliquer à chaque demande vague sans taper la commande, ajoute une ligne à ton `CLAUDE.md` (ou `AGENTS.md`) :

```
Vague or dictated request → translate it first with the prompt-translator skill (reads docs/GLOSSARY.md), then build.
```

## Utilisation

```
/prompt-translator the the login thing is kind of slow and and janky on phones
```

Ou parle, tout simplement ; avec la ligne dans `CLAUDE.md`, il se lance tout seul. Commence un glossaire à partir de [`examples/GLOSSARY.md`](examples/GLOSSARY.md).

## Licence

MIT
