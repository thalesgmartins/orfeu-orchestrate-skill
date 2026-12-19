# Modelos e Tiers Disponíveis no Antigravity (`agy`)

**Conferido em 2026-12-18** via `agy models`. Se precisar confirmar mudanças no catálogo, execute `agy models`.

---

## 1. Tiers para `invoke_subagent` e `run_workflow`

Nas ferramentas internas de orquestração (`invoke_subagent(Model=...)` e `agent(model=...)` no
`run_workflow`), use **exclusivamente** os 4 valores aceitos pelo runtime:

| Tier (`Model`) | Quando usar | Scaffolding necessário no prompt |
|---|---|---|
| `"pro"` | Arquitetura, decisões ambíguas, debugging difícil, revisão crítica final | Mínimo — foque em objetivo, restrições e critério de pronto |
| `"flash"` | Implementação bem especificada, documentação técnica, escrita de testes, scripts | Moderado — escopo exato de arquivos, formato esperado e 1 exemplo se ajudar |
| `"flash_lite"` | Varreduras em lote, extração, formatação, checagens mecânicas de checklist | Alto — passo a passo fechado, formato rígido de saída; **nunca** confie autoavaliação crítica a este tier |
| `"inherit"` | Padrão quando o subagente deve manter o mesmo modelo da sessão principal | Conforme o modelo ativo da sessão |

---

## 2. Modelos de Sessão / CLI (`agy --model`) e `/swarm`

Lista real retornada por `agy models`. **Regra de preferência**: priorize sempre a família
**`gemini-helium-*`** (melhor relação qualidade, velocidade e economia) sobre `gemini-4-hydrogen-*`;
use `gemini-4-hydrogen-*` apenas como *fallback* em caso de cota ou indisponibilidade.

### Orquestradores (coordenação de sessões/times)
- `gemini-pro-orchestrator-neon` — Orchestrator (Neon)
- `gemini-pro-orchestrator` — Orchestrator (Carbon)

### Topo / Raciocínio Profundo (arquitetura, design, revisão crítica)
- `gemini-helium-high` / `gemini-helium-xhigh` *(preferencial)*
- `gemini-4-neon-high` / `gemini-4-neon-xhigh`
- `claude-opus-5-5-high` / `claude-opus-5-5-medium`
- *Fallback*: `gemini-4-hydrogen-high` / `gemini-4-hydrogen-xhigh`

### Intermediário (execução recorrente, código e docs bem especificados)
- `gemini-helium-medium` *(preferencial)*
- `gemini-4-neon-medium`
- `gemini-4-carbon-medium` / `gemini-4-carbon-high`
- `claude-sonnet-5-5-medium` / `claude-sonnet-5-5-high`
- *Fallback*: `gemini-4-hydrogen-medium`

### Econômico / Rápido (alto volume, tarefas fechadas e mecânicas)
- `gemini-helium-low` *(preferencial)*
- `gemini-4-carbon-low`
- `gemini-4-neon-low`
- `claude-sonnet-5-5-low`
- `claude-opus-5-5-low` *(quando precisar da família Opus com latência/esforço reduzido)*
- *Fallback*: `gemini-4-hydrogen-low`

---

## 3. Regra de Economia e Esforço (`--effort`)

- Em modelos com raciocínio nativo, controle a profundidade pelo nível do modelo (`low` / `medium` /
  `high` / `xhigh`) ou flag `--effort` (`none|low|medium|high|xhigh|max`), não escrevendo
  "pense passo a passo" no prompt.
- **Custo de topologia**: cada subagente ou agente em workflow recarrega contexto. Só abra vários
  agentes se o paralelismo (tempo economizado) ou a separação de papéis (qualidade/revisão)
  justificar o multiplicador.
- **Regra de escalada**: se um agente em `flash_lite` fugir do formato ou falhar em seguir
  restrições, suba aquele papel para `flash` (ou `pro` se envolver julgamento arquitetural).
