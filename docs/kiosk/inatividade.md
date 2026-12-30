# Especificação: Continuidade, progresso e inatividade

**Origem:** `docs/requirements.md` — seções 3.7 (RF-39 a RF-46) e *Pontos para revisão*.

---

## 1. Análise dos artefatos

### Resumo

- **Objetivo de negócio:** orientar o cliente ao longo das quatro etapas da reserva, permitir recomeçar a navegação com segurança, encerrar atendimentos abandonados por inatividade sem manter dados não confirmados expostos no totem, respeitar as exceções da tela inicial e do recibo, e oferecer recuperação em caso de erro que impeça a continuidade.
- **Atores e perfis:** cliente (único ator de negócio, sem login).
- **Artefatos analisados:** `docs/requirements.md` (RF-39 a RF-46 e *Pontos para revisão*).

### Regras identificadas

| # | Regra ou informação | Classe | Origem | Observação |
|---|---|---|---|---|
| R1 | Apresentar as quatro etapas da reserva: **Rover**, **Diárias**, **Seus dados** e **Recibo**, indicando o progresso | Explícita | RF-39 | Não diz se as etapas permitem retorno direto por toque nem se há indicador equivalente na consulta (ver P1) |
| R2 | Disponibilizar a opção **“Recomeçar”** durante a navegação, exceto na exibição do recibo | Explícita | RF-40 | Não diz se pede confirmação antes de descartar dados nem se vale para tela inicial e recibo da consulta (ver P2 e P3) |
| R3 | Após **75 segundos sem interação**, perguntar **“Ainda está aí?”** e iniciar uma contagem de **15 segundos** | Explícita | RF-41 | Definição do que zera a contagem e aplicação na consulta/telas de erro em aberto (ver P4 e P5) |
| R4 | Durante a contagem de 15 segundos, permitir que o cliente retome o atendimento ou recomece imediatamente | Explícita | RF-42 | Comportamento ao tocar fora do aviso não definido (ver P6) |
| R5 | Sem resposta ao fim da contagem de 15 segundos, retornar ao início e descartar os dados ainda não confirmados | Explícita | RF-43 | |
| R6 | Não aplicar a contagem de inatividade à tela inicial; no recibo da confirmação, aplicar a contagem própria de 60 segundos | Explícita | RF-44 | Aplicação no recibo da consulta em aberto (ver `consulta.md`) |
| R7 | Em caso de erro que impeça a continuidade, explicar o problema e oferecer opções para tentar novamente ou voltar ao início | Explícita | RF-45 | Preservação de dados ao tentar novamente e vigência da inatividade em aberto (ver P7 e P5) |
| R8 | Experiência em **português brasileiro** e em layout vertical, adequado ao uso por toque | Explícita | RF-46 | Critério não testável diretamente como cenário funcional único (ver seção abaixo) |
| R9 | Ao retomar o atendimento durante os 15 segundos, a etapa atual e os dados preenchidos são preservados e o ciclo de 75 segundos sem interação reinicia | Derivável | RF-41, RF-42, RF-43 | Única interpretação coerente com "retome o atendimento" (oposto a "recomece imediatamente" e "descartar os dados") |
| R10 | Ao acionar **“Recomeçar”** (durante a navegação ou no aviso de inatividade), o cliente volta à tela inicial e os dados não confirmados são descartados | Derivável | RF-40, RF-42, RF-43 | Totem compartilhado sem login |
| R11 | Antes de completar 75 segundos sem interação (ex.: 74 segundos), o aviso **“Ainda está aí?”** não deve aparecer | Derivável | RF-41 | Decorre diretamente de "após 75 segundos sem interação" |

### Ambiguidades, lacunas e contradições

- **Definição de "interação" (RF-41):** não lista quais gestos ou ações reiniciam o contador de 75 segundos (toque, digitação, rolagem).
- **Aplicação na jornada de consulta (RF-41, RF-44):** RF-44 exclui apenas a tela inicial e o recibo; não deixa explícito se a tela de identificação da consulta e o resultado **“Nenhuma reserva encontrada”** seguem a regra de 75s + 15s (além da dúvida já aberta sobre o recibo da consulta).
- **Ação **“Recomeçar”** (RF-40):** não especifica se descarta os dados imediatamente ou pede confirmação; também não informa explicitamente sobre a tela inicial (deduz-se que não é necessária lá).
- **Indicador de progresso (RF-39):** não diz se o cliente pode navegar tocando diretamente nas etapas anteriores do indicador.
- **Telas de erro (RF-45):** não esclarece se os dados preenchidos antes do erro são preservados ao escolher "tentar novamente", nem se a contagem de inatividade corre durante a tela de erro.
- **Numeração do documento original (*Pontos para revisão*):** seções 2 e 3 compartilham a numeração 3.1 e 3.2 em `docs/requirements.md` (não afeta o comportamento, registrado para correção documental).

