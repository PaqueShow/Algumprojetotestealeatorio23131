# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Single-file static HTML site — `ghdrol.html`. No build step, no dependencies, no package manager.

## Development

Open `ghdrol.html` directly in a browser. No server required.

## Architecture

All HTML, CSS, and JavaScript live in `ghdrol.html`. The file is self-contained:
- Inline `<style>` block for all styling
- Inline `<script>` block at the bottom for interactivity
- GSAP 3.12.5 via CDN (gsap.min.js + ScrollTrigger.min.js) — uso restrito, ver regras abaixo
- Google Fonts: Inter (400–900) + Bebas Neue + Barlow Condensed via `<link>` no `<head>`

---

## Regras de Animação — CSS + GSAP

### Divisão de responsabilidades (OBRIGATÓRIO)

| Camada | Responsável por |
|--------|----------------|
| **CSS** | Estado inicial (opacity/transform), estado final `.in`, transition, hover, layout |
| **IntersectionObserver** | Toggle de classe `.in` nos elementos ao entrar na viewport |
| **GSAP** | Apenas counter animado (números) e parallax com `scrub` |

**Nunca usar GSAP para o que CSS + IntersectionObserver resolvem.**

### Padrão de scroll reveal (CSS + IO)

```css
/* estado inicial no CSS */
.elemento {
  opacity: 0;
  transform: translateY(20px);
  transition: opacity .65s var(--E2), transform .65s var(--E2);
}
/* estado visível — classe adicionada pelo IO */
.elemento.in { opacity: 1; transform: translateY(0); }
```

```js
const io = new IntersectionObserver((entries) => {
  entries.forEach(e => {
    if (e.isIntersecting) { e.target.classList.add('in'); io.unobserve(e.target); }
  });
}, { threshold: 0.08 });

document.querySelectorAll('.elemento').forEach(el => io.observe(el));
```

### Padrão de máscara de título (slide-up por linha)

```css
.linha  { display: block; overflow: hidden; padding-top: 4px; padding-bottom: 2px; }
.palavra { display: inline-block; transform: translateY(110%); transition: transform .85s var(--E); }
.palavra.in { transform: translateY(0); }
```

O `overflow: hidden` vai na **linha** (`.h1-line`, `.mh-line`, `.hw-line`), não na palavra.

### GSAP — usos permitidos

1. **Counter animado** — números que contam de 0 até o valor
2. **Parallax com scrub** — `scrollTrigger: { scrub: X }` vinculado ao scroll, sem repeat

```js
gsap.registerPlugin(ScrollTrigger);
// counter
gsap.to({ v: 0 }, {
  v: target, duration: 1.5, ease: 'power2.out',
  onUpdate: function() { el.textContent = Math.round(this.targets()[0].v); }
});
// parallax
gsap.to(img, { y: -30, ease: 'none', scrollTrigger: { trigger: section, start: 'top bottom', end: 'bottom top', scrub: 1.5 } });
```

### GSAP — PROIBIDO

- `repeat: -1` (tweens infinitos) — causa jank contínuo
- `ScrollTrigger.batch()` para scroll reveals — usar IO + CSS
- `gsap.from()` em elemento que já tem `opacity:0` no CSS — conflito de estado
- `gsap.set()` + `gsap.to()` em elemento com `transform` CSS (ex: `translateY(-50%)`) sem remover o CSS antes
- Animar `boxShadow` em loop infinito
- GSAP controlando `transform` e CSS também definindo `transform` no mesmo elemento

### Produto hero — centramento vertical

O `translateY(-50%)` de centramento fica no CSS. GSAP **não** anima `y` nem `yPercent` neste elemento.  
A entrada é via CSS: `opacity: 0` + `transform: translateY(-50%) scale(.92)` → `.in` → `opacity: 1; transform: translateY(-50%) scale(1)`.

### Delays de stagger

Usar `transition-delay` via CSS ou atributo `style` inline no HTML. Nunca via GSAP `stagger` nos scroll reveals.

```css
/* nth-child — só funciona se os elementos são filhos diretos do mesmo pai */
.bc:nth-child(2) { transition-delay: .07s; }
```

