# orfeu-orchestrate-skill

Skill orquestradora nativa para o **Google Antigravity (`agy`)**, unindo a fluidez prática de
orquestração de times do **Maestri** com o rigor técnico de arquitetura, calibração de modelos e
validação binária.

## O que ela faz
- Recebe uma demanda complexa ou lista de pendências e escolhe o motor nativo mais leve
  (execução direta, `invoke_subagent` em paralelo, `run_workflow` em Python, `maestri-manager` ou `agy -p`).
- Distribui papéis entre os tiers reais do Antigravity (`pro`, `flash`, `flash_lite`, `inherit`) e
  documenta o catálogo vigente de `agy models`.
- Isola edições paralelas quando necessário (`Workspace: "share"` / `"branch"`), executa revisão
  independente com critérios binários e entrega um resumo direto sem burocracia.

## Estrutura
- `SKILL.md` — Fluxo principal em 4 passos (Triagem → Briefing & Disparo → Revisão Independente → Entrega Limpa).
- `references/modelos-e-tiers.md` — Modelos disponíveis no `agy` (`agy models`) e matriz de calibração por papel.
- `references/padroes-orquestracao.md` — Quando usar cada motor nativo, isolamento e template de briefing.
- `references/travas-e-autonomia.md` — Hooks determinísticos (`.agents/hooks.json`), validação binária e execução autônoma via `agy -p`.

## Instalação no Antigravity
Clone o repositório e crie um symlink para `~/.agents/skills/orfeu-orchestrate-skill`:

```bash
git clone https://github.com/thalesgmartins/orfeu-orchestrate-skill.git
cd orfeu-orchestrate-skill
ln -sfn "$(pwd)" ~/.agents/skills/orfeu-orchestrate-skill
```

## Exemplo de uso
> *"Use a skill `orfeu-orchestrate-skill` para resolver esta lista de pendências do projeto em paralelo e validar tudo com testes no final: [cole a lista]"*
