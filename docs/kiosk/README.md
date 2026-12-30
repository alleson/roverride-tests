# Kiosk Rover Ride: Especificação de Aceitação

## Objetivo de negócio

Permitir que clientes utilizem o totem de autoatendimento Rover Ride, sem login, para consultar a frota de rovers, reservar um rover por 1, 2 ou 3 diárias, visualizar o recibo de confirmação e consultar uma reserva confirmada, com continuidade e encerramento seguro do atendimento.

**Ator:** Cliente (único ator de negócio; **“Piloto”** é apenas um termo temático da interface, usado em rótulos e mensagens exibidas no totem).

## Como ler este documento

- As especificações desta pasta foram derivadas de [requirements.md](../requirements.md) usando Gherkin declarativo em linguagem de negócio.
- Cada arquivo reúne análise dos artefatos, mapa de variantes e técnicas aplicadas, cenários com rastreabilidade e perguntas para os Três Amigos.
- Cenários baseados em conclusões deriváveis estão explicitamente marcados no próprio texto como **hipótese a validar**.
- Tudo o que não está definido em `docs/requirements.md` está consolidado na seção **Lacunas e decisões pendentes**, abaixo. Nada ali foi inventado ou transformado em cenário afirmativo.

## Funcionalidades

- [Catálogo de rovers (e tela inicial)](./catalogo.md)
- [Escolha das diárias](./diarias.md)
- [Identificação do cliente e confirmação](./dados-e-confirmacao.md)
- [Recibo da reserva](./recibo.md)
- [Consulta de reserva](./consulta.md)
- [Continuidade, progresso e inatividade](./inatividade.md)

---

## Lacunas e decisões pendentes

Nenhum item abaixo foi resolvido ou transformado em cenário afirmativo. Permanecem em aberto até decisão.

### Registradas na documentação de origem

Itens sinalizados na seção *Pontos para revisão* de [requirements.md](../requirements.md):

| # | Pendência | Por que importa | Funcionalidade | Quem decide |
|---|---|---|---|---|
| P1 | As jornadas da seção 2 estão numeradas como **3.1** e **3.2**, os mesmos números usados em “Tela inicial” e “Catálogo de rovers” na seção 3. | Evita ambiguidade em referências cruzadas na documentação. | Documentação / [Inatividade](./inatividade.md) | Produto |
| P2 | Não está explícito se o recibo exibido na consulta (**“Sua reserva”**) também segue a contagem automática de **60 segundos** e a exceção da opção **“Recomeçar”** (RF-31, RF-36, RF-40, RF-44). | Define o tempo de permanência e as opções visíveis após uma consulta. | [Consulta](./consulta.md), [Recibo](./recibo.md) e [Inatividade](./inatividade.md) | Produto |
| P3 | A consulta usa o “mesmo conteúdo de recibo” com o título **“Sua reserva”**. Não está explícito se a mensagem **“Reserva confirmada!”** também é exibida (RF-25, RF-36). | Define o cabeçalho correto do recibo na consulta. | [Consulta](./consulta.md) e [Recibo](./recibo.md) | Produto |
| P4 | Não há uma definição completa dos critérios que tornam um rover “disponível” ou **“Indisponível”** (além da regra de no máximo uma reserva confirmada por vez) (RF-07, RF-08, RF-21, seção 4.1). | Pode haver bloqueios operacionais (como manutenção) além de reservas confirmadas. | [Catálogo](./catalogo.md) e [Dados e confirmação](./dados-e-confirmacao.md) | Produto |
| P5 | O status `cancelled` é previsto, mas não há descrição de como, ou por quem, uma reserva é cancelada (RF-35, seção 4.1). | Define se existe alguma jornada ou regra adicional de cancelamento a especificar. | [Dados e confirmação](./dados-e-confirmacao.md) e [Consulta](./consulta.md) | Produto |
| P6 | A desconsideração de espaços nas extremidades é descrita para a busca, mas não para o preenchimento dos dados na reserva (RF-34, seção 4.2). | Impacta a validação de tamanho mínimo/máximo de nome e passaporte e o tratamento de campos só com espaços. | [Dados e confirmação](./dados-e-confirmacao.md) | Produto e DEV |

### Identificadas durante a especificação

Itens sem regra definida em [requirements.md](../requirements.md) e detalhados nas perguntas para os Três Amigos de cada arquivo:

