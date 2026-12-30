# Especificação: Identificação do cliente e confirmação

**Origem:** `docs/requirements.md` — seções 2 (jornada de reserva), 3.4 (RF-16 a RF-24), 4.1 e 4.2.

---

## 1. Análise dos artefatos

### Resumo

- **Objetivo de negócio:** exibir o resumo financeiro antes do fechamento, coletar e validar os dados obrigatórios do cliente (nome completo, e-mail, passaporte e data de nascimento com idade mínima de 18 anos), garantir as condições de unicidade e disponibilidade (rover livre e passaporte sem outra reserva confirmada), impedir duplicidade e emitir o recibo após a confirmação.
- **Atores e perfis:** cliente (único ator de negócio, sem login). Em cenário de concorrência, há dois clientes distintos disputando o mesmo recurso.
- **Artefatos analisados:** `docs/requirements.md` (RF-16 a RF-24, seção 4.1 e seção 4.2).

### Regras identificadas

| # | Regra ou informação | Classe | Origem | Observação |
|---|---|---|---|---|
| R1 | Antes da confirmação, apresentar resumo da locação: rover, quantidade de diárias, valor por diária e total | Explícita | RF-16 | |
| R2 | Solicitar **nome completo, e-mail, passaporte e data de nascimento**, todos obrigatórios | Explícita | RF-17 | |
| R3 | Apresentar a data de nascimento no formato **DD/MM/AAAA** e o passaporte em letras maiúsculas | Explícita | RF-18 | |
| R4 | Validar os dados informados, indicar os campos incorretos e permitir sua correção sem perder os demais dados preenchidos | Explícita | RF-19 | Momento da validação (ao digitar ou ao confirmar) não especificado (ver P1) |
| R5 | Nome completo: obrigatório, de **3 a 120 caracteres** | Explícita | Seção 4.2 | Tratamento de espaços nas extremidades e caracteres aceitos não definidos (ver P2) |
| R6 | E-mail: obrigatório, com formato válido | Explícita | Seção 4.2 | Critério exato de formato válido não definido (ver P3) |
| R7 | Passaporte: obrigatório, de **5 a 30 caracteres**, tratado em letras maiúsculas | Explícita | Seção 4.2 | Caracteres permitidos e espaços nas extremidades não definidos (ver P2) |
| R8 | Data de nascimento: obrigatória, válida e compatível com **18 anos completos ou mais** na data da reserva | Explícita | RF-20 + seção 4.2 | Fuso horário da "data da reserva", idade máxima e nascidos em 29/02 a investigar (ver P4 e P5) |
| R9 | Quantidade de diárias permitida para reserva: apenas **1, 2 ou 3** | Explícita | Seção 4.2 | |
| R10 | Confirmar a reserva apenas se o rover estiver disponível e o passaporte não possuir outra reserva confirmada | Explícita | RF-21 + seção 4.1 | Cada rover e cada passaporte têm no máximo uma reserva confirmada por vez |
| R11 | Reservas podem ter status `confirmed` ou `cancelled`; reserva cancelada permanece no histórico, deixa de ocupar rover e passaporte e não impede nova reserva | Explícita | Seção 4.1 | Processo de cancelamento não descrito no documento (ver P9) |
| R12 | Impedir confirmações duplicadas enquanto a solicitação estiver sendo processada | Explícita | RF-22 | |
| R13 | Em caso de impedimento, apresentar mensagem explicativa e manter os dados preenchidos | Explícita | RF-23 | Prioridade/exibição quando houver dois impedimentos simultâneos não definida (ver P6) |
| R14 | Após a confirmação, apresentar o recibo diretamente no totem | Explícita | RF-24 | |
| R15 | A diária registrada na confirmação permanece vinculada à reserva, mesmo que o preço do rover seja alterado depois | Explícita | Seção 4.1 | Alteração de preço *durante* o preenchimento antes de confirmar vai para P7 |
| R16 | Em disputa simultânea pelo mesmo rover ou mesmo passaporte, apenas uma reserva é confirmada e a outra é recusada | Derivável | RF-21 + RF-23 + seção 4.1 | Única conclusão coerente com "no máximo uma reserva confirmada por vez" e verificação no momento de registrar |
| R17 | Datas inexistentes no calendário (ex.: 31/02/2000 ou 29/02 em ano não bissexto) são recusadas como data de nascimento inválida | Derivável | Seção 4.2 | Decorre diretamente da exigência de data "válida" |
| R18 | Espaços nas extremidades no cadastro de nome e passaporte são desconsiderados ou contam no tamanho? | A investigar | RF-34, seção 4.2 | Já citado em *Pontos para revisão* (ver P2) |
| R19 | Preservação dos dados preenchidos ao voltar para a etapa "Diárias" e retornar a "Seus dados" | A investigar | Jornada 2.1 | Ver P8 |
| R20 | Oferta de retorno ao catálogo quando o impedimento na confirmação é indisponibilidade do rover | A investigar | RF-15, RF-23 | Ver P6 |

