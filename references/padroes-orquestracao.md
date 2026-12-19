# Padrões de Orquestração no Antigravity (`agy`)

## 1. Matriz de Decisão do Motor

| Cenário | Ferramenta / Motor | Por quê |
|---|---|---|
| 1 tarefa simples ou edição pequena | Execução direta | Zero overhead de spawn e contexto duplicado |
| Pesquisa ampla no repo sem editar nada | `invoke_subagent(TypeName="research", ...)` | Read-only, não polui o contexto principal |
| 2 a 4 frentes paralelas com papéis distintos | `define_subagent` + `invoke_subagent` | Controle fino de `Role`, `Model` e `Workspace`, notificação reativa |
| 5+ itens em fan-out ou pipeline em estágios com saída JSON validada | `run_workflow` (Python) | Orquestração em código com `phase()`, `parallel()`, `pipeline()` e `schema` obrigatório |
| Sessão no canvas do Maestri com terminais visíveis | `maestri-manager` + `maestri` | `maestri list` → `maestri recruit` → `maestri ask --batch` / floors isolados |
| Usuário invocou `/swarm` explicitamente | `swarm` | Quadro compartilhado entre workers (nunca iniciar sem `/swarm` explícito) |

---

## 2. Regras de Isolamento (estilo *Floor* do Maestri)

- **`Workspace: "inherit"`**: use para leitores (`research`), revisores, ou quando dois agentes
  editam **arquivos completamente diferentes** (ex.: um só toca `docs/` e outro só toca `tests/`).
- **`Workspace: "share"` ou `"branch"`**: use quando vários agentes editam código compartilhado ou
  rodam builds/testes ao mesmo tempo.
- **Atenção no `run_workflow`**: workspaces `"branch"` e `"share"` em workflows Python são efêmeros
  e removidos ao final da execução — instrua o agente a retornar o patch/resumo via `finish` ou
  fazer commit na branch antes de encerrar.
- **Land seguro**: ao finalizar trabalho em branch/worktree isolada, apresente o diff/resumo ao
  usuário antes de integrar ou apagar.

---

## 3. Reuso de Subagentes

Antes de criar um novo subagente:
1. Chame `manage_subagents(Action="list")` para ver se já existe um agente ativo para aquele papel.
2. Se existir e estiver ocioso/pronto, continue a conversa nele com `send_message(Recipient=<id>, Message=...)`.
3. Ao concluir todas as frentes, encerre subagentes que não serão mais necessários (só depois de
   integrar edições de workspaces isolados).

---

## 4. Template de Briefing para Subagente

```text
Papel: <Role curto e claro>
Objetivo: <1-2 frases objetivas>

Escopo de arquivos:
- Pode editar: <lista exata ou diretório>
- Não tocar: <arquivos fora do escopo, .env, produção>

Critério de pronto (binário):
- <ex.: ruff e pytest passam com exit code 0>
- <ex.: arquivo X criado com todas as seções sem placeholders>

Retorno obrigatório:
- STATUS: CONCLUÍDO | BLOQUEADO | PARCIAL
- Arquivos alterados/criados
- Evidência dos comandos rodados (exit code e resumo literal)
- O que falta (se BLOQUEADO ou PARCIAL)
```