| # | Lacuna | Detalhe | Funcionalidade |
|---|---|---|---|
| L1 | Desempate por código e posição dos indisponíveis | Em caso de empate no valor da diária (RF-05), não está definido se a ordenação pelo código do rover é crescente ou decrescente, nem se é alfabética ou numérica. Também não está definido se rovers **“Indisponível”** (sem preço exibido, RF-08) permanecem intercalados pelo preço cadastrado ou vão para o final da lista. | [Catálogo](./catalogo.md) (P1, P2) |
| L2 | Frota vazia e frota totalmente indisponível | RF-09 exige informar quando não há rovers cadastrados, mas não define a mensagem nem as ações disponíveis (ex.: voltar ao início). Também não informa se há aviso específico quando todos os rovers cadastrados estão indisponíveis. | [Catálogo](./catalogo.md) (P3, P5) |
| L3 | Formatação da diária no catálogo | A seção 4.1 define **USD** com duas casas decimais para o cálculo do valor total, mas não explicita se a diária exibida no catálogo (RF-07) segue o mesmo padrão. | [Catálogo](./catalogo.md) (P6) |
| L4 | Escolha padrão e navegação das diárias | Não está claro se voltar de “Seus dados” para “Diárias” (ou trocar de rover pelo catálogo) preserva ou reinicia a quantidade para 1 diária, nem se o sistema assume 1 diária ou exibe erro ao receber uma opção inválida diretamente (RF-12, RF-14). | [Diárias](./diarias.md) (P1) |
| L5 | Arredondamento e detecção de indisponibilidade | Não há regra de arredondamento caso uma diária tenha mais de duas casas decimais (seção 4.1), nem definição do momento em que a perda de disponibilidade durante a etapa de diárias é detectada (RF-15). | [Diárias](./diarias.md) (P2, P3) |
| L6 | Momento de exibição do pagamento na retirada | A informação **“Pagamento na retirada”** é exigida no recibo (RF-27) e consta nas condições gerais (seção 4.1), mas não há regra dizendo se também aparece no resumo financeiro da etapa de diárias. | [Diárias](./diarias.md) (P4) |
| L7 | Regras detalhadas e momento das validações | Não estão definidos os caracteres aceitos em nome completo e passaporte, o critério exato de “formato válido” para e-mail (seção 4.2) nem se as validações ocorrem durante o preenchimento, apenas ao confirmar, ou em ambos os momentos (RF-19). | [Dados e confirmação](./dados-e-confirmacao.md) (P1, P2, P3) |
| L8 | Data da reserva, idade máxima e 29/02 | Não há definição do fuso horário que determina a “data da reserva” (para idade mínima de 18 anos e registro no recibo), de eventual idade máxima/data mais antiga aceita, nem do tratamento de nascidos em **29/02** em anos não bissextos (RF-20, RF-26, seção 4.2). | [Dados e confirmação](./dados-e-confirmacao.md) (P4, P5) e [Recibo](./recibo.md) (P1) |
| L9 | Múltiplos impedimentos simultâneos | Se o rover estiver indisponível e o passaporte já possuir reserva confirmada ao mesmo tempo, não está definido se ambos os motivos são exibidos ou qual tem prioridade, nem se a recusa por indisponibilidade oferece retorno direto ao catálogo como em RF-15 (RF-21, RF-23). | [Dados e confirmação](./dados-e-confirmacao.md) (P6) |
| L10 | Alteração de preço antes de confirmar e dados ao voltar | A seção 4.1 cobre alteração de preço *após* a confirmação, mas não diz o que acontece se o preço mudar entre o resumo e o ato de confirmar. Também não define se voltar de “Seus dados” para “Diárias” preserva os dados pessoais preenchidos. | [Dados e confirmação](./dados-e-confirmacao.md) (P7, P8) |
| L11 | Detalhes do recibo e limpeza de sessão | Não estão definidos o formato/tamanho do código de confirmação, o formato de data e hora, os dados que compõem a “identificação do rover” (nome, código ou ambos), se interações no recibo reiniciam os **60 segundos**, se há contagem regressiva visível e se todos os dados temporários são descartados ao encerrar para o próximo cliente (RF-26, RF-30, RF-31). | [Recibo](./recibo.md) (P1–P5) |
| L12 | Colisão com reserva cancelada, nova busca e enumeração | Na consulta, não está definido o resultado quando o termo corresponde ao código de uma reserva **cancelada** e ao passaporte de uma reserva **confirmada** (RF-35, seção 4.2), se o termo anterior é limpo ao iniciar uma nova busca (RF-38), nem se existe limite de tentativas contra enumeração em totem público sem login (RF-32). | [Consulta](./consulta.md) (P1, P5, P6) |
| L13 | Progresso, “Recomeçar”, inatividade e erros | Não está definido se as etapas do indicador permitem navegação direta por toque ou se há indicador na consulta (RF-39); se **“Recomeçar”** descarta imediatamente ou pede confirmação e se fica oculto na tela inicial (RF-40); quais ações contam como “interação” (RF-41); se **75s + 15s** se aplicam à consulta e às telas de erro (RF-41, RF-44, RF-45); se tocar fora do aviso retoma o atendimento (RF-42); e se “tentar novamente” preserva os dados preenchidos (RF-45). | [Inatividade](./inatividade.md) (P1–P7) |
| L14 | Textos exatos das mensagens | Apenas estes textos estão definidos em `docs/requirements.md`: **“A Lua é grande demais para ir a pé.”**, **“Quero alugar um Rover”**, **“Consultar minha reserva”**, **“Indisponível”**, **“Reserva confirmada!”**, **“Pagamento na retirada”**, **“Piloto”**, **“Sua reserva”**, **“Nenhuma reserva encontrada”**, **“Recomeçar”** e **“Ainda está aí?”**. Todas as demais mensagens (frota vazia, rover inexistente/indisponível, obrigatoriedade, validações, impedimentos e erros) não têm texto fixado; os cenários descrevem apenas o sentido. | Todas |
| L15 | Resoluções verticais alvo (RF-46) | RF-46 exige experiência em português brasileiro e layout vertical adequado ao uso por toque, mas não define as resoluções ou proporções de tela alvo para tornar a verificação objetiva. | [Inatividade](./inatividade.md) (P8) |