```html
<!-- inline para casos onde nth-child não é confiável -->
<div class="step" style="transition-delay: .1s">
```

---

## Erros conhecidos e como evitar

### CSS + GSAP no mesmo `transform` = elemento sumido ou bugado
Se o CSS define `transform: translateY(X)` e o GSAP anima `y` ou `yPercent`, o GSAP sobrescreve o transform CSS inteiro. O elemento vai para posição errada.  
**Fix:** remover o `transform` do CSS e deixar só o GSAP, OU usar só CSS sem GSAP no elemento.

### `gsap.from()` com elemento que já tem `opacity: 0` no CSS
O GSAP lê o estado atual (opacity: 0) como ponto de partida E ponto de chegada — elemento nunca aparece.  
**Fix:** usar `gsap.set()` + `gsap.to()`, ou deixar o CSS com opacity visível e usar só `gsap.from()`.

### CSS `transition` + GSAP animando a mesma propriedade
A `transition` CSS briga com o tween GSAP. Um sobrescreve o outro dependendo do timing.  
**Fix:** se GSAP anima a propriedade, remover a `transition` CSS correspondente.

### `ScrollTrigger.batch()` em muitos elementos = lag
Registra um listener de scroll por grupo. Com muitos elementos simultâneos, o main thread trava.  
**Fix:** usar IntersectionObserver + classe CSS `.in`.

### Tweens `repeat: -1` múltiplos simultâneos = jank
Cada tween infinito roda no RAF loop do GSAP. Três ou mais simultâneos causam queda de FPS.  
**Fix:** substituir por CSS `animation` ou CSS `transition` em `:hover`.

### `transition-delay` inline vs `.in` de IO
O IO adiciona `.in` mas o `transition-delay` inline já está no CSS. Funciona corretamente — o delay só ativa quando `.in` é adicionado, não no estado inicial.

---

## Variáveis CSS globais

```css
:root {
  --g: #c9a227;    /* dourado principal */
  --gh: #e8bc3a;   /* dourado hover */
  --ink: #111111;  /* preto do site */
  --bg: #f7f3ec;   /* creme */
  --bg2: #fffdf9;  /* creme claro */
  --E:  cubic-bezier(.19,1,.22,1);   /* easing expo */
  --E2: cubic-bezier(.16,1,.3,1);    /* easing suave */
}
```

## gstack

Gstack instalado em `~/.claude/skills/gstack`.

**Navegação web:** usar `/browse` para toda navegação. NUNCA usar ferramentas `mcp__claude-in-chrome__*`.

**Skills disponíveis:**
- `/office-hours` — sessão de Q&A com o time
- `/plan-ceo-review` — revisão de plano pelo CEO
- `/plan-eng-review` — revisão de plano pela eng
- `/plan-design-review` — revisão de plano pelo design
- `/design-consultation` — consulta de design
- `/design-shotgun` — ideação rápida de design
- `/design-html` — gerar HTML a partir de design
- `/review` — revisão de código
- `/ship` — processo de ship completo
- `/land-and-deploy` — land e deploy
- `/canary` — deploy canary
- `/benchmark` — benchmark de performance
- `/browse` — navegação web (usar sempre este)
- `/connect-chrome` — conectar ao Chrome
- `/qa` — QA completo
- `/qa-only` — só QA
- `/design-review` — revisão de design
- `/setup-browser-cookies` — configurar cookies do browser
- `/setup-deploy` — configurar deploy
- `/setup-gbrain` — configurar gbrain
- `/retro` — retrospectiva
- `/investigate` — investigar problema
- `/document-release` — documentar release
- `/codex` — codex
- `/cso` — CSO review
- `/autoplan` — planejamento automático
- `/plan-devex-review` — revisão de devex
- `/devex-review` — devex review
- `/careful` — modo cuidadoso
- `/freeze` — congelar mudanças
- `/guard` — guardar estado
- `/unfreeze` — descongelar
- `/gstack-upgrade` — atualizar gstack
- `/learn` — aprender com o contexto
