# Especificação: Consulta de reserva

**Origem:** `docs/requirements.md` — seções 2 (jornada de consulta), 3.6 (RF-32 a RF-38), 4.1, 4.2 e *Pontos para revisão*.

---

## 1. Análise dos artefatos

### Resumo

- **Objetivo de negócio:** permitir que um cliente consulte uma reserva confirmada informando seu passaporte completo ou o código da reserva, exibindo o recibo correspondente quando encontrada ou informando quando não houver correspondência, com opções de nova busca ou encerramento.
- **Atores e perfis:** cliente (único ator de negócio, sem login).
- **Artefatos analisados:** `docs/requirements.md` (RF-32 a RF-38, seção 4.1, seção 4.2 e *Pontos para revisão*).

### Regras identificadas

| # | Regra ou informação | Classe | Origem | Observação |
|---|---|---|---|---|
| R1 | Permitir pesquisar uma reserva pelo **passaporte** ou pelo **código da reserva** | Explícita | RF-32 | |
| R2 | Exigir o preenchimento do campo de busca antes da consulta | Explícita | RF-33 | |
| R3 | Considerar apenas correspondências **exatas**, desconsiderando diferenças entre maiúsculas/minúsculas e espaços no início ou fim do texto | Explícita | RF-34 + seção 4.2 | |
| R4 | Se o termo informado puder corresponder tanto ao código da reserva quanto ao passaporte, o **código da reserva tem prioridade** | Explícita | Seção 4.2 | Interação com código de reserva cancelada a investigar (ver P1) |
| R5 | Localizar **somente reservas confirmadas** (`confirmed`); reservas canceladas (`cancelled`) não aparecem na consulta | Explícita | RF-35 + seção 4.1 | |
| R6 | Ao encontrar uma reserva, apresentar o mesmo conteúdo de recibo usado na confirmação, com o título **“Sua reserva”** | Explícita | RF-36 | Exibição de **“Reserva confirmada!”**, ausência de **“Recomeçar”** e contagem de 60s em aberto (ver P2, P3 e P4) |
| R7 | Quando não houver correspondência, apresentar **“Nenhuma reserva encontrada”** | Explícita | RF-37 | |
| R8 | Permitir realizar uma nova busca ou encerrar o atendimento | Explícita | RF-38 | Comportamento do termo anterior ao iniciar nova busca não definido (ver P5) |
| R9 | Um termo composto apenas por espaços é tratado como campo vazio e impede a consulta | Derivável | RF-33 + RF-34 | Como espaços nas extremidades são desconsiderados, sobra um texto vazio |
| R10 | Correspondência parcial (parte do código ou do passaporte) não localiza a reserva | Derivável | RF-34 | Decorre diretamente da exigência de correspondência exata |
| R11 | Termo igual ao código de uma reserva **cancelada** e ao passaporte de uma reserva **confirmada**: a prioridade vale antes ou depois do filtro de status? | A investigar | RF-35 + seção 4.2 | Ver P1 |
| R12 | A mensagem **“Reserva confirmada!”** também é exibida no recibo da consulta junto ao título **“Sua reserva”**? | A investigar | RF-25, RF-36 (*Pontos para revisão*) | Ver P2 |
| R13 | O recibo exibido na consulta segue a contagem automática de **60 segundos** ou a contagem de inatividade de **75s + 15s**? | A investigar | RF-31, RF-36, RF-44 (*Pontos para revisão*) | Ver P3 |
| R14 | O recibo exibido na consulta segue a exceção de não exibir a opção **“Recomeçar”**? | A investigar | RF-36, RF-40 (*Pontos para revisão*) | Ver P4 |
| R15 | Existe limite de tentativas de consulta ou proteção contra enumeração de reservas no totem público? | A investigar | Seção 1 + RF-32 | Ver P6 |

### Ambiguidades, lacunas e contradições