### Ambiguidades, lacunas e contradições

- **Espaços nas extremidades (RF-34 vs seção 4.2):** explicitado para a busca, ausente para o preenchimento da reserva (já apontado em *Pontos para revisão*).
- **Regras de composição dos dados (seção 4.2):** não especifica caracteres aceitos em nome e passaporte, nem a definição exata de "formato válido" para e-mail.
- **Data da reserva e idade mínima (RF-20):** não define o fuso horário utilizado, nem se existe idade máxima / limite para datas muito antigas, nem como tratar aniversário em 29/02 em anos não bissextos.
- **Múltiplos impedimentos simultâneos (RF-21, RF-23):** se o rover estiver ocupado e o passaporte também já tiver reserva confirmada, não está definido se o sistema informa ambos os motivos ou prioriza um deles.
- **Alteração de preço antes de confirmar (seção 4.1):** a regra cobre alteração *após* a confirmação, mas não diz o que ocorre se o preço mudar entre a exibição do resumo e o ato de confirmar.
- **Momento das validações (RF-19):** não especifica se acontecem durante o preenchimento, ao tentar confirmar, ou em ambos os momentos.
- **Origem do status `cancelled`:** não há descrição de como nem por quem uma reserva é cancelada (apontado em *Pontos para revisão*).

---

## 2. Mapa de variantes e técnicas aplicadas

| # | Variante (o que muda o comportamento) | Eixo | Regra de origem | Técnica | Decisão |
|---|---|---|---|---|---|
| V1 | Exibição do resumo da locação antes da confirmação | Estado inicial | R1 | Fluxo principal | Cenário |
| V2 | Formatação de data (DD/MM/AAAA) e passaporte (maiúsculas) | Dados | R3 | Fluxo principal | Cenário |
| V3 | Confirmação com dados válidos, rover disponível e passaporte livre | Estado / Dados | R10, R14 | Tabela de decisão / Fluxo principal | Cenário |
| V4 | Omissão de cada campo obrigatório isoladamente | Dados | R2, R4 | Classes de equivalência | Esquema |
| V5 | Nome completo nos limites: 2, 3, 120 e 121 caracteres | Dados | R5, R4 | Valores-limite | Esquema |
| V6 | Passaporte nos limites: 4, 5, 30 e 31 caracteres | Dados | R7, R4 | Valores-limite | Esquema |
| V7 | E-mail com formato inválido | Dados | R6, R4 | Classe inválida | Cenário |
| V8 | Data de nascimento inexistente no calendário | Dados | R8, R17, R4 | Classe inválida | Cenário (com hipótese) |
| V9 | Idade mínima: 18 anos completos hoje vs 18 anos amanhã | Tempo / Dados | R8, R4 | Valores-limite | Esquema |
| V10 | Erro de validação mantém os demais dados preenchidos para correção | Estado / Comunicação | R4 | Fluxo de exceção | Cenário |
| V11 | Quantidade de diárias fora de 1, 2 ou 3 na tentativa de confirmação | Dados | R9 | Valores-limite | Cenário |
| V12 | Rover disponível + passaporte com reserva confirmada | Estado / Histórico | R10, R13 | Tabela de decisão | Cenário |
| V13 | Rover indisponível + passaporte sem reserva confirmada | Estado / Histórico | R10, R13 | Tabela de decisão | Cenário |
| V14 | Rover com reserva cancelada + passaporte sem reserva confirmada | Estado / Histórico | R11, R10 | Transição de estado | Cenário |
| V15 | Rover disponível + passaporte com reserva cancelada no histórico | Estado / Histórico | R11, R10 | Transição de estado | Cenário |
| V16 | Rover indisponível + passaporte com reserva confirmada simultaneamente | Combinação | R10, R13 | Tabela de decisão | Investigar (P6) |
| V17 | Confirmação acionada repetidamente durante processamento | Repetição / Ordem | R12 | Fluxo de exceção | Cenário |
| V18 | Concorrência: dois clientes confirmando o mesmo rover ao mesmo tempo | Concorrência | R16, R10, R13 | Concorrência | Cenário |
| V19 | Concorrência: mesmo passaporte tentando duas confirmações simultâneas | Concorrência | R16, R10, R13 | Concorrência | Descartada: verifica a mesma regra de unicidade sob concorrência de V18 (apenas muda a chave) — avaliar em automação |
| V20 | Alteração posterior do preço do rover não muda reserva já confirmada | Antes e depois | R15 | Heurística antes e depois | Coberto em `recibo.md` (onde o cliente observa o valor preservado) |
| V21 | Nome de 50 caracteres (meio da faixa válida) | Dados | R5 | Classe válida | Descartada: coberto pela faixa válida de V3 |
| V22 | Momento da validação, caracteres especiais, trim, fuso horário, 29/02, alteração de preço durante confirmação, retorno a Diárias | Diversos | sem regra definida | | Investigar (P1 a P9) |

