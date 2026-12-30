# Especificação: Escolha das diárias

**Origem:** `docs/requirements.md` — seções 2 (jornada de reserva), 3.3 (RF-10 a RF-15) e 4.1.

---

## 1. Análise dos artefatos

### Resumo

- **Objetivo de negócio:** permitir que o cliente consulte os detalhes completos do rover escolhido, selecione por quantas diárias deseja reservar (1, 2 ou 3) acompanhando o valor total e avance para informar seus dados — ou retorne ao catálogo — tratando casos em que o rover não existe ou não está mais disponível.
- **Atores e perfis:** cliente (único ator de negócio, sem login).
- **Artefatos analisados:** `docs/requirements.md` (RF-10 a RF-15 e seção 4.1).

### Regras identificadas

| # | Regra ou informação | Classe | Origem | Observação |
|---|---|---|---|---|
| R1 | Exibir foto, modelo, descrição e ficha técnica do rover selecionado: lugares, autonomia, tipo de cabine e velocidade máxima | Explícita | RF-10 | |
| R2 | Permitir escolher **1, 2 ou 3 diárias**, apresentando o total correspondente a cada opção | Explícita | RF-11 | |
| R3 | Considerar **1 diária** como escolha inicial quando nenhuma opção válida tiver sido definida | Explícita | RF-12 | Gatilhos além da entrada inicial não estão totalmente claros (ver P1) |
| R4 | Atualizar o resumo financeiro conforme a quantidade de diárias selecionada | Explícita | RF-13 | |
| R5 | O valor total é calculado como diária do rover × número de diárias, em **USD**, com duas casas decimais | Explícita | Seção 4.1 | Arredondamento para diárias fracionárias não definido (ver P2) |
| R6 | A reserva não tem datas de retirada ou devolução e não possui expiração automática | Explícita | Seção 4.1 | |
| R7 | Permitir voltar ao catálogo ou continuar para o preenchimento dos dados | Explícita | RF-14 | |
| R8 | Informar quando o rover não existir ou não estiver mais disponível, oferecendo retorno ao catálogo ou ao início | Explícita | RF-15 | Momento da detecção de perda de disponibilidade durante a permanência nesta etapa não definido (ver P3) |
| R9 | Comportamento da seleção de diárias ao voltar para o catálogo e escolher outro rover (ou retornar de "Seus dados") | A investigar | RF-12, RF-14 | Ver P1 |
| R10 | Exibição da informação de "Pagamento na retirada" já nesta etapa ou apenas no recibo | A investigar | RF-13, RF-27 | Ver P4 |
| R11 | Arredondamento quando o valor da diária tiver mais de duas casas decimais | A investigar | Seção 4.1 | Ver P2 |

### Ambiguidades, lacunas e contradições

- **Quando "nenhuma opção válida tiver sido definida" (RF-12):** não especifica se voltar da etapa "Seus dados" para "Diárias" preserva a escolha anterior ou reinicia para 1 diária, nem como o sistema reage se receber uma opção inválida diretamente (ex.: 0 ou 4 diárias).
- **Perda de disponibilidade durante a escolha (RF-15 e RF-21):** não fica claro se, caso outro cliente reserve o rover enquanto eu estou escolhendo as diárias, o aviso aparece imediatamente, ao avançar para "Seus dados" ou somente na confirmação.
- **Pagamento na retirada:** explicitado no recibo (RF-27) e nas condições gerais (seção 4.1), mas não mencionado na etapa de diárias.
- **Formatação/arredondamento:** seção 4.1 exige duas casas decimais em USD, sem informar regra de arredondamento caso o preço base tenha frações menores que um centavo.

---

## 2. Mapa de variantes e técnicas aplicadas

