🌐 [English](README.md) | [Español](README.es.md) | [Français](README.fr.md) | [Italiano](README.it.md) | [Português](README.pt.md) | [Deutsch](README.de.md)

# Prompt Translator

Um skill do Claude Code que transforma o seu jeito real de falar (ditado por voz bagunçado, gaguejos, "aquela coisa") nas palavras precisas que um engenheiro, designer, product manager ou profissional de marketing sênior usaria, e constrói a partir disso. Serve para pedidos de software, design, produto, negócios e marketing.

## Por quê

Não sou falante nativo de inglês: gaguejo muito quando dito e nem sempre tenho a palavra exata. Este skill preenche essa lacuna.

Falar com uma IA por voz é o jeito mais rápido de dar um contexto rico, mas o ditado sai bagunçado e palavras vagas dão resultados medianos. "Meu botão está lento" gera um palpite; "use optimistic UI para reduzir a latência percebida" gera um produto de verdade. "As pessoas estão indo embora" gera incentivo; "reduza o churn mensal" gera um plano. Você não deveria precisar decorar um dicionário de jargão para conseguir o segundo.

## Como funciona

1. **Lê o seu glossário** (`docs/GLOSSARY.md`) com as palavras que você já usou.
2. **Limpa o ditado**: tira gaguejos, corrige palavras mal transcritas e mantém suas mudanças de ideia no meio da frase (vale a última versão).
3. **Reescreve** o pedido como uma especificação de uma linha em termos precisos, sem acrescentar nada que você não pediu.
4. **Ensina** até 5 termos novos, uma linha cada.
5. **Constrói** na hora, ou faz uma única pergunta se um palpite mudaria o resultado.
6. **Amplia o glossário** a cada frase nova, para aprender como você fala.

## Exemplos reais (ditados com um app de voz para texto)

*Os exemplos ficam em inglês, como foram ditados.*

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

## Instalação

```bash
git clone https://github.com/entpnomad/prompt-translator.git ~/.claude/skills/prompt-translator
```

Ou para um projeto específico:

```bash
git clone https://github.com/entpnomad/prompt-translator.git .claude/skills/prompt-translator
```

Para usar em todo pedido vago sem digitar o comando, adicione uma linha ao seu `CLAUDE.md` (ou `AGENTS.md`):

```
Vague or dictated request → translate it first with the prompt-translator skill (reads docs/GLOSSARY.md), then build.
```

## Uso

```
/prompt-translator the the login thing is kind of slow and and janky on phones
```

Ou simplesmente fale; com a linha no `CLAUDE.md` ele roda sozinho. Comece um glossário a partir de [`examples/GLOSSARY.md`](examples/GLOSSARY.md).

## Licença

MIT
