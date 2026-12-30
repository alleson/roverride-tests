# Especificação: Catálogo de rovers (e tela inicial)

**Origem:** `docs/requirements.md` — seções 1, 2 (jornada de reserva), 3.1 (RF-01 a RF-03), 3.2 (RF-04 a RF-09) e 4.1.

---

## 1. Análise dos artefatos

### Resumo

- **Objetivo de negócio:** apresentar a identidade do totem Rover Ride, dar acesso às duas jornadas principais (locação e consulta) e permitir que o cliente visualize a frota cadastrada, identifique modelos disponíveis e selecione um rover disponível para alugar.
- **Atores e perfis:** cliente (único ator de negócio, sem login, atendimento direto no totem).
- **Artefatos analisados:** `docs/requirements.md` (RF-01 a RF-09 e seção 4.1).

### Regras identificadas

| # | Regra ou informação | Classe | Origem | Observação |
|---|---|---|---|---|
| R1 | A tela inicial apresenta a identidade **Rover Ride**, uma imagem de destaque e o slogan **“A Lua é grande demais para ir a pé.”** | Explícita | RF-01 | Textos exatos definidos |
| R2 | A tela inicial permite iniciar a locação pela ação **“Quero alugar um Rover”** | Explícita | RF-02 | Leva ao catálogo de rovers (jornada de reserva) |
| R3 | A tela inicial permite acessar a consulta pela ação **“Consultar minha reserva”** | Explícita | RF-03 | Leva à jornada de consulta |
| R4 | O catálogo exibe todos os rovers cadastrados em uma única lista, sem divisão por categorias | Explícita | RF-04 | |
| R5 | Os rovers são apresentados em ordem crescente de valor da diária; em caso de empate, a ordenação usa o código do rover | Explícita | RF-05 | Direção e critério do desempate não especificados (ver P1) |
| R6 | Cada rover exibe foto ou ilustração, nome do modelo, número de lugares e autonomia | Explícita | RF-06 | |
| R7 | Rovers disponíveis exibem o valor da diária e podem ser selecionados | Explícita | RF-07 | |
| R8 | Rovers indisponíveis permanecem visíveis no catálogo, identificados como **“Indisponível”**, sem preço e sem possibilidade de seleção | Explícita | RF-08 | Posição na ordenação não especificada (ver P2) |
| R9 | Quando não houver rovers cadastrados, o sistema informa essa situação | Explícita | RF-09 | Texto da mensagem e ações disponíveis não definidos (ver P3) |
| R10 | O valor da diária exibido no catálogo está em **USD**, com duas casas decimais | Derivável | RF-07 + seção 4.1 | Seção 4.1 define USD com duas casas decimais para o cálculo do total; deduz-se que a diária exibida segue o mesmo padrão |
| R11 | Um rover é considerado indisponível quando possui uma reserva confirmada ativa | Derivável | RF-07, RF-08 + seção 4.1 | Seção 4.1 limita cada rover a uma reserva confirmada por vez, mas não exclui outros motivos de indisponibilidade (ver P4) |
| R12 | Um rover cuja reserva foi cancelada volta a ficar disponível (salvo outro impedimento) | Derivável | Seção 4.1 | "Uma reserva cancelada permanece no histórico, mas deixa de ocupar o rover" |
| R13 | Critério completo de disponibilidade além de reserva confirmada (ex.: manutenção, bloqueio operacional) | A investigar | RF-07, RF-08, RF-21, seção 4.1 | Ver P4 |
| R14 | Comportamento quando todos os rovers cadastrados estão indisponíveis (apenas lista sem seleção ou aviso adicional) | A investigar | RF-08, RF-09 | Ver P5 |

### Ambiguidades, lacunas e contradições

