# Page Objects (Rover Ride)

Um Page Object representa uma tela ou componente e expõe o que o usuário faz nela.

> **Estado atual do repositório:** ainda não existem Page Objects nem fixture `{ app }` em `roverride-tests` (apenas `tests/example.spec.ts`). Antes de criar uma estrutura de pastas (`playwright/support/pages/`, fixture `createApp`, etc.) ou mudar `testDir` no `playwright.config.ts`, alinhe com o usuário. Se o repositório já tiver Page Objects ou fixture `{ app }` quando você rodar, siga exatamente o padrão existente.

## Telas e componentes do Rover Ride (`docs/requirements.txt`)

| Tela / Componente | Papel no produto |
|---|---|
| Tela inicial | Identidade **Rover Ride**, slogan, ações **"Quero alugar um Rover"** e **"Consultar minha reserva"** |
| Catálogo (etapa 1: Rover) | Lista de rovers em ordem crescente de diária (empate por código), status **Indisponível** |
| Diárias (etapa 2: Diárias) | Ficha técnica do rover, escolha de 1, 2 ou 3 diárias (padrão 1), resumo financeiro |
| Seus dados (etapa 3: Seus dados) | Resumo da locação, formulário (nome, e-mail, passaporte, data de nascimento), validações e confirmação |
| Recibo (etapa 4: Recibo) | **"Reserva confirmada!"**, código `LR-XXXXXX`, **"Pagamento na retirada"**, **"Piloto"**, contagem de 60s, **"Concluir"** |
| Consulta / Busca | Campo para passaporte ou código, ação **"Buscar"**, mensagem **"Nenhuma reserva encontrada"**, recibo **"Sua reserva"**, **"Nova busca"** / **"Concluir"** |
| Componentes compartilhados entre jornadas | Cabeçalho / botão **"Recomeçar"**, indicador de 4 etapas (só na reserva), modal de inatividade (**"Ainda está aí?"**) |

## Registro na fixture (quando existir)

Se o repositório adotar a fixture `{ app }` (ex.: `playwright/support/index.ts`), registre todo Page Object novo em `createApp` e consuma pela fixture no spec — nunca instancie `new XxxPage(page)` diretamente no spec.

Enquanto não houver fixture no repositório, não crie uma sem alinhar com o usuário.

## Estilo — copie o vizinho

Quando já existirem Page Objects no repositório, arquivo novo deve parecer com o da mesma pasta, não com um modelo genérico:

- Classe exportada, construtor com `page: Page`.
- Mesma convenção de locators (`readonly` no construtor vs inline no método) e indentação dos vizinhos.
- Se os vizinhos usam `goto` relativo (recomendado para funcionar com `BASE_URL` no CI), use caminho relativo.
- Sem dados de teste nem credenciais no Page Object.
- Sem `waitForTimeout`.

## Regras para o que você cria

1. **Um arquivo por tela** (`FooPage` em `foo.page.ts`) ou componente compartilhado (`inactivity-modal.ts`, `stepper.ts`, etc.).
2. Locators na ordem de `descoberta-de-tela.md`.
3. Elemento que depende de dado vira método que devolve `Locator` (ex.: card do rover pelo modelo/código), se a tela permitir identificar assim.
4. Métodos são ações: `go()`, `selectRover(model)`, `selectDays(days)`, `fillCustomer(data)`, `search(term)`.
5. Sem dados de teste hardcoded.
6. Sem espera fixa.
7. Não refatore Page Object existente. Ao completar: acrescente locators/métodos sem mudar o comportamento dos que existem; se precisar mudar o que já existe, pergunte.

## Reutilizar ou criar?

| Situação | Decisão |
|---|---|
| A tela já tem Page Object | Reutilize e complete |
| O elemento aparece nas duas jornadas (ex.: `Recomeçar`, modal `Ainda está aí?`) | Componente compartilhado |
| O elemento aparece em várias telas de uma mesma jornada (ex.: indicador de 4 etapas) | Componente daquela jornada |
| Tela nova sem Page Object | Arquivo novo seguindo a pasta e a fixture do repositório |
