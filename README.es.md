🌐 [English](README.md) | [Español](README.es.md) | [Français](README.fr.md) | [Italiano](README.it.md) | [Português](README.pt.md) | [Deutsch](README.de.md)

# Prompt Translator

Un skill de Claude Code que convierte tu forma real de hablar (dictado por voz desordenado, tartamudeos, "la cosa esa") en las palabras precisas que usaría un ingeniero, diseñador, product manager o especialista en marketing senior, y construye a partir de eso. Sirve para peticiones de software, diseño, producto, negocio y marketing.

## Por qué

No soy hablante nativo de inglés: tartamudeo mucho al dictar y no siempre tengo la palabra exacta. Este skill cubre ese hueco.

Hablarle a una IA por voz es la forma más rápida de darle un contexto rico, pero el dictado sale desordenado y las palabras vagas dan resultados mediocres. "Mi botón va lento" produce una suposición; "usa optimistic UI para reducir la latencia percibida" produce un producto de verdad. "La gente se va" produce ánimos; "reduce el churn mensual" produce un plan. No deberías tener que memorizar un diccionario de jerga para conseguir lo segundo.

## Cómo funciona

1. **Lee tu glosario** (`docs/GLOSSARY.md`) con las palabras que ya has usado.
2. **Limpia el dictado**: quita tartamudeos, corrige palabras mal transcritas y respeta tus cambios de idea a mitad de frase (gana la última versión).
3. **Reescribe** la petición como una especificación de una línea en términos precisos, sin añadir nada que no hayas pedido.
4. **Enseña** hasta 5 términos nuevos, una línea cada uno.
5. **Construye** enseguida, o hace una sola pregunta si una suposición cambiaría el resultado.
6. **Amplía el glosario** con cada frase nueva, así aprende cómo hablas.

## Ejemplos reales (dictados con una app de voz a texto)

*Los ejemplos se dejan en inglés, tal como se dictaron.*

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

## Instalación

```bash
git clone https://github.com/entpnomad/prompt-translator.git ~/.claude/skills/prompt-translator
```

O para un proyecto concreto:

```bash
git clone https://github.com/entpnomad/prompt-translator.git .claude/skills/prompt-translator
```

Para usarlo en cada petición vaga sin escribir el comando, añade una línea a tu `CLAUDE.md` (o `AGENTS.md`):

```
Vague or dictated request → translate it first with the prompt-translator skill (reads docs/GLOSSARY.md), then build.
```

## Uso

```
/prompt-translator the the login thing is kind of slow and and janky on phones
```

O simplemente habla; con la línea en `CLAUDE.md` se ejecuta solo. Empieza un glosario a partir de [`examples/GLOSSARY.md`](examples/GLOSSARY.md).

## Licencia

MIT
