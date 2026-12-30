# Relatório de Aderência, Acessibilidade e Testabilidade — Rover Ride

- **Data da auditoria:** 2026-12-29
- **Ambiente / URL:** `http://localhost:3000/`
- **Ferramenta:** Playwright MCP (`browser_navigate`, `browser_snapshot`, `browser_evaluate`, `browser_click`, `browser_fill_form`, `browser_type`, `browser_resize`, `browser_console_messages`, `browser_network_requests`)
- **Referência funcional:** [requirements.md](file:///c:/Metodo-ADT/roverride-tests/docs/requirements.md)
- **Escopo:** Auditoria não destrutiva (nenhuma reserva real foi gravada no banco de dados).

---

## 1. Resumo Executivo

A aplicação **Rover Ride** apresenta **excelente nível de testabilidade** e uma base sólida de **acessibilidade e semântica HTML/ARIA** para um totem de autoatendimento construído como SPA.

| Dimensão | Avaliação | Destaque |
| --- | --- | --- |
| **Testabilidade (Playwright)** | **Alta (Excelente)** | Atributos `data-testid` consistentes em todas as telas, `data-rover-code` / `data-available` / `data-step`, roles semânticos reais, URLs com estado (`?days=2`, `?reservation_code=...`) e mensagens de erro com `role="alert"` e `id` próprio. |
| **Acessibilidade (WCAG 2.1/2.2 AA)** | **Boa (com ajustes pontuais)** | Contraste de cores entre `5.87:1` e `17.42:1`, `lang="pt-BR"`, foco movido automaticamente ao `<h1>` em trocas de rota, suporte a `prefers-reduced-motion` e `has-[:focus-visible]`. Principais pontos de melhoria: `meta viewport` bloqueando zoom e `html { font-size }` escalado em `px` pela viewport. |
| **Aderência Funcional** | **Aderente no escopo exercitado** | Todos os requisitos testados (tela inicial, catálogo, escolha de diárias, validações de dados, rover inexistente e consulta sem resultado) atenderam ao especificado em `requirements.md`. |
| **Saúde Técnica (Console/Rede)** | **Limpa** | 0 erros e 0 warnings de console nas rotas válidas; HTTP `404` adequado em `/rovers/RVR-999`; RPC de frota retornando `200`. |

---

## 2. Telas e Fluxos Avaliados

| Rota | HTTP | `<title>` | `data-testid` raiz | Foco pós-navegação | Console |
| --- | :---: | --- | --- | --- | --- |
| `/` | 200 | `Aluguel de rovers na Lua \| Rover Ride by Papito` | `start-screen` | `BODY` (carga inicial) | 0 erros, 0 warnings |
| `/rovers` | 200 | `Escolher Rover \| Rover Ride by Papito` | `select-rover-screen` | `H1` ("Conheça nossa frota") | 0 erros, 0 warnings |
| `/rovers/RVR-001` (`?days=2`) | 200 | `Diárias do Tycho XR \| Rover Ride by Papito` | `days-screen` | `H1` ("Tycho XR") | 0 erros, 0 warnings |
| `/reservation/RVR-001?days=2` | 200 | `Seus dados \| Rover Ride by Papito` | `customer-screen` | `H1` ("Seus dados") | 0 erros, 0 warnings |
| `/rovers/RVR-999` | **404** | `Rover não encontrado \| Rover Ride by Papito` | `rover-not-found-screen` | `BODY` (carga inicial) | 1 erro esperado (404) |
| `/lookup` (`?reservation_code=...`) | 200 | `Consultar reserva \| Rover Ride by Papito` | `lookup-screen` | `INPUT` (`reservation-query-input`) | 0 erros, 0 warnings |

**Chamada de rede observada no catálogo (`/rovers`):**
- `POST https://xesqsqwgyvgmspmyhbjy.supabase.co/rest/v1/rpc/get_fleet?order=daily_rate.asc%2Ccode.asc => [200]`

**Responsividade e escala de tipografia:**

| Viewport | `rootFontSize` | `H1` (`/rovers`) | Texto resumo | Link `Recomeçar` | Card de rover | Overflow horizontal |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| Totem `1080×1920` | `24px` | `81.6px` | `25.2px` | `291×108px` (`28.8px`) | `461×453px` | Não |
| Mobile `390×844` | `8.68px` | `29.5px` | `9.1px` | `107×39px` (`10.4px`) | `167×163px` | Não |
| Desktop `1036×647` | `8.09px` | `27.5px` | `8.5px` | `100×36px` (`9.7px`) | `155×152px` | Não |

> A interface escala proporcionalmente para o formato vertical de totem (`1080×1920` → `1rem = 24px`). Em telas menores/desktop, o layout continua vertical e sem overflow horizontal, porém com textos secundários e botões de cabeçalho reduzidos em pixels.

---

## 3. Auditoria de Acessibilidade (WCAG 2.1/2.2 AA)

### 3.1 Pontos Fortes Confirmados

- **Idioma e metadados:** `<html lang="pt-BR">`, `charset="UTF-8"`, `meta description` preenchida e `<title>` dinâmico por rota.
- **Contraste de cores (amostras medidas):**

| Elemento | Texto / Cor | Fundo efetivo | Razão de contraste | Status WCAG |
| --- | --- | --- | :---: | :---: |
| `brand-mark` / `h1` (`/`) | `rgb(20, 22, 58)` | `rgb(246, 241, 231)` | **15.47:1** | AAA |
| Pill "De 1 a 3 diárias" (`/`) | `rgb(20, 22, 58)` | `rgb(255, 179, 154)` | **10.09:1** | AAA |
| Link "Quero alugar um Rover" (`/`) | `rgb(20, 22, 58)` | `rgb(255, 210, 63)` | **12.06:1** | AAA |
| Link "Consultar minha reserva" (`/`) | `rgb(20, 22, 58)` | `rgb(255, 255, 255)` | **17.42:1** | AAA |
| Copyright (`/`) | `rgb(85, 88, 122)` | `rgb(246, 241, 231)` | **6.09:1** | AA |
| Mensagem de erro de formulário | `rgb(196, 33, 27)` | `rgb(255, 255, 255)` | **5.87:1** | AA |

- **Hierarquia de títulos:** Um único `<h1>` por tela, sem saltos de nível (no catálogo: `<h1>` seguido de `<h2>` para cada modelo).
- **Gerenciamento de foco em SPA:** O foco é movido automaticamente para o `<h1>` (`tabindex="-1"`) nas transições de rota, para o primeiro campo inválido no envio do formulário `/reservation` e para o campo de busca ao abrir `/lookup`.
- **Progresso acessível:** O indicador de etapas possui lista semântica `<ol aria-label="Etapas da reserva" data-testid="step-indicator" class="sr-only">` com `aria-current="step"` na etapa ativa, enquanto o indicador visual usa `aria-hidden="true"`.
- **Semântica de formulários:** Todos os inputs possuem `<label for="...">` explícito, `required`, `aria-invalid`, `aria-describedby` apontando para o erro correspondente (`<p role="alert">`), `inputmode` adequado (`email`, `numeric`), `autocapitalize="characters"` no passaporte e `spellcheck="false"`.
- **Landmarks:** Uso correto de `<header>`, `<main>`, `<footer>`, `<section aria-label="Sua locação">` e `<search>` em `/lookup`.
- **Radios de diárias:** Agrupados corretamente em `<fieldset><legend>Quantas diárias?</legend>` com `<input type="radio" name="days">` e foco visível estilizado no `<label>` via `has-[:focus-visible]`.
- **Imagens:** Imagens do catálogo têm `alt=""` (evitando leitura redundante dentro do `<a>` que já contém nome/resumo/preço) e a imagem da tela de detalhes possui `alt="Foto do Tycho XR"`. Nenhuma imagem quebrada (`naturalWidth` = `1086` na Home e `1280` nos rovers).
- **IDs e referências ARIA:** Nenhum `id` duplicado e nenhuma referência quebrada em `aria-labelledby`, `aria-describedby`, `aria-controls` ou `aria-owns`.
- **Movimento reduzido:** Stylesheet inclui suporte a `@media (prefers-reduced-motion)`.

### 3.2 Achados e Oportunidades de Melhoria

| Severidade | Critério / Tema | Tela(s) | Evidência encontrada | Recomendação |
| :---: | --- | --- | --- | --- |
| **Média** | WCAG 1.4.4 (Zoom / Resize Text) | Todas | `<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">` bloqueia zoom por pinça em dispositivos móveis/táteis. | Remover `maximum-scale=1` e `user-scalable=no`. Em totem físico, controlar zoom pelo modo kiosk do SO/navegador, não pelo HTML. |
| **Média** | WCAG 1.4.4 / Legibilidade | Todas | `html { font-size }` depende da viewport em pixels (`8.09px` em `1036×647`, `8.68px` em `390×844`, `24px` em `1080×1920`). Em desktop/mobile, textos como copyright, resumo dos cards e rótulos ficam entre `8.1px` e `9.7px`, e a preferência de fonte do navegador é sobrescrita. | Definir piso mínimo legível (`clamp(...)`) para uso fora de totem 1080p ou manter escala apenas em modo kiosk dedicado. |
| **Média** | Alvo de toque (boas práticas mobile) | `/rovers`, `/rovers/:code`, `/reservation`, `/lookup` | Link `Recomeçar` mede `100×36px` (`1036×647`) e `107×39px` (`390×844`) — passa no mínimo WCAG 2.2 AA (`24×24px`), mas fica abaixo do recomendado para toque (`44×44px`). Em `1080×1920` é `291×108px` (excelente). | Garantir `min-height: 44px` em viewports móveis/desktop menores, caso a aplicação também seja acessada fora do totem. |
| **Baixa** | HTML-AAM / Landmarks | `/` | `<footer>` está dentro de `<main>`, o que remove seu papel implícito de landmark `contentinfo` na árvore de acessibilidade. | Mover `<footer>` para fora de `<main>` (como irmão direto, seguindo o padrão das demais telas). |
| **Baixa** | WCAG 1.1.1 (SVGs decorativos) | `/` | 1 `<svg>` inline (36×23px, classe `animate-rover-bob` dentro de `animate-rover-face`) não possui `aria-hidden="true"` nem `role="img"` / nome acessível. | Adicionar `aria-hidden="true"` caso seja decorativo, ou `role="img"` + `aria-label` se transmitir informação. |
| **Baixa** | WCAG 4.1.3 (Status Messages) | `/rovers/:code` | Ao alternar entre 1, 2 e 3 diárias, `order-total` e `order-breakdown` são atualizados sem `aria-live="polite"`. | Envolver o resumo financeiro em região com `aria-live="polite"` (e `aria-atomic="true"`) para anunciar o novo total a leitores de tela. |
| **Baixa** | Leitura por leitor de tela | `/rovers/:code` | Na árvore de acessibilidade, o parágrafo de total é concatenado como `TotalUSD 50.00` (dois `<span>` adjacentes sem caractere de espaço). | Inserir espaço real (` `) entre o rótulo `Total` e o valor `USD 50.00`, ou usar `aria-label` claro. |
| **Baixa** | Foco em erro de formulário | `/lookup` | Ao enviar o campo vazio em `/lookup`, o foco permanece no botão `Buscar` (enquanto em `/reservation` ele vai corretamente para o primeiro campo inválido). | Mover o foco para `reservation-query-input` quando a validação falhar. |
| **Baixa** | Anúncios simultâneos | `/reservation` | O envio vazio exibe 4 elementos `role="alert"` ao mesmo tempo, podendo gerar interrupções sucessivas em leitores de tela. | Considerar `aria-live` mais brando ou um resumo único de erros (`role="alert"`) + associação individual via `aria-describedby`. |
| **Baixa** | Semântica de validação | `/lookup` | `reservation-query-input` recebe `aria-invalid="true"` quando a busca não encontra reserva (`"Nenhuma reserva encontrada"`), embora o texto seja sintaticamente válido. | Reservar `aria-invalid="true"` para erro de preenchimento (campo vazio) e usar `role="status"`/`aria-live="polite"` para "nenhuma reserva encontrada". |
| **Baixa** | Consistência de copy | `/reservation` | Apenas a mensagem de idade mínima termina com ponto final (`"O piloto precisa ter 18 anos ou mais."`); as outras 3 não possuem ponto. | Padronizar a pontuação das mensagens de erro. |
| **Informativa** | WCAG 1.3.5 (Autocomplete) | `/reservation`, `/lookup` | Campos usam `autocomplete="off"`. Auditores automáticos podem sinalizar ausência de tokens (`name`, `email`, `bday`). | **Justificado** pelo contexto de totem compartilhado (evita exposição de dados pessoais do cliente anterior). Documentar como decisão intencional. |
| **Informativa** | WCAG 1.1.1 / Navegação | `/` | Imagem `hero` usa `alt=""` e não há skip link (`#main`). | Avaliar se a imagem `hero` deve continuar decorativa (`alt=""`). Skip link é opcional em tela inicial com apenas 2 links. |

---

## 4. Aderência aos Requisitos (`docs/requirements.md`)

### 4.1 Requisitos Verificados nesta Auditoria

| ID | Requisito (resumo) | Status | Evidência / Observação |
| --- | --- | :---: | --- |
| RF-01 | Identidade Rover Ride, imagem destaque e slogan *"A Lua é grande demais para ir a pé."* | **Aderente** | `brand-mark`, imagem `hero-B-u2Yvvh.webp` e `<h1>` com texto exato. |
| RF-02 | Ação *"Quero alugar um Rover"* | **Aderente** | `<a href="/rovers" data-testid="start-rental-link">`. |
| RF-03 | Ação *"Consultar minha reserva"* | **Aderente** | `<a href="/lookup" data-testid="start-lookup-link">`. |
| RF-04 | Lista única de rovers, sem categorias | **Aderente** | `<ul>` único com 10 itens exibidos no catálogo. |
| RF-05 | Ordem crescente de diária (desempate por código) | **Aderente** | RPC `order=daily_rate.asc,code.asc`. Valores observados: `50.00` a `70.00` (`RVR-001`, `RVR-021`, `RVR-020`, `RVR-011`, `RVR-005`, `RVR-012`, `RVR-022`, `RVR-013`, `RVR-006`, `RVR-014`). |
| RF-06 | Foto, modelo, lugares e autonomia de cada rover | **Aderente** | Todos os cards exibem imagem, `<h2>`, lugares e autonomia em km. |
| RF-07 | Valor da diária e seleção de rovers disponíveis | **Aderente** | 10 rovers com `data-available="true"`, diária em `USD` e link `/rovers/:code`. |
| RF-10 | Foto, modelo, descrição e ficha técnica (lugares, autonomia, cabine, velocidade) | **Aderente** | `Tycho XR` exibe os 4 itens na `<ul>` *"Ficha técnica"*. |
| RF-11 | Escolher 1, 2 ou 3 diárias com total correspondente | **Aderente** | Opções `1 diária USD 50.00`, `2 diárias USD 100.00`, `3 diárias USD 150.00`. |
| RF-12 | 1 diária como escolha inicial | **Aderente** | `days-option-1` inicia `checked`. |
| RF-13 | Atualizar resumo financeiro conforme seleção | **Aderente** | Ao escolher 2 diárias, URL foi para `?days=2`, `order-breakdown` para `USD 50.00 × 2 diárias` e `order-total` para `USD 100.00`. |
| RF-14 | Voltar ao catálogo ou continuar para dados | **Aderente** | `back-link` (`/rovers`) e `continue-link` (`/reservation/RVR-001?days=2`). |
| RF-15 | Informar rover inexistente com retorno ao catálogo ou início | **Aderente** | `/rovers/RVR-999` retorna HTTP `404`, título *"Rover não encontrado"* e links *"Ver os rovers"* (`/rovers`) e *"Voltar ao início"* (`/`). |
| RF-16 | Resumo da locação antes da confirmação | **Aderente** | `section[aria-label="Sua locação"]` exibe modelo, `2 diárias × USD 50.00` e `Total USD 100.00`. |
| RF-17 | Campos obrigatórios: nome, e-mail, passaporte e nascimento | **Aderente** | Todos os 4 campos com `required` e validados no submit vazio. |
| RF-18 | Data `DD/MM/AAAA` e passaporte em maiúsculas | **Aderente** | `ab12` convertido para `AB12` no `value`; `01012015` mascarado para `01/01/2015`. |
| RF-19 | Validar dados, indicar incorretos e preservar demais | **Aderente** | Mensagens individuais por campo em `role="alert"`; valores mantidos para correção. |
| RF-20 | Idade mínima de 18 anos completos | **Aderente** | Data `01/01/2015` retornou *"O piloto precisa ter 18 anos ou mais."*. |
| RF-32 | Busca por passaporte ou código | **Aderente** | Campo rotulado *"Passaporte ou código da reserva"* com placeholder `BR4827193 ou LR-7D2X5Q`. |
| RF-33 | Exigir preenchimento antes da consulta | **Aderente** | Submit vazio exibe *"Informe o passaporte ou o código da reserva"*. |
| RF-37 | Exibir *"Nenhuma reserva encontrada"* quando sem correspondência | **Aderente** | Busca por `NAOEXISTE-999` exibiu texto exato em `role="alert"`. |
| RF-38 | Permitir nova busca ou encerramento | **Aderente** | Mantém campo editável e exibe botões `Voltar` e `Recomeçar`. |
| RF-39 | Indicar 4 etapas: Rover, Diárias, Seus dados, Recibo | **Aderente** | Presente no `<header>` com `data-step="1..3"` e `aria-current="step"`. |
| RF-40 | Opção *"Recomeçar"* durante a navegação | **Aderente** | `restart-link` visível em `/rovers`, `/rovers/:code`, `/reservation/:code` e `/lookup`. |
| RF-46 | Português brasileiro e layout vertical para toque | **Aderente** | `lang="pt-BR"`, textos em pt-BR e layout vertical sem overflow em `1080×1920` e `390×844`. |

### 4.2 Requisitos Não Exercitados nesta Sessão

Não foram testados para evitar mutação no banco de dados Supabase ou por exigirem condições/esperas específicas (devem ser cobertos na suíte E2E com massa controlada e relógio/mocks):

- **RF-08 / RF-09:** Exibição de rover indisponível (`"Indisponível"`, sem preço e sem clique) e catálogo vazio. *(Todos os 10 rovers retornados no momento estavam disponíveis.)*
- **RF-21 a RF-31:** Confirmação de reserva, prevenção de duplo clique, concorrência/passaporte duplicado, recibo térmico (`"Reserva confirmada!"`, omissão de e-mail/nascimento, `"Pagamento na retirada"` e autoencerramento em 60s).
- **RF-34 a RF-36:** Busca exata case-insensitive/trim, exclusão de reservas canceladas e exibição de recibo com título *"Sua reserva"*.
- **RF-41 a RF-45:** Modal de inatividade após 75s + contagem de 15s, descarte de dados e tela de erro de rede/servidor.

---

## 5. Avaliação de Testabilidade para Automação Playwright

### 5.1 Inventário de `data-testid` e Atributos de Estado

| Tela | Seletores disponíveis |
| --- | --- |
| **Header (fluxo)** | `kiosk-header` (`data-step="1\|2\|3"`), `brand-mark`, `restart-link`, `step-indicator` |
| **Início (`/`)** | `start-screen`, `brand-mark`, `start-rental-link`, `start-lookup-link`, `app-copyright` |
| **Catálogo (`/rovers`)** | `select-rover-screen`, `rover-list`, `rover-tile` (`data-rover-code`, `data-available`), `rover-image`, `rover-model`, `rover-summary`, `rover-daily-rate` |
| **Diárias (`/rovers/:code`)** | `days-screen`, `rover-image`, `rover-model`, `rover-description`, `rover-daily-rate`, `rover-specs`, `rover-spec-seats`, `rover-spec-range`, `rover-spec-cabin`, `rover-spec-speed`, `days-options`, `days-option-1`, `days-option-2`, `days-option-3`, `action-bar`, `order-breakdown`, `order-total`, `back-link`, `continue-link` |
| **Seus dados (`/reservation/:code`)** | `customer-screen`, `order-summary`, `rover-image`, `rover-model`, `order-breakdown`, `order-total`, `customer-form`, `customer-name-input`, `customer-email-input`, `customer-passport-input`, `customer-birth-date-input`, `customer-name-error`, `customer-email-error`, `customer-passport-error`, `customer-birth-date-error`, `action-bar`, `back-link`, `confirm-order-button` |
| **Rover 404 (`/rovers/RVR-999`)** | `rover-not-found-screen`, `brand-mark`, `message-title`, `message-primary-action`, `message-secondary-action` |
| **Consulta (`/lookup`)** | `lookup-screen`, `lookup-form`, `reservation-query-input`, `reservation-query-error`, `action-bar`, `back-link`, `search-button` |

### 5.2 Pontos de Atenção para Escrever Testes Estáveis

1. **Radios visualmente ocultos (`sr-only`):** `days-option-1`, `days-option-2` e `days-option-3` têm dimensões `1×1px`. Em testes Playwright, prefira interagir pelo `<label>` ou `getByRole('radio', { name: /2 diárias/ })` / `.check({ force: true })` para evitar falhas de interceptação de ponteiro.
2. **Espaço não quebrável (`&nbsp;` / `\u00a0`) em preços:** Valores monetários aparecem como `USD\u00a0100.00`. Use regex nas asserções (ex.: `/USD\s+100\.00/`) em vez de comparação literal estrita se usar `textContent`.
3. **Texto concatenado em `order-total` (`/rovers/:code`):** O parágrafo pai exibe `TotalUSD 50.00` na árvore de acessibilidade. Para asserir o valor isolado, mire diretamente em `getByTestId('order-total')`.
4. **Roteamento com estado em URL:** `/rovers/RVR-001?days=2`, `/reservation/RVR-001?days=2` e `/lookup?reservation_code=...` permitem testes diretos de *deep-link* e persistência em reload.
5. **Ausência de atributo `name` nos `<input>` de `/reservation`:** Não afeta Playwright ao usar `getByLabel()` ou `getByTestId()`, mas impede seleção por `[name="..."]`.
6. **Foco automático no `<h1>` em trocas de rota:** Útil para validar navegação acessível (`await expect(page.getByRole('heading', { level: 1 })).toBeFocused()`).
7. **Configuração atual do repositório (`playwright.config.ts`):** `baseURL` e `webServer` estão comentados em [playwright.config.ts](file:///c:/Metodo-ADT/roverride-tests/playwright.config.ts). Recomenda-se configurar `baseURL: process.env.BASE_URL ?? 'http://localhost:3000'` e considerar um projeto com viewport vertical de totem (ex.: `1080×1920` ou `540×960`).

---

## 6. Recomendações Priorizadas

1. **[Produto — Média]** Remover `maximum-scale=1, user-scalable=no` da `<meta name="viewport">`.
2. **[Produto — Média]** Avaliar piso mínimo de `font-size` e `min-height: 44px` no link `Recomeçar` para viewports menores que o totem `1080×1920`.
3. **[Produto — Baixa]** Mover `<footer>` para fora de `<main>` na tela inicial (`/`), adicionar `aria-hidden="true"` ao SVG decorativo `animate-rover-bob`, adicionar espaço entre `Total` e `USD` e incluir `aria-live="polite"` no resumo financeiro de `/rovers/:code`.
4. **[Produto — Baixa]** Alinhar comportamento de `/lookup` com `/reservation` (mover foco ao input no erro de campo vazio e diferenciar visual/semanticamente erro de campo vazio de "Nenhuma reserva encontrada").
5. **[Automação]** Habilitar `baseURL` por variável de ambiente em [playwright.config.ts](file:///c:/Metodo-ADT/roverride-tests/playwright.config.ts), priorizar `getByRole` / `getByLabel` e usar `data-testid` / `data-rover-code` para desambiguação de cards e validação de valores (`order-total`).
6. **[Automação]** Adicionar testes para os fluxos não exercitados nesta auditoria (RF-08, RF-09, RF-21 a RF-31, RF-34 a RF-36 e RF-41 a RF-45) com massa isolada no banco de dados e `page.clock` para temporizadores de 60s e 75s/15s.
