# Boas práticas para o spec (Rover Ride)

## Estrutura

- Arquivo na pasta configurada em `testDir` no `playwright.config.ts` (atualmente `tests/`; se o projeto passar a usar `playwright/e2e/`, siga a pasta existente).
- Import obrigatório:
  - Se o repositório já tiver fixture customizada (ex.: `playwright/support/index.ts`), importe `{ test, expect }` dela e consuma `{ app }` (nunca `new XxxPage(page)`).
  - Enquanto o repositório tiver apenas o template inicial do Playwright, importe `{ test, expect }` de `@playwright/test` e use `{ page }` (ou os Page Objects criados após alinhamento com o usuário).
- **Contexto** no `beforeEach` quando os specs da área já fizerem isso ou quando todos os cenários daquele arquivo compartilharem a mesma preparação; caso contrário, copie o spec vizinho.
- Dentro do teste, AAA (`// Arrange`, `// Act`, `// Assert`). Em arquivo novo na mesma pasta, copie o estilo do vizinho.
- Um teste por cenário. Em Esquema do Cenário, um `test` por linha.

## Asserções

- Asserções que esperam sozinhas: `toBeVisible`, `toHaveText`, `toContainText`, `toHaveTitle`, `toHaveURL`, `toBeDisabled`, `toBeEnabled`, `toHaveValue`, `toHaveCount` (só do elemento do próprio teste ou quando a regra exigir validar contagem/ordem explicitamente).
- Uma asserção para cada **Então** e cada **E**. Nenhuma a mais, nenhuma a menos.
- Valor exato da tela.
- Para "não permite o avanço" / rover indisponível: estado observável (rótulo `Indisponível`, ausência de preço, seleção bloqueada, mensagem explicativa, etapa que permanece, botão desabilitado). Não force clique.
- No recibo (RF-28): quando o cenário validar privacidade, confirme também que e-mail e data de nascimento **não** aparecem.

## Esperas

- Nada de `waitForTimeout`.
- O Playwright espera em ações e asserções. Operação lenta: espere o resultado visível (ex.: título da próxima etapa, recibo, mensagem de erro).
- Evite timeout por teste sem precedente no repositório.
- Cenários com temporizadores (60s do recibo, 75s + 15s da inatividade): alinhe antes entre relógio controlado (`page.clock`) ou espera real adequada, sem usar `waitForTimeout` arbitrário.

## Isolamento

- Nenhum teste depende de outro nem da ordem.
- Valores exclusivos por teste: `customer_passport` (5–30 chars, maiúsculas), `reservation_code` (`LR-` + 6 alfanuméricos maiúsculos) e, quando aplicável, `rovers.code` (`RVR-` + ≥3 dígitos).
- Lembre as regras de exclusividade (`docs/schemas.txt`): no máximo 1 reserva `confirmed` por rover e 1 por passaporte.
- Não altere nem exclua rovers que o teste não criou (o wizard cria 10 rovers iniciais; rovers com qualquer reserva em `orders` não podem ser excluídos).

## Nomes

- Variáveis, funções e Page Objects em inglês.
- Títulos novos = nome do cenário (em pt-BR, palavra por palavra). Não renomeie testes antigos.
- Dados de teste e textos esperados como na tela e na especificação.