### Critérios não testáveis

- **RF-46 (português brasileiro e layout vertical adequado ao uso por toque)** → comportamento observável proposto: validar, em revisão de interface nos tamanhos de tela vertical alvo do totem, que todos os textos visíveis estão em português brasileiro e que todas as ações são acionáveis por toque sem rolagem horizontal nem corte (ver P8).

---

## 2. Mapa de variantes e técnicas aplicadas

| # | Variante (o que muda o comportamento) | Eixo | Regra de origem | Técnica | Decisão |
|---|---|---|---|---|---|
| V1 | Indicador de progresso reflete as 4 etapas da reserva (Rover, Diárias, Seus dados, Recibo) | Estado / Fluxo | R1 | Esquema / Transição de estado | Esquema |
| V2 | Opção **“Recomeçar”** disponível durante a navegação e ausente no recibo | Estado | R2 | Transição de estado / Restrição | Cenário (ausência no recibo também coberta em `recibo.md`) |
| V3 | Acionar **“Recomeçar”** volta à tela inicial e descarta dados não confirmados | Fluxo / Desfazer | R2, R10 | Transição de estado | Cenário (com hipótese sobre ausência de confirmação prévia em P2) |
| V4 | 74 segundos sem interação não exibem aviso | Tempo | R11, R3 | Valor-limite (abaixo) | Cenário (com hipótese) |
| V5 | 75 segundos sem interação exibem **“Ainda está aí?”** e iniciam contagem de 15 segundos | Tempo | R3 | Valor-limite | Cenário |
| V6 | Interação antes de 75 segundos evita o aviso | Tempo | R3 | Fluxo alternativo | Cenário |
| V7 | Retomar atendimento durante os 15 segundos preserva etapa e dados e reinicia contagem | Tempo / Estado | R4, R9 | Transição de estado | Cenário (com hipótese) |
| V8 | Escolher recomeçar imediatamente durante os 15 segundos | Tempo / Fluxo | R4, R10 | Transição de estado | Cenário |
| V9 | Esgotar os 15 segundos sem resposta retorna ao início e descarta dados não confirmados | Tempo / Exceção | R5 | Valor-limite (expiração) | Cenário |
| V10 | Tela inicial não sofre contagem de inatividade após 75 segundos | Tempo / Estado | R6 | Exceção explícita | Cenário |
| V11 | Recibo da confirmação usa 60s e não dispara 75s + 15s | Tempo / Estado | R6 | Exceção explícita | Coberto em `recibo.md` (sem duplicar aqui) |
| V12 | Erro que impede continuidade exibe explicação e opções para tentar novamente ou voltar ao início | Falha / Exceção | R7 | Fluxo de exceção | Cenário |
| V13 | Progressão navegável, confirmação de Recomeçar, definição de interação, alcance na consulta e em erro, toque fora do aviso, dados após tentar novamente, resoluções verticais | Diversos | sem regra definida | | Investigar (P1 a P8) |

### Técnicas aplicadas

- **Valores-limite de tempo:** 74s (sem aviso), 75s (exibe aviso e inicia 15s) e fim dos 15s (encerra e descarta).
- **Transição de estados:** avanço entre as 4 etapas, interrupção via **“Recomeçar”**, retomada durante aviso de inatividade e encerramento por abandono.
- **Fluxos de exceção:** erro que impede continuidade com opções de tentar novamente ou voltar ao início.
- **Exceções de estado:** tela inicial isenta de inatividade (V10) e recibo da confirmação com contagem própria de 60s (referenciado em `recibo.md`).

---

## 3. Especificação em Gherkin declarativo

**Funcionalidade:** Continuidade, progresso e inatividade no totem  
**Como** cliente utilizando o totem Rover Ride, **eu quero** acompanhar em qual etapa estou, poder recomeçar ou recuperar o atendimento em caso de erro e ter sessões abandonadas encerradas automaticamente, **para que** o uso do totem seja claro, seguro e privado.

### Progresso e opção Recomeçar

**Esquema do Cenário:** Indicar o progresso nas quatro etapas da reserva  
*Regra de origem: R1*  
**Dado** que estou na jornada de reserva  
**Quando** eu estou na etapa <etapa_atual>  
**Então** eu devo ver as quatro etapas **Rover**, **Diárias**, **Seus dados** e **Recibo**  
**E** a etapa <etapa_atual> deve estar indicada como meu progresso atual