- **Desempate por código do rover (RF-05):** não diz se é ordem crescente ou decrescente, nem se é ordenação alfabética ou numérica (ex.: códigos com números de tamanhos diferentes).
- **Ordenação de rovers indisponíveis (RF-05, RF-08):** rovers indisponíveis não mostram preço; não está claro se continuam intercalados pelo valor da diária cadastrada ou se vão para o fim da lista.
- **Critérios de disponibilidade (RF-07, RF-08, seção 4.1):** já sinalizado em *Pontos para revisão* no artefato original — não há lista completa do que torna um rover indisponível.
- **Frota vazia (RF-09):** não define a mensagem nem se há opção explícita para voltar ao início (além da navegação geral).
- **Catálogo com todos os rovers indisponíveis:** não informa se deve existir mensagem explicativa de ausência de disponibilidade.

---

## 2. Mapa de variantes e técnicas aplicadas

| # | Variante (o que muda o comportamento) | Eixo | Regra de origem | Técnica | Decisão |
|---|---|---|---|---|---|
| V1 | Acesso à tela inicial | Estado inicial | R1 | Fluxo principal | Cenário |
| V2 | Iniciar jornada de locação a partir da tela inicial | Fluxo | R2 | Fluxo principal | Cenário |
| V3 | Iniciar jornada de consulta a partir da tela inicial | Fluxo | R3 | Fluxo alternativo | Cenário |
| V4 | Frota com múltiplos rovers disponíveis em valores distintos | Dados | R4, R5, R6, R7, R10 | Heurística zero/um/muitos + ordenação | Cenário |
| V5 | Rovers disponíveis com o mesmo valor de diária | Dados | R5 | Valor-limite (empate) | Cenário (sem fixar direção não definida; ver P1) |
| V6 | Seleção de um rover disponível | Estado | R7 | Fluxo principal | Cenário |
| V7 | Frota contendo rover indisponível ao lado de disponíveis | Estado | R8 | Classe de equivalência (indisponível) | Cenário |
| V8 | Tentativa de selecionar um rover indisponível | Estado / Exceção | R8 | Transição proibida | Cenário |
| V9 | Rover que teve reserva cancelada volta a aparecer como disponível | Histórico / Estado | R12 | Transição de estado | Cenário (com hipótese) |
| V10 | Frota sem nenhum rover cadastrado | Estado inicial | R9 | Heurística zero/um/muitos | Cenário |
| V11 | Frota com apenas um rover cadastrado | Estado inicial | R4, R6, R7 | Heurística zero/um/muitos | Descartada: equivalente à V4 para exibição de atributos e seleção |
| V12 | Direção/critério do desempate por código | Dados | sem regra definida | | Investigar (P1) |
| V13 | Posição dos rovers indisponíveis na lista ordenada | Estado / Dados | sem regra definida | | Investigar (P2) |
| V14 | Mensagem e ações na frota vazia | Comunicação | sem regra definida | | Investigar (P3) |
| V15 | Outros motivos de indisponibilidade além de reserva confirmada | Estado | sem regra definida | | Investigar (P4) |
| V16 | Todos os rovers cadastrados indisponíveis | Estado | sem regra definida | | Investigar (P5) |
| V17 | Falha ao carregar o catálogo (erro de sistema) | Falha | RF-45 | Fluxo de exceção | Coberto em `inatividade.md` (RF-45) |

### Técnicas aplicadas

- **Heurística zero/um/muitos:** aplicada ao catálogo vazio (V10) e múltiplos rovers (V4). O caso de um único rover (V11) foi descartado por não adicionar regra diferente.
- **Classes de equivalência:** separação entre rovers disponíveis (selecionáveis, com preço) e indisponíveis (sem preço, não selecionáveis).
- **Valores-limite / ordenação:** empate no valor da diária (V5).
- **Transição de estados:** tentativa proibida de selecionar rover indisponível (V8) e liberação após cancelamento de reserva (V9).
- **Tabela de decisão e pairwise:** não se aplicam aqui, pois não há combinação de múltiplas condições independentes nesta funcionalidade.

---

## 3. Especificação em Gherkin declarativo

**Funcionalidade:** Tela inicial e catálogo de rovers  
**Como** cliente no totem Rover Ride, **eu quero** iniciar meu atendimento e consultar todos os rovers da frota com suas informações e disponibilidade, **para que** eu escolha um rover disponível para reservar.

