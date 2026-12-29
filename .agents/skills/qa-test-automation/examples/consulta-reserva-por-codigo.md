# Exemplo: consultar reserva confirmada pelo código

Referência de tradução de um cenário de consulta do **Rover Ride** (baseado em `docs/requirements.txt` RF-03 e RF-32 a RF-38 e `docs/schemas.txt`).

> **Importante:** este exemplo ilustra apenas o **raciocínio de mapeamento** e a estrutura AAA. Ele **não** dita locators nem arquitetura fixa: na execução real, confirme os locators na tela via Playwright MCP e siga a estrutura de arquivos/fixture que existir no repositório no momento.

## 1. O cenário

**Funcionalidade:** Consulta de reserva

**Cenário:** Consultar reserva confirmada pelo código da reserva
*Regra de origem: RF-32, RF-34, RF-35, RF-36*
**Dado** que existe uma reserva confirmada
**Quando** eu consulto a reserva informando o código completo da reserva
**Então** o sistema apresenta o recibo da reserva com o título "Sua reserva"
**E** exibe os dados do rover, valores e identificação do cliente sob o rótulo "Piloto", sem exibir e-mail nem data de nascimento

## 2. Leitura do cenário

| Parte | Tradução no Rover Ride |
|---|---|
| **Dado** | Reserva `confirmed` existente com `reservation_code` conhecido (`LR-XXXXXX`), rover e dados do cliente exclusivos (ex.: passaporte `BR900202`). |
| **Quando** | Da tela inicial (`/`), acionar **"Consultar minha reserva"**, informar o código completo da reserva e acionar **"Buscar"**. |
| **Então** | Título **"Sua reserva"** visível com o recibo correspondente ao código consultado. |
| **E** | Recibo exibe modelo/código do rover, diárias, valor unitário, total, **"Pagamento na retirada"**, nome e passaporte sob **"Piloto"**; **não** exibe e-mail nem data de nascimento (RF-28, RF-36). |

## 3. Descoberta de tela

Antes de escrever qualquer locator:
- Abrir `http://localhost:3000` com o Playwright MCP.
- Acionar **"Consultar minha reserva"** e ler o snapshot de acessibilidade da tela de busca.
- Pesquisar uma reserva válida e ler o snapshot da tela de resultado (**"Sua reserva"**).
- Confirmar como os valores do recibo (código, rover, diárias, total, Piloto, Passaporte) aparecem na árvore de acessibilidade.
- Confirmar também o estado de contraprova (e-mail e data de nascimento ausentes).

## 4. Estrutura do teste (esboço ilustrativo)

Adapte os imports/Page Objects ao que existir no repositório (fixture `{ app }`, se já tiver sido criada, ou `{ page }` diretamente enquanto o repo estiver no template inicial):

```ts
// Título novo = nome exato do cenário, em pt-BR
test('Consultar reserva confirmada pelo código da reserva', async ({ page }) => {
  // Arrange
  // Garantir uma reserva `confirmed` e capturar seu `reservation_code` (ex.: `LR-XXXXXX`),
  // rover, diárias, valor unitário/total e dados do cliente (passaporte exclusivo)

  // Act
  // Navegar até '/', acessar "Consultar minha reserva", informar o `reservation_code`
  // e acionar a busca (usar apenas locators descobertos via Playwright MCP / Page Objects do repo)

  // Assert
  // 1) Título "Sua reserva" e código da reserva exibidos
  // 2) Dados do rover, diárias, valores, "Pagamento na retirada", nome e passaporte sob "Piloto"
  // 3) E-mail e data de nascimento não estão visíveis no recibo
})
```

## 5. O que observar

- **Sem login:** consulta acessível diretamente a partir da tela inicial do totem.
- **Correspondência exata (RF-34):** maiúsculas/minúsculas e espaços nas pontas não fazem diferença (se quiser cobrir essas variações, crie um Esquema do Cenário ou cenário dedicado, não misture neste teste).
- **Apenas `confirmed` (RF-35):** reservas `cancelled` não aparecem na consulta (para semear `cancelled`, pergunte antes se não houver helper de banco no repositório).
- **Prioridade do código:** se um termo puder corresponder tanto a passaporte quanto a código, o código da reserva tem prioridade.
- **Sem `waitForTimeout`:** espere pelo título **"Sua reserva"** ou pelos dados do recibo.
- **Execução:** `npx playwright test <caminho-do-spec> --project=<project>` (conforme `playwright.config.ts`).