**Exemplos:**

| etapa_atual |
|---|
| Rover |
| Diárias |
| Seus dados |
| Recibo |

**Cenário:** Disponibilizar a opção Recomeçar durante a navegação da reserva  
*Regra de origem: R2*  
**Dado** que estou em uma etapa da navegação antes do recibo  
**Quando** eu visualizo as opções disponíveis para o atendimento  
**Então** a opção **“Recomeçar”** deve estar disponível

**Cenário:** Descartar dados não confirmados e voltar ao início ao recomeçar  
*Regra de origem: R2, R10*  
*Hipótese a validar: o descarte e o retorno ocorrem ao acionar Recomeçar (sem etapa extra de confirmação — ver P2)*  
**Dado** que estou na etapa **Seus dados** com informações ainda não confirmadas preenchidas  
**Quando** eu escolho **“Recomeçar”**  
**Então** eu devo retornar à tela inicial do totem  
**E** os dados ainda não confirmados devem ser descartados

### Contagem de inatividade

**Cenário:** Manter o atendimento sem aviso antes de completar 75 segundos sem interação  
*Regra de origem: R3, R11*  
*Hipótese a validar: o aviso só aparece ao atingir 75 segundos completos sem interação*  
**Dado** que estou na etapa **Seus dados** da reserva  
**Quando** se passam 74 segundos sem nenhuma interação minha  
**Então** a pergunta **“Ainda está aí?”** não deve ser exibida  
**E** eu devo permanecer na mesma etapa com meus dados preenchidos

**Cenário:** Exibir aviso e contagem de 15 segundos após 75 segundos sem interação  
*Regra de origem: R3*  
**Dado** que estou na etapa **Seus dados** da reserva  
**Quando** se passam 75 segundos sem nenhuma interação minha  
**Então** o sistema deve perguntar **“Ainda está aí?”**  
**E** deve iniciar uma contagem regressiva de **15 segundos**

**Cenário:** Retomar o atendimento durante a contagem preservando a etapa e os dados  
*Regra de origem: R4, R9*  
*Hipótese a validar: retomar o atendimento preserva a etapa e os dados e reinicia a contagem de 75 segundos*  
**Dado** que o aviso **“Ainda está aí?”** está sendo exibido na etapa **Seus dados** com meus dados preenchidos  
**Quando** eu escolho retomar o atendimento antes do fim dos 15 segundos  
**Então** o aviso deve ser encerrado  
**E** eu devo permanecer na etapa **Seus dados** com meus dados preservados  
**E** uma nova contagem de 75 segundos sem interação deve ser iniciada

**Cenário:** Recomeçar imediatamente durante a contagem de inatividade  
*Regra de origem: R4, R10*  
**Dado** que o aviso **“Ainda está aí?”** está sendo exibido na etapa **Seus dados** com dados não confirmados  
**Quando** eu escolho recomeçar imediatamente durante os 15 segundos  
**Então** eu devo retornar à tela inicial do totem  
**E** os dados ainda não confirmados devem ser descartados

**Cenário:** Encerrar automaticamente e descartar dados ao fim dos 15 segundos sem resposta  
*Regra de origem: R5*  
**Dado** que o aviso **“Ainda está aí?”** está sendo exibido na etapa **Seus dados** com dados não confirmados  
**Quando** os 15 segundos se esgotam sem resposta minha  
**Então** eu devo retornar à tela inicial do totem  
**E** os dados ainda não confirmados devem ser descartados

**Cenário:** Não aplicar a contagem de inatividade na tela inicial  
*Regra de origem: R6*  
**Dado** que estou na tela inicial do totem Rover Ride  
**Quando** se passam mais de 75 segundos sem nenhuma interação minha  
**Então** a pergunta **“Ainda está aí?”** não deve ser exibida  
**E** eu devo permanecer na tela inicial

**Cenário:** Evitar o aviso quando há interação antes dos 75 segundos  
*Regra de origem: R3*  
**Dado** que estou na etapa **Seus dados** da reserva  
**Quando** eu interajo com o totem após 40 segundos e depois fico mais 40 segundos sem interação  
**Então** a pergunta **“Ainda está aí?”** não deve ser exibida

### Erro que impede a continuidade