### Tabela de decisão — Condições de confirmação

| Rover disponível | Passaporte com reserva confirmada | Resultado esperado |
|---|---|---|
| Sim | Não | Reserva confirmada e exibição do recibo (V3) |
| Sim | Sim | Reserva recusada, explicação e dados mantidos (V12) |
| Não | Não | Reserva recusada, explicação e dados mantidos (V13) |
| Não | Sim | **A investigar** — qual motivo exibir ou se exibe ambos (P6) |

### Técnicas aplicadas

- **Valores-limite:** aplicados a nome completo (2, 3, 120, 121), passaporte (4, 5, 30, 31), idade mínima (completa 18 anos hoje vs amanhã) e quantidade de diárias (fora de 1–3).
- **Classes de equivalência:** campos obrigatórios omitidos, e-mail inválido, data inexistente no calendário.
- **Tabela de decisão:** combinação entre disponibilidade do rover e existência de reserva confirmada para o passaporte (incluindo combinação indefinida registrada como P6).
- **Transição de estados / histórico:** reservas anteriores canceladas deixando de bloquear o rover e o passaporte.
- **Repetição e concorrência:** cliques/envios duplicados durante processamento (RF-22) e disputa simultânea pelo mesmo rover (V18).

---

## 3. Especificação em Gherkin declarativo

**Funcionalidade:** Identificação do cliente e confirmação da reserva  
**Como** cliente que escolheu um rover e a quantidade de diárias, **eu quero** conferir o resumo da locação, informar meus dados pessoais e confirmar a reserva, **para que** minha locação seja registrada e eu receba o recibo no totem.

### Resumo, apresentação e caminho principal

**Cenário:** Apresentar o resumo da locação antes da confirmação  
*Regra de origem: R1*  
**Dado** que eu escolhi o rover Selene Light por 2 diárias com diária de USD 100,00  
**Quando** eu acesso a etapa de identificação e confirmação  
**Então** eu devo ver o resumo da locação com o rover Selene Light, 2 diárias, valor por diária de USD 100,00 e total de USD 200,00

**Cenário:** Apresentar data de nascimento em DD/MM/AAAA e passaporte em letras maiúsculas  
*Regra de origem: R3, R7*  
**Dado** que estou na etapa de identificação e confirmação  
**Quando** eu informo meu passaporte como `ab12345` e minha data de nascimento como 15 de maio de 1995  
**Então** o passaporte deve ser apresentado e tratado em letras maiúsculas como `AB12345`  
**E** a data de nascimento deve ser apresentada no formato `15/05/1995`

**Cenário:** Confirmar a reserva quando dados, rover e passaporte atendem às condições  
*Regra de origem: R10, R14*  
**Dado** que estou na etapa de identificação e confirmação para um rover disponível por 2 diárias  
**E** meu passaporte não possui outra reserva confirmada  
**Quando** eu confirmo a reserva com dados válidos e idade de 18 anos completos ou mais  
**Então** a reserva deve ser confirmada  
**E** eu devo ver o recibo da reserva diretamente no totem

### Validação dos dados do cliente