- **“Mesmo conteúdo de recibo” na consulta (RF-25, RF-31, RF-36, RF-40, RF-44):** já sinalizado em *Pontos para revisão* — não está explícito se **“Reserva confirmada!”**, a contagem de 60 segundos e a exceção de **“Recomeçar”** se aplicam também à tela **“Sua reserva”**.
- **Prioridade entre código e passaporte com reserva cancelada (RF-35, seção 4.2):** se existir uma reserva cancelada com código `X` e uma confirmada com passaporte `X`, não fica explícito se a consulta retorna “Nenhuma reserva encontrada” (prioridade antes do filtro) ou a reserva confirmada (filtro antes da prioridade).
- **Nova busca (RF-38):** não especifica se o termo pesquisado anteriormente é limpo ao escolher fazer nova busca.
- **Segurança / enumeração:** como o totem não tem login, não há definição de limite de tentativas na consulta.

---

## 2. Mapa de variantes e técnicas aplicadas

| # | Variante (o que muda o comportamento) | Eixo | Regra de origem | Técnica | Decisão |
|---|---|---|---|---|---|
| V1 | Consulta sem informar termo | Dados | R2 | Classe inválida (vazio) | Cenário |
| V2 | Consulta informando apenas espaços | Dados | R9, R2, R3 | Classe inválida (derivável) | Cenário (com hipótese) |
| V3 | Busca exata pelo passaporte de reserva confirmada | Dados / Estado | R1, R3, R5, R6 | Fluxo principal | Cenário |
| V4 | Busca exata pelo código de reserva confirmada | Dados / Estado | R1, R3, R5, R6 | Fluxo principal | Cenário |
| V5 | Busca com variação de maiúsculas/minúsculas e espaços nas extremidades | Dados | R3 | Classe de equivalência | Cenário |
| V6 | Busca por termo parcial (trecho de código ou passaporte) | Dados | R10, R3, R7 | Classe inválida (derivável) | Cenário (com hipótese) |
| V7 | Termo que corresponde tanto ao código de uma reserva confirmada quanto ao passaporte de outra confirmada | Conflito / Dados | R4 | Regra de prioridade | Cenário |
| V8 | Busca por passaporte ou código de reserva cancelada | Estado / Histórico | R5, R7 | Classe inválida / Estado | Esquema |
| V9 | Busca por termo inexistente | Dados | R7 | Classe inválida | Cenário |
| V10 | Realizar nova busca após resultado encontrado ou não encontrado | Fluxo | R8 | Fluxo alternativo | Cenário |
| V11 | Encerrar o atendimento a partir da consulta | Fluxo | R8 | Fluxo alternativo | Cenário |
| V12 | Termo igual ao código de cancelada e passaporte de confirmada | Combinação | sem regra definida | | Investigar (P1) |
| V13 | Exibição de “Reserva confirmada!”, 60s e “Recomeçar” na tela “Sua reserva” | Comunicação / Tempo | sem regra definida | | Investigar (P2, P3, P4) |
| V14 | Privacidade no recibo exibido na consulta (sem e-mail nem data de nascimento) | Privacidade | R6 (+ RF-28) | Derivada do recibo | Cenário (dentro de V3/V4 ou separado — mantido no cenário de conteúdo de R6) |
| V15 | Limite de tentativas na consulta | Segurança / Repetição | sem regra definida | | Investigar (P6) |

### Técnicas aplicadas

- **Classes de equivalência:** termo vazio, somente espaços, correspondência exata por código, por passaporte, variação de caixa/espaços, correspondência parcial, inexistente, reserva cancelada.
- **Tabela de decisão / prioridade:** colisão entre código e passaporte ambos confirmados (V7) e lacuna quando o código é de reserva cancelada (V12 → P1).
- **Transição de estados:** reservas `confirmed` visíveis vs reservas `cancelled` ocultas na consulta.
- **Fluxos alternativos:** nova busca e encerramento retornando à tela inicial.

---

## 3. Especificação em Gherkin declarativo

**Funcionalidade:** Consulta de reserva  
**Como** cliente no totem Rover Ride, **eu quero** consultar uma reserva confirmada pelo meu passaporte ou pelo código da reserva, **para que** eu recupere o recibo com as informações da minha locação.

### Busca e resultado encontrado