**Cenário:** Explicar o problema e oferecer recuperação em caso de erro de continuidade  
*Regra de origem: R7*  
**Dado** que ocorre um erro de sistema que impede a continuidade do atendimento  
**Quando** o sistema identifica a falha  
**Então** eu devo ver uma explicação do problema  
**E** eu devo ter opções para tentar novamente ou voltar ao início

### Rastreabilidade

| Regra | Cenários |
|---|---|
| R1 (RF-39) | Indicar o progresso nas quatro etapas da reserva (ver P1) |
| R2 (RF-40) | Disponibilizar a opção Recomeçar durante a navegação da reserva; Descartar dados não confirmados e voltar ao início ao recomeçar (ausência no recibo em `recibo.md`; dúvidas em P2 e P3) |
| R3 (RF-41) | Manter o atendimento sem aviso antes de completar 75 segundos sem interação; Exibir aviso e contagem de 15 segundos após 75 segundos sem interação; Evitar o aviso quando há interação antes dos 75 segundos (ver P4 e P5) |
| R4 (RF-42) | Retomar o atendimento durante a contagem preservando a etapa e os dados; Recomeçar imediatamente durante a contagem de inatividade (ver P6) |
| R5 (RF-43) | Encerrar automaticamente e descartar dados ao fim dos 15 segundos sem resposta |
| R6 (RF-44) | Não aplicar a contagem de inatividade na tela inicial (recibo de 60s em `recibo.md`) |
| R7 (RF-45) | Explicar o problema e oferecer recuperação em caso de erro de continuidade (ver P7) |
| R8 (RF-46) | Critério não testável — ver proposta de validação (P8) |
| R9, R10, R11 (deriváveis) | Cenários marcados como hipótese acima |

---

## 4. Perguntas para os Três Amigos

| # | Pergunta ou hipótese | Por que importa | Regra ou variante relacionada | Quem decide |
|---|---|---|---|---|
| P1 | O indicador das quatro etapas (**Rover**, **Diárias**, **Seus dados**, **Recibo**) permite acionar etapas anteriores diretamente para voltar? E existe indicador de progresso na jornada de consulta? | Define se o indicador é apenas visual ou também navegável | R1, V13 | Produto |
| P2 | Ao acionar **“Recomeçar”**, o atendimento volta ao início imediatamente ou pede uma confirmação prévia para evitar perda acidental dos dados? | Define o fluxo da opção **“Recomeçar”** | R2, R10, V3, V13 | Produto |
| P3 | Na tela inicial, a opção **“Recomeçar”** fica oculta (por já estar no início)? | Evita ação redundante na tela inicial | R2, V13 | Produto |
| P4 | Quais ações contam exatamente como "interação" para reiniciar os 75 segundos (toque na tela, digitação, rolagem)? | Define os gatilhos de reset do temporizador | R3, V13 | Produto e DEV |
| P5 | A contagem de inatividade de **75s + 15s** se aplica também à tela de identificação da consulta, ao resultado **“Nenhuma reserva encontrada”** e às telas de erro (RF-45)? | RF-44 exclui apenas tela inicial e recibo; confirma abrangência real | R3, R6, R7, V13 | Produto |
| P6 | Durante o aviso **“Ainda está aí?”**, tocar fora do aviso (em vez de acionar a opção de retomar) também retoma o atendimento? | Define usabilidade no toque do totem | R4, V13 | Produto |
| P7 | Ao escolher "tentar novamente" após um erro que impediu a continuidade (por exemplo, na confirmação), os dados preenchidos são preservados? | Garante boa recuperação de falha | R7, V13 | Produto e DEV |
| P8 | Quais resoluções/proporções de tela vertical do totem precisam ser suportadas e validadas para garantir uso adequado por toque (RF-46)? | Torna RF-46 verificável em QA | R8, V13 | Produto |
| P9 | Documentação: as seções 2 e 3 de `docs/requirements.md` usam ambas a numeração 3.1 e 3.2 (apontado em *Pontos para revisão*). Deseja corrigir para 2.1 e 2.2? | Evita confusão em referências cruzadas | *Pontos para revisão* | Produto |

### Cenários que dependem das respostas

- P1 → adicionar cenário de retorno via indicador de progresso, se permitir navegação direta.
- P2 → ajustar o cenário de **“Recomeçar”** caso exista confirmação prévia antes do descarte.
- P4 → detalhar exemplos de tipos de interação que reiniciam os 75 segundos.
- P5 → adicionar cenários de inatividade para consulta e telas de erro.
- P6 → adicionar cenário de toque fora do aviso de inatividade.
- P7 → verificar preservação dos dados no cenário de tentativa após erro.
