# Especificação: Recibo da reserva

**Origem:** `docs/requirements.md` — seções 2 (jornada de reserva), 3.5 (RF-25 a RF-31), 3.7 (RF-40 e RF-44) e 4.1.

---

## 1. Análise dos artefatos

### Resumo

- **Objetivo de negócio:** comprovar a confirmação da reserva diretamente no totem em formato de ticket, exibindo as informações essenciais de identificação, custo e retirada — preservando a privacidade de dados sensíveis do cliente — e encerrar a exibição com segurança manual ou automaticamente em 60 segundos.
- **Atores e perfis:** cliente (único ator de negócio, sem login).
- **Artefatos analisados:** `docs/requirements.md` (RF-25 a RF-31, RF-40, RF-44 e seção 4.1).

### Regras identificadas

| # | Regra ou informação | Classe | Origem | Observação |
|---|---|---|---|---|
| R1 | Exibir a mensagem **“Reserva confirmada!”** e um recibo visual inspirado em tickets de impressora térmica | Explícita | RF-25 | |
| R2 | Apresentar data e hora da reserva, código de confirmação e identificação do rover | Explícita | RF-26 | Formato do código, fuso da data/hora e campos da identificação do rover não definidos (ver P1 e P2) |
| R3 | Mostrar quantidade de diárias, valor unitário, valor total e a informação **“Pagamento na retirada”** | Explícita | RF-27 | Valores em USD com duas casas decimais (seção 4.1) |
| R4 | Identificar o cliente por nome e passaporte, sob o rótulo temático **“Piloto”**; **não exibir** e-mail nem data de nascimento | Explícita | RF-28 | Proteção de dados em totem público |
| R5 | Orientar o cliente a apresentar o código da reserva no momento da retirada | Explícita | RF-29 | |
| R6 | Permitir concluir o atendimento e retornar à tela inicial | Explícita | RF-30 | |
| R7 | Encerrar automaticamente a exibição do recibo após **60 segundos**, retornando à tela inicial | Explícita | RF-31 | Não informa se toque/rolagem reinicia os 60 segundos nem se há contagem regressiva visível (ver P3 e P4) |
| R8 | No recibo, não disponibilizar a opção **“Recomeçar”** | Explícita | RF-40 | Exceção explícita para a confirmação; na consulta está em aberto (ver `consulta.md`) |
| R9 | No recibo, aplicar a contagem própria de 60 segundos (e não a contagem de inatividade de 75s + 15s) | Explícita | RF-44 | |
| R10 | O valor unitário e o valor total exibidos no recibo refletem a diária registrada na confirmação, mesmo que o preço do rover seja alterado depois | Explícita | Seção 4.1 | |
| R11 | O recibo não deve manter os dados da reserva expostos após o encerramento manual ou automático | Derivável | RF-30, RF-31 + seção 1 (totem sem login) | Garante privacidade para o próximo cliente (ver P5 sobre limpeza de sessão) |

### Ambiguidades, lacunas e contradições

- **Formato do código de confirmação e data/hora (RF-26):** não define padrão/tamanho do código nem fuso horário/formato de data e hora.
- **Identificação do rover (RF-26):** não diz se exibe apenas o nome do modelo, o código do rover, ou ambos.
- **Regras da contagem de 60 segundos (RF-31):** não esclarece se interação na tela (ex.: rolagem/toque) reinicia o tempo de 60 segundos ou se é um tempo fixo desde a exibição; também não diz se há contagem regressiva ou aviso prévio.
- **Recibo da consulta:** a aplicação da contagem de 60 segundos e da exceção de **“Recomeçar”** no recibo da consulta está tratada em `consulta.md` e `inatividade.md`.

---

## 2. Mapa de variantes e técnicas aplicadas

