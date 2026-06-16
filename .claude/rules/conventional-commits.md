# Conventional Commits

Formato: `tipo(escopo opcional): descrição no imperativo`

```
feat(checkout): adiciona validação de cupom
fix(auth): corrige refresh de token expirado
refactor(lib): extrai cn() para utils
```

## Tipos

- `feat` — nova funcionalidade
- `fix` — correção de bug
- `refactor` — mudança de código sem alterar comportamento
- `style` — formatação, sem efeito em lógica
- `test` — adiciona ou ajusta testes
- `docs` — documentação
- `chore` — build, deps, config, tooling
- `perf` — melhoria de performance

## Regras

- Descrição no imperativo, minúscula, sem ponto final: "adiciona", não "adicionado" nem "adiciona.".
- Um commit, uma intenção. Não misture refactor com feature.
- Escopo é o módulo/feature afetado; omita se for amplo demais.
- Corpo (opcional) explica o **porquê**, não o que o diff já mostra.
- Breaking change: marque com `!` após o escopo (`feat(api)!: ...`) e detalhe no corpo.
