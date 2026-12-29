# Resumo da automação

- **Jornada / Área:** [reserva | consulta | continuidade]
- **Cenário(s):** [nome]
- **Spec:** `<testDir>/<arquivo>.spec.ts`
- **Page Objects:** [caminhos criados ou apenas reutilizados | não utilizado]
- **Fixture:** [ex.: fixture do projeto / `{ page }` / nenhuma alteração]
- **Massa:** [dados usados (passaporte/código/rover) e estratégia: UI ou helper de banco existente]
- **Comando:** `npx playwright test <caminho-do-spec> --project=<project>`
- **Resultado da execução:** [passou | falhou (produto) | falhou (automação, já corrigida) | não executado]
- **Vezes em série:** `--repeat-each=3 --workers=1` — [estável | instável | não rodou]

## Observações

- Textos de tela não definidos em `docs/requirements.txt` / no Gherkin:
- Locators sem role/label/placeholder/testid:
- Dúvidas em aberto (ver `SKILL.md`):

## Falha de produto (se houver)

- Esperado (Então):
- Observado:
- Evidência (`test-results/` ou relatório):

## O que não foi feito

- [config, credenciais, dependências, refatoração, afterEach, etc.]