### Tela inicial

**Cenário:** Apresentar a identidade do totem na tela inicial  
*Regra de origem: R1*  
**Dado** que estou na tela inicial do totem Rover Ride  
**Então** eu devo ver a identidade **Rover Ride** e uma imagem de destaque  
**E** eu devo ver o slogan **“A Lua é grande demais para ir a pé.”**

**Cenário:** Iniciar uma reserva a partir da tela inicial  
*Regra de origem: R2*  
**Dado** que estou na tela inicial do totem Rover Ride  
**Quando** eu escolho **“Quero alugar um Rover”**  
**Então** eu devo ser direcionado para o catálogo de rovers

**Cenário:** Acessar a consulta de reserva a partir da tela inicial  
*Regra de origem: R3*  
**Dado** que estou na tela inicial do totem Rover Ride  
**Quando** eu escolho **“Consultar minha reserva”**  
**Então** eu devo ser direcionado para a consulta de reserva

### Listagem e seleção no catálogo

**Cenário:** Exibir todos os rovers disponíveis em lista única e ordenada por diária  
*Regra de origem: R4, R5, R6, R7, R10*  
*Hipótese a validar: o valor da diária é exibido em USD com duas casas decimais, no mesmo padrão do cálculo do total*  
**Dado** que existem os seguintes rovers disponíveis cadastrados:

| Código | Modelo | Lugares | Autonomia | Diária |
|---|---|---|---|---|
| RV-02 | Cratera X | 4 | 180 km | USD 150,00 |
| RV-01 | Selene Light | 2 | 120 km | USD 90,00 |
| RV-03 | Apollo Pro | 6 | 250 km | USD 210,00 |

**Quando** eu acesso o catálogo de rovers  
**Então** eu devo ver todos os rovers em uma lista única, sem divisão por categorias  
**E** eles devem aparecer na ordem Selene Light, Cratera X e Apollo Pro  
**E** cada rover deve apresentar foto ou ilustração, nome do modelo, número de lugares, autonomia e valor da diária

**Cenário:** Desempatar rovers com o mesmo valor de diária pelo código do rover  
*Regra de origem: R5*  
**Dado** que existem dois rovers disponíveis com o mesmo valor de diária de USD 120,00 e códigos diferentes  
**Quando** eu acesso o catálogo de rovers  
**Então** a ordem entre esses rovers deve ser definida pelo código do rover

**Cenário:** Selecionar um rover disponível para iniciar a escolha de diárias  
*Regra de origem: R7*  
**Dado** que estou no catálogo de rovers  
**E** o rover Selene Light está disponível  
**Quando** eu seleciono o rover Selene Light  
**Então** eu devo avançar para a escolha das diárias desse rover

### Indisponibilidade e catálogo vazio

**Cenário:** Exibir rover indisponível sem preço e identificado como Indisponível  
*Regra de origem: R8*  
**Dado** que existe um rover cadastrado que está indisponível  
**Quando** eu acesso o catálogo de rovers  
**Então** esse rover deve permanecer visível no catálogo  
**E** ele deve estar identificado como **“Indisponível”**  
**E** o valor da diária dele não deve ser exibido

**Cenário:** Impedir a seleção de um rover indisponível  
*Regra de origem: R8*  
**Dado** que estou no catálogo de rovers  
**E** o rover Cratera X está indisponível  
**Quando** eu tento selecionar o rover Cratera X  
**Então** a seleção não deve ser permitida  
**E** eu devo permanecer no catálogo de rovers

**Cenário:** Informar quando não há rovers cadastrados  
*Regra de origem: R9*  
**Dado** que não existe nenhum rover cadastrado  
**Quando** eu acesso o catálogo de rovers  
**Então** eu devo ser informado de que não há rovers cadastrados

### Cenários baseados em hipótese