**Esquema do Cenário:** Exigir o preenchimento de todos os dados obrigatórios  
*Regra de origem: R2, R4*  
**Dado** que estou na etapa de identificação e confirmação para um rover disponível  
**Quando** eu tento confirmar a reserva sem informar <dado_ausente> e com os demais dados válidos  
**Então** a reserva não deve ser confirmada  
**E** eu devo ser informado de que <dado_ausente> é obrigatório

**Exemplos:**

| dado_ausente |
|---|
| nome completo |
| e-mail |
| passaporte |
| data de nascimento |

**Esquema do Cenário:** Validar o tamanho mínimo e máximo do nome completo  
*Regra de origem: R5, R4*  
**Dado** que estou na etapa de identificação e confirmação para um rover disponível  
**Quando** eu tento confirmar a reserva com um nome completo de <tamanho> caracteres e os demais dados válidos  
**Então** o resultado da validação do nome completo deve ser <resultado>

**Exemplos:**

| tamanho | resultado |
|---|---|
| 2 | recusado com indicação de erro |
| 3 | aceito |
| 120 | aceito |
| 121 | recusado com indicação de erro |

**Esquema do Cenário:** Validar o tamanho mínimo e máximo do passaporte  
*Regra de origem: R7, R4*  
**Dado** que estou na etapa de identificação e confirmação para um rover disponível  
**Quando** eu tento confirmar a reserva com um passaporte de <tamanho> caracteres e os demais dados válidos  
**Então** o resultado da validação do passaporte deve ser <resultado>

**Exemplos:**

| tamanho | resultado |
|---|---|
| 4 | recusado com indicação de erro |
| 5 | aceito |
| 30 | aceito |
| 31 | recusado com indicação de erro |

**Cenário:** Recusar e-mail em formato inválido  
*Regra de origem: R6, R4*  
**Dado** que estou na etapa de identificação e confirmação para um rover disponível  
**Quando** eu tento confirmar a reserva com um e-mail em formato inválido e os demais dados válidos  
**Então** a reserva não deve ser confirmada  
**E** eu devo ser informado de que o e-mail é inválido

**Esquema do Cenário:** Exigir idade mínima de 18 anos completos na data da reserva  
*Regra de origem: R8, R4*  
**Dado** que estou na etapa de identificação e confirmação para um rover disponível  
**Quando** eu tento confirmar a reserva informando uma data de nascimento em que <situacao_idade>  
**Então** o resultado da verificação de idade deve ser <resultado>

**Exemplos:**

| situacao_idade | resultado |
|---|---|
| eu completo 18 anos exatamente na data da reserva | aceito |
| eu completo 18 anos no dia seguinte à data da reserva | recusado com indicação de idade mínima de 18 anos |

**Cenário:** Preservar os demais dados preenchidos quando há erro de validação  
*Regra de origem: R4*  
**Dado** que estou na etapa de identificação e confirmação para um rover disponível  
**Quando** eu tento confirmar a reserva com nome completo, passaporte e data de nascimento válidos e e-mail inválido  
**Então** eu devo ser informado de que o e-mail está incorreto  
**E** os dados de nome completo, passaporte e data de nascimento que informei devem permanecer preenchidos para correção

**Cenário:** Impedir reserva com quantidade de diárias fora de 1, 2 ou 3  
*Regra de origem: R9, R13*  
**Dado** que existe uma tentativa de confirmação com 4 diárias para um rover disponível e dados válidos  
**Quando** o sistema valida as condições da reserva  
**Então** a reserva não deve ser confirmada  
**E** eu devo ser informado do impedimento

### Condições de disponibilidade, histórico e duplicidade

**Cenário:** Recusar confirmação quando o passaporte já possui outra reserva confirmada  
*Regra de origem: R10, R13*  
**Dado** que estou na etapa de identificação e confirmação para um rover disponível  
**E** o passaporte que vou informar já possui uma reserva confirmada  
**Quando** eu tento confirmar a reserva com dados válidos  
**Então** a reserva não deve ser confirmada  
**E** eu devo ser informado do motivo do impedimento  
**E** os dados que informei devem permanecer preenchidos

