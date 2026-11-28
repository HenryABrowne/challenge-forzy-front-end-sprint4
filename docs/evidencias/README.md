# Evidências da Sprint 4

O enunciado aceita prints, diagramas ou trechos de código. Esta entrega utiliza as três formas de evidência e não depende de vídeo.

## Evidências visuais

- [01 — Cadastro técnico](01-cadastro-tecnico.svg): identifica o ativo e representa o ponto de partida.
- [02 — Dashboard de telemetria](02-dashboard-telemetria.svg): reúne indicadores e série temporal.
- [03 — Alertas e estados](03-alertas-estados.svg): mostra estado semântico, alerta e ação sugerida.
- [04 — Jornada final](04-jornada-final.svg): consolida monitorar → receber → agir.

## Evidência de código

O front-end utiliza navegação por seções e destaca a seção atualmente visível. O trecho abaixo está em [`../script.js`](../script.js):

```js
const links = [...document.querySelectorAll('.nav-link')];
const sections = links
  .map(link => document.querySelector(link.getAttribute('href')))
  .filter(Boolean);

const observer = new IntersectionObserver(entries => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      links.forEach(link => link.classList.toggle(
        'is-active',
        link.getAttribute('href') === `#${entry.target.id}`
      ));
    }
  });
});
```

Esse comportamento sustenta a experiência de documentação navegável e a rastreabilidade entre as seções da Sprint 4.

