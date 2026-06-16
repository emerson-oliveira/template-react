---
description: Cria um commit em Conventional Commits a partir do que está staged
---

# git-commit

Cria um commit curto e focado seguindo `.claude/rules/conventional-commits.md`.

## Passos

1. **Veja o que mudou.** `git status` e `git diff --cached` (ou `git diff` se nada estiver staged). Entenda o que mudou e por quê.
2. **Confira o staging.** Se nada estiver staged, mostre os arquivos modificados e confirme com o usuário o que entra. Não rode `git add -A` cegamente.
3. **Uma intenção por commit.** Se o diff mistura coisas distintas (ex: refactor + feature), proponha separar em commits.
4. **Escreva a mensagem** no formato `tipo(escopo): descrição` — imperativo, minúscula, sem ponto final. Corpo só se o porquê não for óbvio.
5. **Commite.** Mostre a mensagem final antes. Não adicione menção a ferramenta de IA na mensagem, salvo se o usuário pedir.
6. **Confirme** com `git log --oneline -1`.

Não faça push aqui — isso é `/create-pr` ou comando explícito do usuário.
