---
description: Abre um pull request com descrição gerada a partir do diff do branch
---

# create-pr

Cria um pull request bem estruturado para o branch atual.

## Pré-condições

1. Não esteja no branch padrão. Se estiver, crie um branch antes (`git checkout -b tipo/descricao-curta`).
2. Tudo relevante commitado. Se houver pendência, resolva com `/git-commit`.
3. Branch publicado: `git push -u origin HEAD`.

## Passos

1. **Levante o contexto.** `git log <base>..HEAD --oneline` e `git diff <base>...HEAD` para entender o conjunto de mudanças.
2. **Monte a descrição:**
   - **Título:** no padrão Conventional Commits, resumindo o conjunto.
   - **Resumo:** o que muda e por quê (não reescreva o diff).
   - **Como testar:** passos para validar.
   - **Notas:** breaking changes, follow-ups, screenshots se for UI.
3. **Abra o PR** com `gh pr create`, usando a base correta. Não atribua reviewers automaticamente.
4. **Retorne a URL** do PR.

Antes de abrir, considere rodar `/code-review` no diff.
