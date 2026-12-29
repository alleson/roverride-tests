# Descoberta de tela com o Playwright MCP (Rover Ride)

O cenário diz **o que** acontece; a tela diz **como**. Antes de escrever o Page Object ou o spec, percorra o caminho na aplicação e anote os elementos reais.

## Ambiente

- URL local do Rover Ride (`yarn start` no pacote da aplicação): `http://localhost:3000`.
- O atendimento acontece diretamente no totem (layout vertical, adequado ao toque), **sem login**.
- Fluxos a partir da tela inicial (`/`):
  - Reserva: ação **"Quero alugar um Rover"** → etapas **Rover**, **Diárias**, **Seus dados** e **Recibo**.
  - Consulta: ação **"Consultar minha reserva"** → busca por passaporte ou código → resultado (**"Sua reserva"** ou **"Nenhuma reserva encontrada"**).
- Não presuma rotas internas (ex.: `/rovers`, `/booking`, `/search`) sem observá-las no navegador.

## Procedimento

1. Confirme que a aplicação responde em `http://localhost:3000`. Se não responder, não invente a tela: siga só com Page Objects já existentes (se houver) e entregue como "não executado".
2. Use **somente** o Playwright MCP da sessão (navegação, snapshot de acessibilidade, clique, digitação, abas). Confirme as ferramentas disponíveis antes de começar. Não use script, `curl` ou outro navegador para descobrir a tela.
3. Abra a tela inicial (`http://localhost:3000`).
4. Leia o **snapshot de acessibilidade** de cada tela (papel, nome acessível, estado).
5. Execute as ações do **Quando** para ver as telas seguintes e o resultado do **Então**.
6. Anote, por tela: caminho da URL observado, cada elemento usado e o locator segundo a ordem abaixo.
7. Feche a aba ao terminar.

## Cuidados

- A descoberta pode precisar de dados. Lembre que confirmar uma reserva no Rover Ride ocupa **um rover** e **um passaporte** no banco (`status = confirmed`) até cancelamento/limpeza. Use apenas massa descartável/alinhada ao teste.
- Não conclua reservas com dados reais só para explorar.
- `docs/requirements.txt` e `docs/Conheça o Rover Ride.pdf` descrevem o produto, mas **locator sempre vem do snapshot da tela real**, nunca apenas de ilustrações do PDF.

## Ordem de locators

| Prioridade | Locator | Quando |
|---|---|---|
| 1 | `getByRole(papel, { name })` | Botões, links, títulos, diálogos, alertas, textbox, radio |
| 2 | `getByLabel(rótulo)` | Campos associados a rótulo (Nome completo, E-mail, Passaporte, Data de nascimento, busca) |
| 3 | `getByPlaceholder(texto)` | Campos identificados pelo texto de ajuda |
| 4 | `getByTestId(id)` | Quando a semântica não basta |

Evite XPath, subidas no DOM (`/..`) e classes CSS.

`getByText` não está na lista principal. Ver dúvida 6 em `SKILL.md`.

Rótulos e textos previstos em `docs/requirements.txt` (sempre confirmar no snapshot real antes de usar como locator):

- Tela inicial: **"Quero alugar um Rover"**, **"Consultar minha reserva"**
- Etapas: **Rover**, **Diárias**, **Seus dados**, **Recibo**
- Ações globais/fluxo: **"Recomeçar"**, **"Voltar"**, **"Continuar"**, **"Confirmar reserva"**, **"Concluir"**, **"Buscar"**, **"Nova busca"**
- Estados e títulos: **"Indisponível"**, **"Reserva confirmada!"**, **"Pagamento na retirada"**, **"Sua reserva"**, **"Nenhuma reserva encontrada"**, **"Ainda está aí?"**

## Estados que a descoberta precisa revelar

- **Rovers indisponíveis:** confirme no snapshot como a tela impede a seleção (sem preço, rótulo `Indisponível`, botão desabilitado ou elemento não clicável).
- **Botões desabilitados / envio em processamento (RF-22):** verifique o estado durante o envio para não planejar clique forçado.
- **Mensagens dinâmicas:** anote o texto exato de cada erro de validação (nome, e-mail, passaporte, data/idade mínima, campo de busca vazio) e impedimento (rover indisponível, passaporte já com reserva).
- **Contraprova:** quando a asserção verifica um estado (desabilitado, vazio, ausente no recibo), confirme na tela que o estado oposto ou esperado existe.
- **Catálogo de rovers:** identifique como localizar **o rover do teste** (modelo ou código visível, card específico). Só use posição na lista quando o cenário testar especificamente a ordenação (RF-05).
