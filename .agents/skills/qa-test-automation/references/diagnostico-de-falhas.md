# Diagnóstico de falhas (Rover Ride)

Usado ao rodar um teste recém-criado (passo 7) e no modo `corrigir`.

## Como rodar o recorte certo

```bash
npx playwright test <caminho-do-spec> --project=<project>
```

Use o nome exato do project configurado em `playwright.config.ts` (no template inicial: `chromium`, `firefox` ou `webkit`).

Instabilidade: `--repeat-each=5 --workers=1` no mesmo arquivo e project. Em paralelo (ou sem limpeza), reutilizar o mesmo passaporte, código de reserva ou rover com reserva `confirmed` colide com as restrições de exclusividade de `docs/schemas.txt`; isso **não** é flake de UI.

## Onde olhar

1. Mensagem no terminal: linha, locator, esperado e recebido.
2. `error-context.md` em `test-results/`.
3. Screenshot na mesma pasta (quando `screenshot: 'only-on-failure'` estiver configurado).
4. Relatório HTML: `npx playwright show-report` (ou `npx playwright show-report reports/html`, se o config usar `reports/html`).
5. Se ainda houver dúvida, reproduza o caminho com o Playwright MCP.

## Classifique a causa antes de mexer

| Causa | Sinais típicos | O que fazer |
|---|---|---|
| **Locator** | Elemento não encontrado; strict mode (mais de um); texto ou papel mudou | Corrija o locator no Page Object (ou no spec), pela ordem de `descoberta-de-tela.md` |
| **Sincronização** | Passa às vezes; age antes da tela carregar ou antes da resposta da reserva | Espere estado visível (etapa, recibo, mensagem de erro). Nunca `waitForTimeout` |
| **Dados** | Passaporte já possui reserva confirmada; rover ficou `Indisponível`; `duplicate key` (`reservation_code`, `rovers.code`); erro ao excluir rover com `orders` vinculadas; banco vazio | Use `customer_passport`/`reservation_code`/rover exclusivos; respeite exclusividade (`confirmed` vs `cancelled`) e FK `orders.rover_id` |
| **Ambiente** | `localhost:3000` fora do ar; banco `getaddrinfo ENOTFOUND` / `ENETUNREACH` / SSL / auth; `Executable doesn't exist` | Não altere teste, `baseURL` nem arquivo de banco. Entregue como "não executado". Navegador ausente: `npx playwright install chromium`, com autorização do usuário |
| **Produto** | Tela diferente do **Então** em `docs/requirements.txt` ou no cenário, de forma consistente | Não altere a asserção. Reporte esperado e observado |

## Regras da correção

- Corrija só a causa identificada. Uma correção por vez, rodando de novo depois.
- **Nunca** altere asserção, valor esperado ou título para o teste passar.
- **Nunca** use `test.skip`, `retries` no teste ou comentários para esconder a falha. Não mude `retries` do `playwright.config.ts` (já é `2` em CI e `0` local).
- Se a causa não ficar clara, entregue o diagnóstico com evidências e hipóteses, sem alterar o código.
