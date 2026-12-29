# Revisão antes de entregar (Rover Ride)

Passe por todos os itens. Corrija o que falhar e só então entregue.

## Fidelidade ao cenário

- [ ] O título de cada teste **novo** é o nome do cenário (ou cenário + linha de Exemplos).
- [ ] Testes antigos não foram renomeados.
- [ ] Existe uma asserção para cada **Então** e cada **E**, e nenhuma além delas.
- [ ] Nenhum passo, regra ou resultado foi inventado.
- [ ] Textos observados na tela e não definidos em `docs/requirements.txt` / no Gherkin estão no resumo.

## Arquitetura do repositório

- [ ] Spec na pasta de `testDir` configurada em `playwright.config.ts`.
- [ ] Se o repositório usa fixture `{ app }`, o spec importa dela e não faz `new XxxPage(page)`; o Page Object novo está registrado em `createApp`.
- [ ] Se o repositório ainda não tem fixture/Page Objects/camada de banco, nenhuma camada ou dependência nova foi criada sem pedido.
- [ ] Nenhum teste ou Page Object existente foi refatorado sem pedido.
- [ ] Estilo (indentação, locators no construtor vs inline, `goto`, `expect` no PO) copiado do vizinho, sem unificar o repo.
- [ ] `playwright.config.ts`, connection string e dependências não foram alterados sem aprovação.

## Locators e esperas

- [ ] Ordem: `getByRole` → `getByLabel` → `getByPlaceholder` → `getByTestId`.
- [ ] Não há XPath, subida no DOM nem classe CSS.
- [ ] Todos os locators vieram da tela descoberta com Playwright MCP (não apenas das ilustrações de `docs/Conheça o Rover Ride.pdf`).
- [ ] Não há `waitForTimeout`.
- [ ] Cada asserção de estado teve contraprova na tela.

## Dados

- [ ] Identificadores exclusivos (`customer_passport`, `reservation_code`, `rovers.code`) sem colisão com outros specs.
- [ ] Regras de exclusividade respeitadas (máx. 1 `confirmed` por rover e por passaporte; `cancelled` libera ambos).
- [ ] Nenhum dos 10 rovers base foi excluído ou alterado indevidamente.
- [ ] Estratégia de limpeza alinhada ao padrão da pasta (sem `afterEach` novo não combinado).
- [ ] Connection string e senhas não foram copiadas para a skill nem para o resumo.

## Execução

- [ ] Rodou com `--project` configurado em `playwright.config.ts`, e o resultado no resumo é o que aconteceu.
- [ ] Rodou mais de uma vez em série (`--repeat-each=3 --workers=1`), sem variar o resultado.
- [ ] Falhas de produto reportadas com esperado e observado, sem asserção alterada.
- [ ] Nenhum `test.only`, `test.skip` ou asserção comentada ficou no código.