**Cenário:** Tornar disponível novamente um rover cuja única reserva foi cancelada  
*Regra de origem: R11, R12*  
*Hipótese a validar: sem outro impedimento operacional além de reserva confirmada, o cancelamento libera o rover no catálogo*  
**Dado** que um rover tinha uma reserva anterior que foi cancelada  
**E** não existe outra reserva confirmada nem outro impedimento para esse rover  
**Quando** eu acesso o catálogo de rovers  
**Então** esse rover deve aparecer disponível, com o valor da diária e liberado para seleção

### Rastreabilidade

| Regra | Cenários |
|---|---|
| R1 (RF-01) | Apresentar a identidade do totem na tela inicial |
| R2 (RF-02) | Iniciar uma reserva a partir da tela inicial |
| R3 (RF-03) | Acessar a consulta de reserva a partir da tela inicial |
| R4 (RF-04) | Exibir todos os rovers disponíveis em lista única e ordenada por diária |
| R5 (RF-05) | Exibir todos os rovers disponíveis em lista única e ordenada por diária; Desempatar rovers com o mesmo valor de diária pelo código do rover (detalhe em P1 e P2) |
| R6 (RF-06) | Exibir todos os rovers disponíveis em lista única e ordenada por diária |
| R7 (RF-07) | Exibir todos os rovers disponíveis em lista única e ordenada por diária; Selecionar um rover disponível para iniciar a escolha de diárias |
| R8 (RF-08) | Exibir rover indisponível sem preço e identificado como Indisponível; Impedir a seleção de um rover indisponível |
| R9 (RF-09) | Informar quando não há rovers cadastrados (mensagem em P3) |
| R10 (derivável) | Exibir todos os rovers disponíveis em lista única e ordenada por diária (hipótese em P6) |
| R11, R12 (derivável) | Tornar disponível novamente um rover cuja única reserva foi cancelada (ver P4) |
| R13 | Pendente (ver P4) |
| R14 | Pendente (ver P5) |

---

## 4. Perguntas para os Três Amigos

| # | Pergunta ou hipótese | Por que importa | Regra ou variante relacionada | Quem decide |
|---|---|---|---|---|
| P1 | No empate de valor de diária, a ordenação pelo código do rover é crescente ou decrescente? E é alfabética/lexicográfica ou numérica (ex.: R-2 antes de R-10)? | Define a ordem exata esperada no cenário de empate | R5, V5, V12 | Produto e DEV |
| P2 | Rovers indisponíveis (cujo preço não é exibido) continuam ordenados pelo valor da diária cadastrado ou são exibidos ao final da lista? | Define o posicionamento dos indisponíveis no catálogo | R5, R8, V13 | Produto |
| P3 | Qual mensagem ou orientação deve aparecer quando não há rovers cadastrados, e quais ações (ex.: voltar ao início) ficam disponíveis? | Define o encerramento da jornada no estado vazio | R9, V14 | Produto |
| P4 | Além de possuir uma reserva confirmada, quais outros critérios tornam um rover indisponível (ex.: manutenção, desativação operacional)? | Já apontado em *Pontos para revisão*; impacta R11 e R12 | R7, R8, R13, V15 | Produto |
| P5 | Quando todos os rovers cadastrados estão indisponíveis, deve ser exibida alguma mensagem específica além de marcar cada um como **“Indisponível”**? | Garante orientação clara ao cliente sem opções selecionáveis | R14, V16 | Produto |
| P6 | Hipótese: o valor da diária exibido no catálogo é formatado em **USD** com duas casas decimais, como no cálculo do total (seção 4.1). Confere? | Sustenta a apresentação do preço no catálogo | R10 | Produto |

### Cenários que dependem das respostas

- P1 → refinar o cenário de desempate com a direção e a regra exata de ordenação pelo código.
- P2 → adicionar cenário de ordenação mista entre rovers disponíveis e indisponíveis.
- P3 → detalhar a orientação e a ação de retorno no cenário de catálogo vazio.
- P4 → confirmar ou ajustar o cenário de disponibilidade após cancelamento e incluir outros estados de indisponibilidade.
- P5 → adicionar cenário de frota totalmente indisponível, se houver aviso específico.