**Cenário:** Localizar reserva confirmada pelo passaporte exibindo o recibo com título Sua reserva  
*Regra de origem: R1, R3, R5, R6*  
**Dado** que existe uma reserva confirmada para o passaporte `AB12345`  
**Quando** eu consulto a reserva informando `AB12345`  
**Então** eu devo ver o recibo com o título **“Sua reserva”** e o mesmo conteúdo exibido na confirmação (data e hora, código, rover, diárias, valores, **“Pagamento na retirada”**, orientação de retirada e rótulo **“Piloto”** com nome e passaporte)  
**E** meu e-mail e minha data de nascimento não devem ser exibidos

**Cenário:** Localizar reserva confirmada pelo código da reserva  
*Regra de origem: R1, R3, R5, R6*  
**Dado** que existe uma reserva confirmada com o código `RR-9876`  
**Quando** eu consulto a reserva informando `RR-9876`  
**Então** eu devo ver o recibo correspondente à reserva `RR-9876` com o título **“Sua reserva”**

**Cenário:** Desconsiderar maiúsculas, minúsculas e espaços nas extremidades na consulta  
*Regra de origem: R3*  
**Dado** que existe uma reserva confirmada com o passaporte `AB12345`  
**Quando** eu consulto a reserva informando `  ab12345  `  
**Então** eu devo ver o recibo dessa reserva com o título **“Sua reserva”**

**Cenário:** Priorizar o código da reserva quando o termo corresponder a código e passaporte  
*Regra de origem: R4*  
**Dado** que existe uma reserva confirmada com código `ABCDE`  
**E** existe outra reserva confirmada para o passaporte `ABCDE`  
**Quando** eu consulto a reserva informando `ABCDE`  
**Então** eu devo ver o recibo da reserva cujo código é `ABCDE`

### Busca inválida, inexistente e reserva cancelada

**Cenário:** Exigir o preenchimento do termo antes de consultar  
*Regra de origem: R2*  
**Dado** que estou na consulta de reserva  
**Quando** eu tento realizar a consulta sem informar passaporte nem código da reserva  
**Então** a consulta não deve ser executada  
**E** eu devo ser informado de que preciso preencher o termo de busca

**Cenário:** Não localizar reserva quando não há correspondência  
*Regra de origem: R7*  
**Dado** que não existe nenhuma reserva confirmada com o termo `INEXISTENTE99`  
**Quando** eu consulto a reserva informando `INEXISTENTE99`  
**Então** eu devo ver a mensagem **“Nenhuma reserva encontrada”**

**Esquema do Cenário:** Não localizar reservas canceladas na consulta  
*Regra de origem: R5, R7*  
**Dado** que existe apenas uma reserva cancelada com passaporte `CD54321` e código `RR-1111`  
**Quando** eu consulto a reserva informando <termo>  
**Então** eu devo ver a mensagem **“Nenhuma reserva encontrada”**

**Exemplos:**

| termo |
|---|
| CD54321 |
| RR-1111 |

### Navegação pós-consulta

**Cenário:** Realizar uma nova busca a partir do resultado da consulta  
*Regra de origem: R8*  
**Dado** que recebi o resultado de uma consulta no totem  
**Quando** eu escolho realizar uma nova busca  
**Então** eu devo retornar à etapa de identificação para informar um novo passaporte ou código da reserva

**Cenário:** Encerrar o atendimento a partir do resultado da consulta  
*Regra de origem: R8*  
**Dado** que recebi o resultado de uma consulta no totem  
**Quando** eu escolho encerrar o atendimento  
**Então** eu devo retornar à tela inicial do totem

### Cenários baseados em hipótese

**Cenário:** Tratar termo composto apenas por espaços como preenchimento ausente  
*Regra de origem: R9, R2, R3*  
*Hipótese a validar: como espaços nas extremidades são desconsiderados, um termo apenas com espaços equivale a campo vazio*  
**Dado** que estou na consulta de reserva  
**Quando** eu tento realizar a consulta informando apenas espaços  
**Então** a consulta não deve ser executada  
**E** eu devo ser informado de que preciso preencher o termo de busca

