# Challenge Forzy — Documentação final das Sprints de Front End

## Autoria

- Disciplina: Front End & Mobile Development
- Projeto: Sprints de Front End do Challenge Forzy
- Grupo:
  - Davi Gravina — RM 565619
  - Henry Andrade Browne — RM 562089
  - Luis Filipe Chaves — RM 564706
  - Luiz Felipe dos Santos Tragi — RM 565009
  - Marcelo Roberto Maso Junior — RM 562163

## Repositório

https://github.com/HenryABrowne/challenge-forzy-front-end-sprint4

## Introdução

Nas Sprints 1 a 3 de Front End, o grupo construiu incrementalmente a interface da Forzy: cadastro técnico do ativo, dashboards operacionais com telemetria e séries temporais, e painel de alertas e estados com apoio à decisão. A Sprint 4 não adiciona novas funcionalidades; ela consolida a evolução do front-end e registra os limites que ainda precisam de validação.

A solução de front-end atende ao problema do Challenge Forzy ao conectar o acompanhamento do ativo à decisão do operador. Em vez de apresentar apenas um valor ou um alerta isolado, a interface organiza contexto, estado e próxima ação em uma mesma jornada.

## Evolução desde a Sprint 3

### Ponto de partida

Na Sprint 3 de Front End, a solução já apresentava três blocos centrais: cadastro técnico do ativo, dashboard operacional com telemetria e séries temporais, e painel de alertas/estados para apoio à decisão.

### Consolidação final

| Área | Sprint 3 | Sprint 4 / apresentação final |
|---|---|---|
| Funcionalidade | Cadastro, dashboards, telemetria e alertas disponíveis | Jornada explícita: monitorar → receber → agir → registrar |
| Interface | Dados distribuídos entre painéis | Estados semânticos, hierarquia visual e contexto do ativo preservado |
| Arquitetura | Interface concentrada na demonstração | Componentes e estados organizados para futura integração |
| Qualidade | Funcionamento demonstrável | Pendências, riscos, evidências e próximos passos priorizados |
| Rastreabilidade | Estado visual do alerta | Proposta de decisão registrada com ativo, horário e `trace_id` |

### Evidências da evolução

1. [Cadastro técnico do ativo](evidencias/01-cadastro-tecnico.svg) — ponto de partida.
2. [Dashboard de telemetria](evidencias/02-dashboard-telemetria.svg) — indicadores e série temporal.
3. [Alertas e estados](evidencias/03-alertas-estados.svg) — apoio à decisão na Sprint 3.
4. [Jornada consolidada](evidencias/04-jornada-final.svg) — evolução final da Sprint 4.
5. Código do front-end em [`front-end/`](../front-end/) e commits do repositório.

A entrega utiliza diagramas visuais e trecho de código como evidências, conforme permitido pelo enunciado. O vídeo não é necessário para esta versão.

### Trechos de código como evidência

O trecho abaixo, em [`script.js`](script.js), mostra como a documentação destaca no menu a seção que está visível. Isso comprova a navegação por seções e a preocupação com a experiência do usuário:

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

O arquivo [`styles.css`](styles.css) também evidencia a organização visual por tokens de cor, incluindo a cor semântica usada para representar estados normais, atenção e criticidade:

```css
:root {
  --green: #1f9a62;
  --amber: #d79335;
  --red: #da5c58;
}
```

Esses trechos são partes reais do front-end entregue, e não pseudocódigo.

## Diferenciais e resultados

### Diferenciais técnicos

- Componentização de cards de ativo, indicadores, gráficos, alertas e registro de decisão.
- Desacoplamento progressivo: a interface pode trocar a origem mockada por API REST sem alterar a jornada visual.
- Cores semânticas acompanhadas de texto e ícone: verde para normal, âmbar para atenção e vermelho para crítico.
- Rastreabilidade representada na interface por ativo, horário, estado e identificador de contexto; a persistência do `trace_id` fica como melhoria de integração.
- Preparação para exibir contexto e feedback sem ocultar a origem do alerta.

### Jornada do usuário

1. O operador seleciona ou identifica um ativo.
2. Consulta os indicadores e a série temporal.
3. Recebe um alerta contextualizado quando uma condição exige atenção.
4. Consulta o estado e a ação sugerida.
5. Registra a decisão e deixa o histórico disponível para acompanhamento.

### Resultado para o Challenge Forzy

A solução reduz a distância entre o monitoramento e a ação operacional. O front-end transforma sinais técnicos em uma leitura orientada a contexto, permitindo que o usuário entenda qual ativo está envolvido, qual condição foi detectada e qual etapa deve ser executada.

## Pendências, justificativas e melhorias futuras

| Prioridade | Pendente | Justificativa | Próximo passo |
|---|---|---|---|
| P1 | Integração com API REST | Dependência de back-end e tempo de integração | Consumir ativos, telemetria, alertas e decisões via HTTP |
| P1 | Loading, retry e erros amigáveis | Escopo concentrado na demonstração | Skeleton, estados vazios, retry e mensagens por contexto |
| P2 | Autenticação e perfis | Decisão de escopo da sprint | API Key ou SSO com permissões por equipe |
| P2 | Observabilidade e testes | Complexidade incremental | `trace_id`, logs do front, testes de componentes e acessibilidade |
| P2 | Explicações contextuais no front-end | Funcionalidade fora do escopo desta sprint | Exibir contexto, fonte e feedback sem quebrar a jornada |

## Ir além: evolução do front-end

```text
Front-end Forzy  -- HTTPS/JSON -->  API REST  -->  Dados da aplicação
       |                               |
       +-- estado, acessibilidade     +-- trace_id, autenticação, logs
```

Endpoints sugeridos:

- `GET /assets/:id` — cadastro técnico do ativo.
- `GET /assets/:id/telemetry` — série temporal e indicadores.
- `GET /alerts?status=open` — alertas filtrados por estado.
- `POST /decisions` — registro da ação do operador.
Plano de migração:

1. Formalizar os tipos de dados do front-end.
2. Criar endpoints de leitura e substituir os mocks.
3. Adicionar estados de loading, erro e dados vazios.
4. Persistir decisões e incluir observabilidade.
5. Validar acessibilidade, testes e permissões.

## Conclusão

O front-end da Forzy encerra a Sprint 4 com a evolução documentada em relação à Sprint 3. O principal resultado é organizar a jornada completa do operador: identificar o ativo, acompanhar seus sinais, interpretar um alerta e registrar uma ação. As evidências visuais e o código desta pasta sustentam a comparação. Permanecem como próximos passos a integração com API, tratamento de erros, autenticação e testes de acessibilidade.

## Evidências e links

- Repositório: https://github.com/HenryABrowne/challenge-forzy-front-end-sprint4
- Evidências visuais e código: [`docs/evidencias/`](evidencias/)
- Código de navegação: [`script.js`](script.js)

