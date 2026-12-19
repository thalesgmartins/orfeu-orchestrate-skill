# Travas Determinísticas, Validação e Execução Autônoma

## 1. Prosa vs. Hook (`.agents/hooks.json`)

Instruções em `GEMINI.md`, `AGENTS.md` ou `SKILL.md` são contexto — o modelo pode ocasionalmente
esquecê-las sob pressão de contexto longo. Regras mecânicas do tipo **"nunca rodar `git push`"**,
**"nunca editar `.env`"** ou **"sempre rodar linter após editar"** pertencem a hooks em
`.agents/hooks.json`:

```json
{
  "block-push": {
    "PreToolUse": [
      {
        "matcher": "run_command",
        "hooks": [
          {
            "type": "command",
            "command": "./scripts/check-no-push.sh",
            "timeout": 5
          }
        ]
      }
    ]
  }
}
```

- Eventos principais: `PreToolUse` (bloqueio preventivo), `PostToolUse` (lint/diagnóstico), `PreInvocation`.
- Custo de contexto: **zero tokens** (roda fora do modelo).

---

## 2. Validação Binária (Checklist do Revisor)

Todo critério de aceite deve permitir resposta binária (**APROVADO / REPROVADO**) por um terceiro
ou por um subagente revisor que não viu o raciocínio do implementador:

1. **Existência e completude**: todos os arquivos pedidos existem no disco e não contêm placeholders
   (`TODO`, `[preencher]`, etc.).
2. **Alinhamento código × documentação**: caminhos, símbolos e números citados em docs batem com o
   código real.
3. **Gate técnico**: comandos reais do projeto (ex.: `pytest`, `ruff`, `mypy`, `npm test`, build)
   retornam exit code `0` após a última edição.
4. **Higiene de segurança**: nenhuma credencial hardcoded, nenhum segredo exposto e nenhuma mudança
   não solicitada em arquivos críticos (`.env`, auth, CI, migrations).

---

## 3. Execução Sem Supervisão (`agy -p` / Agendamento)

Só recomende ou configure execução sem humano acompanhando se a tarefa passar nos **3 filtros**:
1. **Verificável**: um teste, script ou checagem objetiva diz se deu certo.
2. **Reversível**: o trabalho fica em branch/worktree própria; nada toca produção nem dá `git push`.
3. **Escopo fechado**: entrada, saída e limite cabem em uma frase clara.

Se falhar em qualquer filtro, mantenha em **modo interativo** e explique por quê.

### Flags úteis do `agy` para rodadas autônomas
```bash
agy -p "<tarefa ou caminho do arquivo de tarefa>" \
  --model gemini-helium-medium \
  --effort high \
  --mode auto \
  --sandbox \
  --print-timeout 20m \
  --output-format json > logs/run.json
```

- Use `schedule` (cron/timer na sessão), `maestri-routines` ou `cron` do sistema para disparar.
- Rode **sempre 1 piloto supervisionado** antes de agendar recorrência.
- Acompanhe o consumo com `agy usage`.