| # | Variante (o que muda o comportamento) | Eixo | Regra de origem | Técnica | Decisão |
|---|---|---|---|---|---|
| V1 | Exibição da ficha técnica e detalhes do rover selecionado | Estado inicial | R1 | Fluxo principal | Cenário |
| V2 | Escolha inicial padrão de 1 diária | Estado inicial | R3 | Fluxo principal | Cenário |
| V3 | Totais apresentados para 1, 2 e 3 diárias (incluindo valor com centavos) | Dados | R2, R5 | Valores-limite / Esquema | Esquema |
| V4 | Alteração da quantidade de diárias atualiza o resumo financeiro | Ordem / Estado | R4, R5 | Transição de estado | Cenário |
| V5 | Ausência de datas de retirada/devolução na escolha | Dados | R6 | Regra de domínio | Cenário |
| V6 | Voltar ao catálogo | Fluxo | R7 | Fluxo alternativo | Cenário |
| V7 | Avançar para preenchimento dos dados com a opção escolhida | Fluxo | R7 | Fluxo principal | Cenário |
| V8 | Acessar escolha de diárias para um rover que não existe | Exceção | R8 | Classe inválida | Cenário |
| V9 | Acessar escolha de diárias para um rover que não está mais disponível | Estado / Exceção | R8 | Classe inválida / Concorrência | Cenário |
| V10 | Tentar escolher 0 ou 4 diárias | Dados | R2, R3 | Valores-limite | Coberto na validação de reserva (`dados-e-confirmacao.md`); comportamento de fallback na etapa de diárias em P1 |
| V11 | Voltar de "Seus dados" ou do catálogo: preserva ou reinicia para 1 diária? | Ordem / Estado | sem regra definida | | Investigar (P1) |
| V12 | Arredondamento para diária com fração de centavo | Dados | sem regra definida | | Investigar (P2) |
| V13 | Momento em que a perda de disponibilidade é detectada | Concorrência / Tempo | sem regra definida | | Investigar (P3) |
| V14 | Exibição de "Pagamento na retirada" nesta etapa | Comunicação | sem regra definida | | Investigar (P4) |

### Técnicas aplicadas

- **Classes de equivalência:** opções válidas (1, 2 e 3 diárias) e estados inválidos do rover (inexistente e indisponível).
- **Valores-limite:** fronteiras de quantidade de diárias (1 e 3) e valor com centavos no cálculo com duas casas decimais (ex.: USD 99,95).
- **Transição de estados:** alteração da quantidade selecionada atualizando o resumo financeiro; navegação para trás (catálogo) e para frente (Seus dados).
- **Fluxos alternativos e de exceção:** rover inexistente e rover que deixou de estar disponível, com retorno ao catálogo ou ao início.

---

## 3. Especificação em Gherkin declarativo

**Funcionalidade:** Escolha das diárias  
**Como** cliente que selecionou um rover disponível, **eu quero** consultar sua ficha técnica e escolher entre 1, 2 ou 3 diárias vendo o valor total, **para que** eu decida o período e siga para confirmar a reserva.

### Caminho principal

**Cenário:** Exibir foto, descrição e ficha técnica do rover selecionado  
*Regra de origem: R1*  
**Dado** que eu selecionei um rover disponível no catálogo  
**Quando** eu acesso a etapa de escolha das diárias desse rover  
**Então** eu devo ver a foto, o modelo e a descrição do rover  
**E** eu devo ver sua ficha técnica com lugares, autonomia, tipo de cabine e velocidade máxima

**Cenário:** Iniciar com 1 diária selecionada quando nenhuma opção válida foi definida  
*Regra de origem: R3*  
**Dado** que eu não tenho nenhuma opção válida de diárias definida para o rover selecionado  
**Quando** eu acesso a etapa de escolha das diárias  
**Então** a escolha inicial deve ser de **1 diária**  
**E** o resumo financeiro deve refletir o valor de 1 diária

**Esquema do Cenário:** Calcular e apresentar o total correspondente para cada opção de diária  
*Regra de origem: R2, R5*  
**Dado** que o rover selecionado tem valor de diária de <diaria>  
**Quando** eu consulto as opções de 1, 2 e 3 diárias  
**Então** eu devo ver apenas as opções de 1, 2 e 3 diárias  
**E** a opção de <quantidade> deve apresentar o valor total de <total>

**Exemplos:**

| diaria | quantidade | total |
|---|---|---|
| USD 100,00 | 1 diária | USD 100,00 |
| USD 100,00 | 2 diárias | USD 200,00 |
| USD 100,00 | 3 diárias | USD 300,00 |
| USD 99,95 | 3 diárias | USD 299,85 |

**Cenário:** Atualizar o resumo financeiro ao alterar a quantidade de diárias  
*Regra de origem: R4, R5*  
**Dado** que estou na etapa de escolha das diárias de um rover com diária de USD 120,00  
**E** a opção atual selecionada é de 1 diária  
**Quando** eu altero minha escolha para 3 diárias  
**Então** o resumo financeiro deve ser atualizado para 3 diárias e total de USD 360,00

**Cenário:** Realizar a escolha de diárias sem exigir datas de retirada ou devolução  
*Regra de origem: R6*  
**Dado** que estou na etapa de escolha das diárias de um rover disponível  
**Quando** eu consulto as condições para selecionar as diárias  
**Então** a escolha deve ser definida apenas pela quantidade de diárias, sem datas de retirada ou devolução  
**E** não deve ser indicada expiração automática para a reserva