| # | Variante (o que muda o comportamento) | Eixo | Regra de origem | Técnica | Decisão |
|---|---|---|---|---|---|
| V1 | Exibição completa do recibo após confirmação | Estado inicial | R1, R2, R3, R5 | Fluxo principal | Cenário |
| V2 | Exibição do cliente sob rótulo **“Piloto”** sem e-mail nem data de nascimento | Privacidade / Dados | R4 | Restrição explícita | Cenário |
| V3 | Ausência da opção **“Recomeçar”** no recibo | Estado / Navegação | R8 | Transição / restrição proibida | Cenário |
| V4 | Concluir atendimento manualmente retorna à tela inicial | Fluxo | R6, R11 | Fluxo principal | Cenário |
| V5 | Passagem de 59 segundos ainda mantém o recibo visível | Tempo | R7, R9 | Valor-limite (abaixo) | Cenário (derivável de "após 60 segundos") |
| V6 | Passagem de 60 segundos encerra o recibo e retorna à tela inicial (sem aviso de 75s + 15s) | Tempo | R7, R9 | Valor-limite | Cenário |
| V7 | Valor unitário e total permanecem vinculados à reserva após mudança no preço do rover | Antes e depois | R10 | Heurística antes e depois | Cenário |
| V8 | Interação no recibo reinicia os 60 segundos ou não? | Tempo | sem regra definida | | Investigar (P3) |
| V9 | Exibição de contagem regressiva / aviso antes dos 60 segundos | Comunicação | sem regra definida | | Investigar (P4) |
| V10 | Formato do código de confirmação, data/hora e identificação do rover | Dados | sem regra definida | | Investigar (P1, P2) |

### Técnicas aplicadas

- **Valores-limite de tempo:** 59 segundos (mantém recibo) e 60 segundos (encerra automaticamente e volta ao início).
- **Restrições e privacidade:** cenário dedicado garantindo a exibição sob **“Piloto”** e a ausência de e-mail e data de nascimento; cenário dedicado garantindo a ausência de **“Recomeçar”**.
- **Heurística antes e depois:** alteração do preço do rover após a confirmação não muda os valores registrados e exibidos no recibo.
- **Tabela de decisão e pairwise:** não se aplicam, pois não há combinações de múltiplas condições independentes nesta funcionalidade.

---

## 3. Especificação em Gherkin declarativo

**Funcionalidade:** Recibo da reserva  
**Como** cliente que acabou de confirmar uma reserva no totem, **eu quero** visualizar o recibo com os dados essenciais e as orientações de retirada, **para que** eu guarde meu código e conclua meu atendimento com privacidade.

**Contexto:**  
**Dado** que acabei de confirmar uma reserva no totem Rover Ride

### Conteúdo e privacidade do recibo

**Cenário:** Apresentar o recibo em formato de ticket com os dados da confirmação  
*Regra de origem: R1, R2, R3, R5*  
**Então** eu devo ver a mensagem **“Reserva confirmada!”** em um recibo visual inspirado em ticket de impressora térmica  
**E** o recibo deve exibir a data e hora da reserva, o código de confirmação e a identificação do rover  
**E** deve exibir a quantidade de diárias, o valor unitário, o valor total em USD com duas casas decimais e a informação **“Pagamento na retirada”**  
**E** deve me orientar a apresentar o código da reserva no momento da retirada

**Cenário:** Exibir apenas nome e passaporte do cliente sob o rótulo Piloto  
*Regra de origem: R4*  
**Então** meus dados no recibo devem ser identificados sob o rótulo **“Piloto”**, exibindo apenas meu nome completo e meu passaporte  
**E** meu e-mail e minha data de nascimento não devem ser exibidos

**Cenário:** Não disponibilizar a opção Recomeçar na exibição do recibo  
*Regra de origem: R8*  
**Então** a opção **“Recomeçar”** não deve estar disponível enquanto o recibo é exibido

### Preservação do valor registrado

**Cenário:** Manter no recibo o valor da diária registrado na confirmação mesmo após mudança de preço  
*Regra de origem: R10*  
**Dado** que minha reserva foi confirmada com diária de USD 100,00 por 2 diárias  
**E** o preço do rover foi alterado posteriormente para USD 150,00  
**Quando** eu visualizo o recibo dessa reserva  
**Então** o recibo deve apresentar valor unitário de USD 100,00 e valor total de USD 200,00

### Encerramento manual e automático

