# Exemplo: reserva com passaporte que já possui reserva confirmada

Referência de tradução de um cenário do **Rover Ride** (baseado em `docs/requirements.txt` RF-21 e RF-23 e `docs/schemas.txt`).

> **Importante:** este exemplo ilustra apenas o **raciocínio de mapeamento** e a estrutura AAA. Ele **não** dita locators nem arquitetura fixa: na execução real, confirme os locators na tela via Playwright MCP e siga a estrutura de arquivos/fixture que existir no repositório no momento.

## 1. O cenário

**Funcionalidade:** Confirmação de reserva

**Cenário:** Não permitir nova reserva para passaporte que já possui reserva confirmada
*Regra de origem: RF-21, RF-23*
**Dado** que o passaporte já possui uma reserva confirmada para um rover
**Quando** eu tento confirmar uma nova reserva para outro rover disponível usando o mesmo passaporte
**Então** eu sou informado de que o passaporte já possui uma reserva confirmada
**E** os dados preenchidos permanecem no formulário

## 2. Leitura do cenário

| Parte | Tradução no Rover Ride |
|---|---|
| **Dado** | Passaporte exclusivo (ex.: `BR900101`, 5–30 chars em maiúsculas) associado a uma reserva `confirmed` em um rover (ex.: `Tycho XR` / `RVR-001`). Feito via helper de banco se o repo já tiver, ou pela jornada inicial do totem se não houver helper. |
| **Quando** | Da tela inicial (`Quero alugar um Rover`), selecionar outro rover disponível (ex.: `Vega S`), manter 1 diária, preencher nome, e-mail, o **mesmo** passaporte e data de nascimento válida (≥ 18 anos) e confirmar. |
| **Então** | Mensagem explicativa de impedimento visível (ex.: texto real observado na tela; no PDF p.8 aparece `"Este passaporte já possui uma locação."` — confirmar sempre no snapshot real). |
| **E** | Os campos preenchidos continuam com os valores informados (nome, e-mail, passaporte e data de nascimento). |

## 3. Descoberta de tela

Antes de escrever qualquer locator:
- Abrir `http://localhost:3000` com o Playwright MCP.
- Ler o snapshot de acessibilidade em cada etapa (`Início`, `Rover`, `Diárias`, `Seus dados`).
- Confirmar o papel, nome acessível e estado real dos controles (incluindo o texto exato do alerta de impedimento).
- Não assumir `data-testid` nem rotas internas não observadas no snapshot.

## 4. Estrutura do teste (esboço ilustrativo)

Adapte os imports/Page Objects ao que existir no repositório (fixture `{ app }`, se já tiver sido criada, ou `{ page }` diretamente enquanto o repo estiver no template inicial):

```ts
// Título novo = nome exato do cenário, em pt-BR
test('Não permitir nova reserva para passaporte que já possui reserva confirmada', async ({ page }) => {
  // Arrange
  // Passaporte exclusivo, em maiúsculas (5 a 30 chars)
  const customer = {
    name: 'Bruno Lima',
    email: 'bruno.lima@example.com',
    passport: 'BR900101',
    birthDate: '02/02/1985',
  }
  // Garantir que `customer.passport` já tenha uma reserva `confirmed` em outro rover
  // (pelo helper de banco existente no repo ou concluindo previamente a jornada no totem)

  // Act
  // Navegar até '/', iniciar reserva, escolher outro rover disponível,
  // avançar em Diárias, preencher os dados de `customer` e confirmar
  // (usar apenas locators descobertos via Playwright MCP / métodos de Page Objects do repo)

  // Assert
  // 1) Mensagem explicativa de impedimento (confirmar texto exato observado na tela)
  // 2) Dados preenchidos permanecem no formulário (nome, e-mail, passaporte, data de nascimento)
})
```

## 5. O que observar

- **Sem login:** o cliente começa direto na tela inicial do totem (`/`).
- **Exclusividade (`docs/schemas.txt`):** no máximo 1 reserva `confirmed` por passaporte e 1 por rover. Use identificadores exclusivos para evitar colisão em paralelo.
- **Texto observado:** se o Gherkin não fixar o texto exato da mensagem, registre no resumo o texto real exibido pela aplicação.
- **Sem `waitForTimeout`:** espere pela mensagem/estado visível.
- **Execução:** `npx playwright test <caminho-do-spec> --project=<project>` (conforme `playwright.config.ts`).
