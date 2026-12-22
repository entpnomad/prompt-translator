🌐 [English](README.md) | [Español](README.es.md) | [Français](README.fr.md) | [Italiano](README.it.md) | [Português](README.pt.md) | [Deutsch](README.de.md)

# Prompt Translator

Uno skill di Claude Code che trasforma il tuo modo reale di parlare (dettatura vocale disordinata, balbettii, "quel coso") nelle parole precise che userebbe un ingegnere, un designer, un product manager o un marketer esperto, e costruisce a partire da quelle. Funziona per richieste di software, design, prodotto, business e marketing.

## Perché

Non sono madrelingua inglese: balbetto molto quando detto e non ho sempre la parola esatta. Questo skill colma quel vuoto.

Parlare a un'IA a voce è il modo più veloce per darle un contesto ricco, ma la dettatura esce disordinata e le parole vaghe danno risultati mediocri. "Il mio pulsante è lento" produce un'ipotesi; "usa una optimistic UI per ridurre la latenza percepita" produce un prodotto vero. "La gente se ne va" produce incoraggiamenti; "riduci il churn mensile" produce un piano. Non dovresti essere costretto a imparare un dizionario di gergo per ottenere il secondo.

## Come funziona

1. **Legge il tuo glossario** (`docs/GLOSSARY.md`) con le parole che hai già usato.
2. **Pulisce la dettatura**: toglie i balbettii, corregge le parole trascritte male e rispetta i ripensamenti a metà frase (vince l'ultima versione).
3. **Riscrive** la richiesta come una specifica di una riga in termini precisi, senza aggiungere nulla che tu non abbia chiesto.
4. **Insegna** fino a 5 termini nuovi, una riga ciascuno.
5. **Costruisce** subito, o fa una sola domanda se un'ipotesi cambierebbe il risultato.
6. **Arricchisce il glossario** a ogni nuova espressione, così impara come parli.

## Esempi reali (dettati con un'app di trascrizione vocale)

*Gli esempi restano in inglese, così come sono stati dettati.*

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

## Installazione

```bash
git clone https://github.com/entpnomad/prompt-translator.git ~/.claude/skills/prompt-translator
```

Oppure per un progetto specifico:

```bash
git clone https://github.com/entpnomad/prompt-translator.git .claude/skills/prompt-translator
```

Per applicarlo a ogni richiesta vaga senza digitare il comando, aggiungi una riga al tuo `CLAUDE.md` (o `AGENTS.md`):

```
Vague or dictated request → translate it first with the prompt-translator skill (reads docs/GLOSSARY.md), then build.
```

## Uso

```
/prompt-translator the the login thing is kind of slow and and janky on phones
```

Oppure parla e basta; con la riga in `CLAUDE.md` parte da solo. Inizia un glossario da [`examples/GLOSSARY.md`](examples/GLOSSARY.md).

## Licenza

MIT