**Cenário:** Recusar confirmação quando o rover não está mais disponível  
*Regra de origem: R10, R13*  
**Dado** que estou na etapa de identificação e confirmação para um rover que deixou de estar disponível  
**Quando** eu tento confirmar a reserva com dados válidos e passaporte sem outra reserva confirmada  
**Então** a reserva não deve ser confirmada  
**E** eu devo ser informado do motivo do impedimento  
**E** os dados que informei devem permanecer preenchidos

**Cenário:** Permitir nova reserva para rover cuja reserva anterior foi cancelada  
*Regra de origem: R11, R10*  
**Dado** que um rover possui apenas reservas anteriores canceladas no histórico  
**E** meu passaporte não possui outra reserva confirmada  
**Quando** eu confirmo a reserva desse rover com dados válidos  
**Então** a reserva deve ser confirmada  
**E** o histórico cancelado não deve impedir a nova reserva

**Cenário:** Permitir nova reserva para passaporte cuja reserva anterior foi cancelada  
*Regra de origem: R11, R10*  
**Dado** que existe um rover disponível  
**E** meu passaporte possui apenas reservas anteriores canceladas no histórico  
**Quando** eu confirmo a reserva desse rover com dados válidos  
**Então** a reserva deve ser confirmada  
**E** o histórico cancelado não deve impedir a nova reserva

**Cenário:** Impedir confirmações duplicadas enquanto a solicitação está em processamento  
*Regra de origem: R12*  
**Dado** que estou na etapa de identificação e confirmação para um rover disponível com dados válidos  
**E** minha solicitação de confirmação já está sendo processada  
**Quando** eu tento confirmar a reserva novamente antes da conclusão  
**Então** uma segunda reserva não deve ser criada  
**E** apenas uma confirmação deve ser registrada

### Concorrência e hipóteses

**Cenário:** Confirmar apenas uma reserva em disputa simultânea pelo mesmo rover  
*Regra de origem: R16, R10, R13*  
*Hipótese a validar: como cada rover admite no máximo uma reserva confirmada por vez, a segunda confirmação concorrente é recusada com explicação e dados mantidos*  
**Dado** que eu e outro cliente estamos confirmando o mesmo rover disponível ao mesmo tempo, com passaportes distintos e válidos  
**Quando** ambos confirmamos a reserva simultaneamente  
**Então** apenas uma das reservas deve ser confirmada  
**E** o cliente cuja confirmação foi recusada deve ser informado do motivo e manter os dados preenchidos

**Cenário:** Recusar data de nascimento inexistente no calendário  
*Regra de origem: R17, R8, R4*  
*Hipótese a validar: datas inexistentes no calendário são tratadas como data de nascimento inválida*  
**Dado** que estou na etapa de identificação e confirmação para um rover disponível  
**Quando** eu tento confirmar a reserva informando `31/02/2000` como data de nascimento e os demais dados válidos  
**Então** a reserva não deve ser confirmada  
**E** eu devo ser informado de que a data de nascimento é inválida

### Rastreabilidade

| Regra | Cenários |
|---|---|
| R1 (RF-16) | Apresentar o resumo da locação antes da confirmação |
| R2 (RF-17) | Exigir o preenchimento de todos os dados obrigatórios |
| R3 (RF-18) | Apresentar data de nascimento em DD/MM/AAAA e passaporte em letras maiúsculas |
| R4 (RF-19) | Exigir o preenchimento de todos os dados obrigatórios; Validar o tamanho mínimo e máximo do nome completo; Validar o tamanho mínimo e máximo do passaporte; Recusar e-mail em formato inválido; Exigir idade mínima de 18 anos completos na data da reserva; Preservar os demais dados preenchidos quando há erro de validação |
| R5 (seção 4.2) | Validar o tamanho mínimo e máximo do nome completo (detalhes em P2) |
| R6 (seção 4.2) | Recusar e-mail em formato inválido (critério em P3) |
| R7 (seção 4.2) | Apresentar data de nascimento em DD/MM/AAAA e passaporte em letras maiúsculas; Validar o tamanho mínimo e máximo do passaporte (detalhes em P2) |
| R8 (RF-20, seção 4.2) | Exigir idade mínima de 18 anos completos na data da reserva; Recusar data de nascimento inexistente no calendário (fuso e 29/02 em P4 e P5) |
| R9 (seção 4.2) | Impedir reserva com quantidade de diárias fora de 1, 2 ou 3 |
| R10 (RF-21, seção 4.1) | Confirmar a reserva quando dados, rover e passaporte atendem às condições; Recusar confirmação quando o passaporte já possui outra reserva confirmada; Recusar confirmação quando o rover não está mais disponível |
| R11 (seção 4.1) | Permitir nova reserva para rover cuja reserva anterior foi cancelada; Permitir nova reserva para passaporte cuja reserva anterior foi cancelada (origem do cancelamento em P9) |
| R12 (RF-22) | Impedir confirmações duplicadas enquanto a solicitação está em processamento |
| R13 (RF-23) | Recusar confirmação quando o passaporte já possui outra reserva confirmada; Recusar confirmação quando o rover não está mais disponível (múltiplos impedimentos em P6) |
| R14 (RF-24) | Confirmar a reserva quando dados, rover e passaporte atendem às condições |
| R15 (seção 4.1) | Coberto em `recibo.md` (alteração antes da confirmação em P7) |
| R16 (derivável) | Confirmar apenas uma reserva em disputa simultânea pelo mesmo rover |
| R17 (derivável) | Recusar data de nascimento inexistente no calendário |
| R18, R19, R20 | Pendentes (ver P2, P6 e P8) |

