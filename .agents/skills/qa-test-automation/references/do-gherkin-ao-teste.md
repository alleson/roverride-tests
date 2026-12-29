# Do Gherkin ao teste (Rover Ride)

O Gherkin declarativo descreve o comportamento de negócio. A automação traduz cada parte para o código **sem mudar o que foi especificado**, seguindo `docs/requirements.txt`, `docs/schemas.txt` e a estrutura real do repositório.

A especificação pode estar na conversa ou em um arquivo do projeto. Palavras-chave podem aparecer em texto puro, em **negrito** ou em `.feature`.

## Como cada parte vira código

| Gherkin | No teste | Como no Rover Ride |
|---|---|---|
| **Contexto** | `test.beforeEach` (se comum a todos os testes do arquivo) | Navegação até a tela inicial do totem (`/`). Não há login: o cliente é o único ator. |
| **Dado** | Arrange | Massa via helper de banco **se já existir** no repositório; senão, pela interface quando o fluxo permitir (ex.: criar uma reserva antes de consultar), ou pergunte ao usuário quando exigir alteração direta no banco (`cancelled`, catálogo vazio, concorrência). |
| **Quando** | Act | Ações do usuário (por métodos do Page Object, se usado no projeto, ou diretamente no fluxo descoberto). |
| **Então** / **E** | Assert | Uma asserção para cada resultado esperado, sobre locators reais descobertos na tela. |
| **Esquema do Cenário** + **Exemplos** | Um teste por linha | Lista de dados percorrida com um `test` por item. |
| Anotações (regra de origem, RF-XX) | Nada | Não viram código. |

## Título do teste

Regra desta skill para testes **novos** (não renomeie os antigos):

- Cenário: o nome exato. `Cenário: Consultar reserva confirmada pelo passaporte` vira `test('Consultar reserva confirmada pelo passaporte', ...)`.
- Esquema do Cenário: o nome seguido da identificação da linha, por exemplo `Validar limite de caracteres do nome completo | tamanho_nome: 2`.
- Um arquivo de spec por funcionalidade/jornada, dentro do `testDir` configurado em `playwright.config.ts`.

## Jornadas / Áreas do Rover Ride

| Área | Requisitos (`docs/requirements.txt`) | Escopo |
|---|---|---|
| **Reserva** | RF-01 a RF-31 | Tela inicial, catálogo de rovers, escolha de diárias (1/2/3), identificação do cliente, validações, confirmação e recibo |
| **Consulta** | RF-03, RF-32 a RF-38 | Busca por passaporte ou código, correspondência exata (case-insensitive/trim), apenas confirmadas, resultado ou não encontrado |
| **Continuidade e inatividade** | RF-39 a RF-46 | Indicador de 4 etapas, `Recomeçar`, inatividade (75s + 15s), auto-encerramento do recibo (60s), erros de continuidade |

## Quando o cenário não é suficiente

| Situação | O que fazer |
|---|---|
| O **Então** não diz o que verificar | Pergunte antes de escrever |
| O **Então** descreve uma mensagem sem o texto exato | Use o texto que a tela mostra e registre no resumo: "texto observado, não definido na especificação" |
| O **Quando** é uma ação que a tela impede (ex.: selecionar rover `Indisponível`) | Não force o clique. Verifique o estado que impede a ação (`Indisponível`, sem preço, não selecionável) e explique em comentário no Act |
| O **Então** não tem correspondência clara na tela | Automatize o que é verificável, use o elemento mais próximo e registre a divergência no resumo |
| O **Dado** exige estado direto no banco (ex.: reserva `cancelled`, catálogo vazio, preço alterado após reserva) e não há helper de banco no repositório | Pergunte antes de criar camada de banco ou instalar dependências. Não invente coluna, tabela ou campo |
| O cenário depende de decisão de negócio em aberto ("A investigar" / pergunta para Três Amigos) | Não automatize. Registre como pendente |
| A tela se comporta diferente do **Então** | O teste fica falhando. Reporte como possível defeito do produto |
