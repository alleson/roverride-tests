# Massa de teste (Rover Ride)

O modelo de dados do Rover Ride (`docs/schemas.txt`) é **PostgreSQL (Supabase)** com apenas duas tabelas: `rovers` e `orders`. Não há tabela de clientes nem de usuários — os dados do cliente ficam nas colunas `customer_*` de `orders`.

> **Estado atual do repositório:** ainda não há `db.ts`, `types.ts`, Kysely, driver `pg` nem `@faker-js/faker` instalados em `package.json`. Não invente funções de banco que não existem. Se o repositório passar a ter um helper de banco, reutilize as funções existentes dele; enquanto não existir, pergunte antes de instalar dependências ou criar uma camada de banco.

## Tabelas e campos reais (`docs/schemas.txt`)

### `rovers` (uma unidade individual por registro)

| Campo | Tipo | Regra / Observação |
|---|---|---|
| `id` | `uuid` | Chave primária |
| `code` | `text` | Único e imutável. Padrão `RVR-` + ao menos 3 dígitos (ex.: `RVR-001`) |
| `model` | `text` | 2 a 80 caracteres |
| `seats` | `integer` | Pelo menos 1 |
| `range_km` | `integer` | > 0 |
| `max_speed_kmh` | `integer` | > 0 |
| `pressurized` | `boolean` | `true` (pressurizada) ou `false` (aberta) |
| `daily_rate` | `numeric(12,2)` | > 0, em USD |
| `description` | `text` | Até 500 caracteres (pode ser vazia) |
| `features` | `text[]` | Pode ser vazia |
| `image_url` | `text` | Opcional |
| `created_at` / `updated_at` | `timestamptz` | Datas de cadastro/alteração |

O wizard de instalação do Rover Ride cria **10 rovers** inicialmente disponíveis (`Tycho XR`, `Vega S`, `Pulsar RS`, `Artemis One`, `Orion`, `Halo`, `Meteor GT`, `Umbra`, `Selene LX`, `Atlas XL`). A disponibilidade **não** é uma coluna em `rovers` — ela é calculada a partir da ausência de reserva `confirmed` em `orders`.

### `orders` (reservas)

| Campo | Tipo | Regra / Observação |
|---|---|---|
| `id` | `uuid` | Chave primária |
| `reservation_code` | `text` | Único. Padrão `LR-` + 6 caracteres alfanuméricos maiúsculos (ex.: `LR-7D2X5Q`) |
| `rover_id` | `uuid` | FK para `rovers.id` |
| `customer_name` | `text` | 3 a 120 caracteres |
| `customer_email` | `text` | E-mail válido, armazenado em minúsculas |
| `customer_passport` | `text` | 5 a 30 caracteres, armazenado em maiúsculas |
| `customer_birth_date` | `date` | Compatível com ≥ 18 anos completos na data da reserva |
| `days_count` | `integer` | Apenas `1`, `2` ou `3` |
| `daily_rate` | `numeric(12,2)` | Preço da diária registrado no momento da reserva (snapshot) |
| `total_amount` | `numeric(14,2)` | `daily_rate × days_count`, arredondado a 2 casas |
| `status` | `text` | `confirmed` (inicial) ou `cancelled` |
| `created_at` | `timestamptz` | Data e hora da reserva |

## Regras de integridade que afetam os testes

- Há no máximo **uma reserva `confirmed` por rover** (`rover_id`) e **uma por passaporte** (`customer_passport`).
- Uma reserva `cancelled` permanece no histórico, libera o rover e o passaporte e **não** aparece na consulta.
- Um rover com qualquer reserva vinculada em `orders` **não pode ser excluído**, mesmo que todas estejam `cancelled`.
- Não há datas de retirada, devolução ou expiração automática.
- Alterar `rovers.daily_rate` depois da reserva não altera `orders.daily_rate` nem `orders.total_amount`.

## Isolamento

1. **Identificadores exclusivos por cenário:**
   - Passaporte (`customer_passport`) exclusivo em maiúsculas (5 a 30 caracteres).
   - Código de reserva (`reservation_code`) exclusivo no padrão `LR-XXXXXX`, quando semeado.
   - Código de rover (`rovers.code`) exclusivo no padrão `RVR-XXX`, quando semeado.
   Procure no repositório antes de escolher valores literais.
2. **Estado conhecido antes de agir:** garanta que o rover alvo e o passaporte estejam no estado que o cenário exige (disponível ou ocupado).
3. **Respeite o padrão de limpeza da pasta:** só introduza `afterEach` se o repositório já usar ou se o usuário pedir.
4. **Dados válidos para regras fora do teste:** nome 3–120 chars, e-mail válido, passaporte 5–30 chars em maiúsculas, nascimento com ≥ 18 anos completos hoje, `days_count` em `{1, 2, 3}`.
5. **Catálogo compartilhado:** não assuma contagem total nem posição na lista se outros testes puderem inserir/alterar rovers (exceto quando o cenário testar especificamente a ordenação RF-05 ou catálogo vazio RF-09).
6. **Não altere** os 10 rovers base nem reservas que o teste não criou.

## Credenciais e conexão

- Não há login no Rover Ride (não existe usuário de demonstração nem senha de aplicação).
- Se existir um arquivo de conexão com o banco (ex.: `db.ts`), **não altere** `DATABASE_URL`, `Pool`, SSL ou host, e **nunca copie** a connection string para a skill, resumo ou novos arquivos.

## Quando falta uma função de massa

1. Confirme no código existente do repositório quais helpers/tabelas já estão implementados. Não invente.
2. Se o **Dado** só exigir uma reserva confirmada simples e ainda não houver helper de banco, é possível criar pela própria interface **se** o cenário permitir (registre no resumo) — ou perguntar se prefere configurar o acesso ao Supabase.
3. Para estados que não são criáveis pela UI (`cancelled`, catálogo vazio, alteração de `rovers.daily_rate`, rover inexistente, concorrência), **pergunte** antes de instalar driver/Kysely ou criar camada de banco.