---

## 4. Perguntas para os Três Amigos

| # | Pergunta ou hipótese | Por que importa | Regra ou variante relacionada | Quem decide |
|---|---|---|---|---|
| P1 | As validações de formato e obrigatoriedade acontecem enquanto o cliente preenche cada dado, ao tentar confirmar, ou nos dois momentos? | Define a experiência de erro no totem | R4, V22 | Produto |
| P2 | No cadastro de reserva, espaços nas extremidades são removidos antes de validar os limites de nome (3–120) e passaporte (5–30)? Quais caracteres são aceitos (ex.: acentos/hífen no nome, apenas letras e dígitos no passaporte)? | Já apontado em *Pontos para revisão*; evita aceitar nomes em branco ou passaportes malformados | R5, R7, R18, V22 | Produto e DEV |
| P3 | Qual critério exato define um e-mail com "formato válido" (ex.: exigência de domínio com extensão, limite máximo de caracteres, acentos)? | Define as classes inválidas de e-mail | R6, V22 | Produto e DEV |
| P4 | Qual fuso horário define "a data da reserva" usada para calcular os 18 anos completos e registrar a data/hora do recibo? | Evita divergência na virada do dia para quem completa 18 anos | R8, V22 | Produto e DEV |
| P5 | Como tratar quem nasceu em **29/02** de ano bissexto ao verificar 18 anos em um ano não bissexto (28/02 ou 01/03)? E existe idade máxima / data mais antiga aceita? | Define casos-limite de calendário | R8, V22 | Produto |
| P6 | Se o rover estiver indisponível **e** o passaporte já possuir reserva confirmada ao mesmo tempo, o sistema informa os dois motivos ou apenas um (e qual tem prioridade)? Além disso, quando o impedimento é rover indisponível, deve oferecer retorno direto ao catálogo (como em RF-15)? | Define a tabela de decisão completa e a recuperação do fluxo | R13, R20, V16 | Produto |
| P7 | Se o preço do rover for alterado entre a exibição do resumo e o momento exato da confirmação, qual valor é cobrado na reserva e o cliente é avisado antes de confirmar? | Previne cobrança inesperada na retirada | R15, V22 | Produto |
| P8 | Se o cliente voltar da etapa "Seus dados" para "Diárias" antes de confirmar, os dados pessoais já preenchidos permanecem preservados ou são descartados? | Impacta a usabilidade da navegação livre antes da confirmação | R19, V22 | Produto |
| P9 | Como e por quem uma reserva passa para o status `cancelled` (já apontado em *Pontos para revisão*)? | Define se haverá fluxo adicional de cancelamento a especificar | R11, V22 | Produto |

### Cenários que dependem das respostas

- P2 → adicionar cenários de nomes/passaportes apenas com espaços e caracteres não permitidos.
- P3 → expandir cenários de e-mail inválido conforme o critério acordado.
- P5 → adicionar cenário de aniversário em 29/02 e limite máximo de idade, se houver.
- P6 → completar a linha restante da tabela de decisão (rover indisponível + passaporte com reserva confirmada).
- P7 → adicionar cenário de alteração de preço entre resumo e confirmação.
- P8 → adicionar cenário de ida e volta entre "Seus dados" e "Diárias".