**Cenário:** Concluir o atendimento manualmente a partir do recibo  
*Regra de origem: R6*  
**Quando** eu concluo o atendimento no recibo  
**Então** eu devo retornar à tela inicial do totem

**Cenário:** Manter o recibo visível antes de completar 60 segundos  
*Regra de origem: R7, R9*  
*Hipótese a validar: o encerramento automático ocorre apenas ao completar 60 segundos*  
**Quando** se passam 59 segundos desde a exibição do recibo  
**Então** o recibo deve continuar visível  
**E** o aviso de inatividade **“Ainda está aí?”** não deve ser exibido

**Cenário:** Encerrar automaticamente o recibo após 60 segundos sem exibir aviso de inatividade  
*Regra de origem: R7, R9*  
**Quando** se passam 60 segundos desde a exibição do recibo  
**Então** o recibo deve ser encerrado automaticamente e eu devo retornar à tela inicial  
**E** a contagem de inatividade de 75 segundos com aviso **“Ainda está aí?”** não deve ser aplicada

### Rastreabilidade

| Regra | Cenários |
|---|---|
| R1 (RF-25) | Apresentar o recibo em formato de ticket com os dados da confirmação |
| R2 (RF-26) | Apresentar o recibo em formato de ticket com os dados da confirmação (detalhes em P1 e P2) |
| R3 (RF-27) | Apresentar o recibo em formato de ticket com os dados da confirmação |
| R4 (RF-28) | Exibir apenas nome e passaporte do cliente sob o rótulo Piloto |
| R5 (RF-29) | Apresentar o recibo em formato de ticket com os dados da confirmação |
| R6 (RF-30) | Concluir o atendimento manualmente a partir do recibo |
| R7 (RF-31) | Manter o recibo visível antes de completar 60 segundos; Encerrar automaticamente o recibo após 60 segundos sem exibir aviso de inatividade (detalhes em P3 e P4) |
| R8 (RF-40) | Não disponibilizar a opção Recomeçar na exibição do recibo |
| R9 (RF-44) | Manter o recibo visível antes de completar 60 segundos; Encerrar automaticamente o recibo após 60 segundos sem exibir aviso de inatividade |
| R10 (seção 4.1) | Manter no recibo o valor da diária registrado na confirmação mesmo após mudança de preço |
| R11 (derivável) | Ver P5 |

---

## 4. Perguntas para os Três Amigos

| # | Pergunta ou hipótese | Por que importa | Regra ou variante relacionada | Quem decide |
|---|---|---|---|---|
| P1 | Qual é o formato e o tamanho do código de confirmação da reserva, e qual fuso horário / formato deve ser usado na data e hora do recibo? | Garante clareza na retirada e validação precisa dos dados exibidos | R2, V10 | Produto e DEV |
| P2 | O que compõe exatamente a "identificação do rover" no recibo (nome do modelo, código do rover, ou ambos)? | Define o conteúdo exibido no ticket | R2, V10 | Produto |
| P3 | Se o cliente interagir com o recibo (ex.: toque ou rolagem), a contagem de 60 segundos é reiniciada ou permanece fixa desde a abertura? | Define o comportamento exato do encerramento automático | R7, V8 | Produto |
| P4 | Deve haver uma contagem regressiva visível ou aviso antes de encerrar o recibo aos 60 segundos? | Ajuda o cliente a anotar ou fotografar o código antes do fechamento | R7, V9 | Produto |
| P5 | Ao concluir o atendimento manualmente ou pelos 60 segundos, todos os dados temporários do cliente anterior são descartados para o próximo atendimento no totem? | Essencial para privacidade em um totem compartilhado sem login | R11 | Produto e DEV |

### Cenários que dependem das respostas

- P1 → detalhar o formato esperado de código, data e hora no recibo.
- P2 → especificar a composição exata da identificação do rover no recibo.
- P3 → adicionar cenário de interação do cliente durante a exibição do recibo.
- P4 → adicionar cenário verificando o aviso/contagem regressiva, caso exista.
- P5 → adicionar cenário verificando que um novo atendimento não exibe vestígios dos dados anteriores.