### Navegação

**Cenário:** Avançar para o preenchimento dos dados após escolher as diárias  
*Regra de origem: R7*  
**Dado** que estou na etapa de escolha das diárias de um rover disponível  
**E** eu escolhi 2 diárias  
**Quando** eu opto por continuar  
**Então** eu devo avançar para a etapa de preenchimento dos meus dados mantendo o rover e as 2 diárias selecionadas

**Cenário:** Retornar ao catálogo a partir da escolha das diárias  
*Regra de origem: R7*  
**Dado** que estou na etapa de escolha das diárias de um rover disponível  
**Quando** eu opto por voltar  
**Então** eu devo retornar ao catálogo de rovers

### Exceções

**Cenário:** Informar quando o rover selecionado não existe  
*Regra de origem: R8*  
**Dado** que a etapa de escolha das diárias é acessada para um rover que não existe  
**Quando** o sistema verifica o rover  
**Então** eu devo ser informado de que o rover não existe  
**E** eu devo ter opções para retornar ao catálogo ou ao início

**Cenário:** Informar quando o rover selecionado não está mais disponível  
*Regra de origem: R8*  
**Dado** que a etapa de escolha das diárias é acessada para um rover que deixou de estar disponível  
**Quando** o sistema verifica a disponibilidade do rover  
**Então** eu devo ser informado de que o rover não está mais disponível  
**E** eu devo ter opções para retornar ao catálogo ou ao início

### Rastreabilidade

| Regra | Cenários |
|---|---|
| R1 (RF-10) | Exibir foto, descrição e ficha técnica do rover selecionado |
| R2 (RF-11) | Calcular e apresentar o total correspondente para cada opção de diária |
| R3 (RF-12) | Iniciar com 1 diária selecionada quando nenhuma opção válida foi definida (ver P1) |
| R4 (RF-13) | Atualizar o resumo financeiro ao alterar a quantidade de diárias |
| R5 (seção 4.1) | Calcular e apresentar o total correspondente para cada opção de diária; Atualizar o resumo financeiro ao alterar a quantidade de diárias (arredondamento em P2) |
| R6 (seção 4.1) | Realizar a escolha de diárias sem exigir datas de retirada ou devolução |
| R7 (RF-14) | Avançar para o preenchimento dos dados após escolher as diárias; Retornar ao catálogo a partir da escolha das diárias |
| R8 (RF-15) | Informar quando o rover selecionado não existe; Informar quando o rover selecionado não está mais disponível (momento da detecção em P3) |
| R9 | Pendente (ver P1) |
| R10 | Pendente (ver P4) |
| R11 | Pendente (ver P2) |

---

## 4. Perguntas para os Três Amigos

| # | Pergunta ou hipótese | Por que importa | Regra ou variante relacionada | Quem decide |
|---|---|---|---|---|
| P1 | Quando volto de "Seus dados" para "Diárias" (ou volto ao catálogo e escolho outro rover), a quantidade de diárias anteriormente selecionada é preservada ou reiniciada para 1 diária? E se o sistema receber uma opção inválida (ex.: 0 ou 4 diárias) ao entrar nesta etapa, ele assume 1 diária automaticamente ou exibe erro? | Esclarece o escopo exato de RF-12 ("quando nenhuma opção válida tiver sido definida") | R3, R9, V10, V11 | Produto |
| P2 | O valor da diária cadastrado pode ter mais de duas casas decimais? Se sim, qual regra de arredondamento deve ser aplicada ao total? | Define a precisão do cálculo financeiro | R5, R11, V12 | Produto e DEV |
| P3 | Se outro cliente confirmar a reserva do rover enquanto eu já estou na etapa de escolha das diárias, o aviso de indisponibilidade deve aparecer imediatamente, ao avançar para "Seus dados", ou apenas na confirmação (RF-21)? | Define o momento da validação de disponibilidade | R8, V13 | Produto e DEV |
| P4 | A informação **“Pagamento na retirada”** deve aparecer também no resumo financeiro da etapa de diárias, ou apenas no recibo (RF-27)? | Evita surpresa para o cliente antes da confirmação | R10, V14 | Produto |

### Cenários que dependem das respostas

- P1 → adicionar cenário de retorno de "Seus dados" e de entrada com opção inválida de diárias.
- P2 → incluir exemplo de arredondamento no esquema de cálculo, se aplicável.
- P3 → adicionar cenário de perda de disponibilidade durante a navegação na etapa de diárias.
- P4 → atualizar os cenários de resumo financeiro para incluir ou confirmar a ausência da informação de pagamento.