**Cenário:** Não localizar reserva com correspondência parcial  
*Regra de origem: R10, R3, R7*  
*Hipótese a validar: apenas correspondência exata é aceita na consulta*  
**Dado** que existe uma reserva confirmada para o passaporte `AB12345` e código `RR-9876`  
**Quando** eu consulto a reserva informando `AB123`  
**Então** eu devo ver a mensagem **“Nenhuma reserva encontrada”**

### Rastreabilidade

| Regra | Cenários |
|---|---|
| R1 (RF-32) | Localizar reserva confirmada pelo passaporte exibindo o recibo com título Sua reserva; Localizar reserva confirmada pelo código da reserva |
| R2 (RF-33) | Exigir o preenchimento do termo antes de consultar |
| R3 (RF-34, seção 4.2) | Desconsiderar maiúsculas, minúsculas e espaços nas extremidades na consulta |
| R4 (seção 4.2) | Priorizar o código da reserva quando o termo corresponder a código e passaporte (caso com cancelada em P1) |
| R5 (RF-35, seção 4.1) | Não localizar reservas canceladas na consulta |
| R6 (RF-36) | Localizar reserva confirmada pelo passaporte exibindo o recibo com título Sua reserva (dúvidas em P2, P3 e P4) |
| R7 (RF-37) | Não localizar reserva quando não há correspondência; Não localizar reservas canceladas na consulta |
| R8 (RF-38) | Realizar uma nova busca a partir do resultado da consulta; Encerrar o atendimento a partir do resultado da consulta (comportamento em P5) |
| R9 (derivável) | Tratar termo composto apenas por espaços como preenchimento ausente |
| R10 (derivável) | Não localizar reserva com correspondência parcial |
| R11, R12, R13, R14, R15 | Pendentes (ver P1 a P6) |

---

## 4. Perguntas para os Três Amigos

| # | Pergunta ou hipótese | Por que importa | Regra ou variante relacionada | Quem decide |
|---|---|---|---|---|
| P1 | Se o termo informado corresponder ao **código de uma reserva cancelada** e ao **passaporte de uma reserva confirmada**, o sistema deve retornar **“Nenhuma reserva encontrada”** (prioridade do código antes do filtro de status) ou a reserva confirmada (filtro de apenas confirmadas antes da prioridade)? | Define o resultado em caso de colisão entre código cancelado e passaporte confirmado | R4, R5, R11, V12 | Produto e DEV |
| P2 | Na consulta (**“Sua reserva”**), a mensagem **“Reserva confirmada!”** também deve ser exibida ou apenas o título **“Sua reserva”**? | Já apontado em *Pontos para revisão* | R6, R12, V13 | Produto |
| P3 | Na exibição do recibo pela consulta, aplica-se a contagem automática própria de **60 segundos** ou a regra geral de inatividade (**75s + 15s**)? | Já apontado em *Pontos para revisão* | R6, R13, V13 | Produto |
| P4 | Na exibição do recibo pela consulta, a opção **“Recomeçar”** também fica oculta (exceção de RF-40)? | Já apontado em *Pontos para revisão* | R6, R14, V13 | Produto |
| P5 | Ao escolher realizar uma nova busca, o termo digitado anteriormente deve ser limpo automaticamente? | Define a experiência e a privacidade entre buscas | R8 | Produto |
| P6 | Por ser um totem público sem login, deve haver limite de tentativas ou atraso após consultas repetidas sem resultado (contra enumeração de códigos/passaportes)? | Avalia risco de exposição de reservas de terceiros | R15, V15 | Produto e DEV |

### Cenários que dependem das respostas

- P1 → adicionar cenário de colisão entre código de reserva cancelada e passaporte de reserva confirmada.
- P2 → atualizar o cenário de recibo encontrado na consulta quanto à presença ou ausência de **“Reserva confirmada!”**.
- P3 → adicionar cenário de temporização para o recibo na consulta (60s ou 75s+15s).
- P4 → adicionar cenário verificando presença ou ausência de **“Recomeçar”** no recibo da consulta.
- P5 → detalhar o estado do campo no cenário de nova busca.
