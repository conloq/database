# Banco de Dados: Mash

A fonte do schema da API são as [migrations do Back-End na revisão atual](https://github.com/conloq/Back-End/tree/main/migrations). Em 21/10/2026, uma consulta somente de leitura confirmou que o banco local `mash` corresponde às migrations da revisão então examinada nos itens descritos abaixo. [Evidências e reprodução](evidencias/README.md).

## Banco atual e ambiente conferido

| Item | Observado |
|---|---|
| Servidor local | MariaDB 10.4.32, acessado pelo dialeto MySQL do Sequelize |
| Banco | `mash` |
| Tabelas de negócio | `users`, `recipes`, `temperatures`; as migrations de 29/10 e 02/11 criam também `lots` e `login_history` (ver abaixo) |
| Controle de migrations | `SequelizeMeta`, com cinco migrations registradas na conferência do banco local de 28/10/2026; o Back-End tem sete desde 02/11 |
| Engine | InnoDB |
| Collation das tabelas de negócio | `utf8mb4_general_ci` |
| Collation de `SequelizeMeta` | `utf8_unicode_ci` |
| Sensibilidade a caixa | `lower_case_table_names=0` |
| Fonte das migrations | [`conloq/Back-End/migrations`](https://github.com/conloq/Back-End/tree/main/migrations) (conferência de 21/10/2026) |

MariaDB é a versão observada no ambiente local. A configuração da aplicação usa o dialeto `mysql`; a implantação planejada com MySQL externo deve ser conferida separadamente. Esta evidência não comprova o banco publicado.

### Atualização da fonte em 28/10/2026

Em 24/10 entrou a migration `20261024120000-criar-tabela-sessions`, para a sessão do frontend EJS. Em 28/10 o frontend passou a ser Next.js (React), que guarda o JWT no navegador e não conecta ao banco; a migration `20261028120000-remover-tabela-sessions` removeu a tabela. Naquela data, com as cinco migrations aplicadas, o schema da API tinha só `users`, `recipes` e `temperatures`; `lots` dependia da [#31 do conloq/mash](https://github.com/conloq/mash/issues/31) e entrou em 29/10 (ver a atualização de 02/11). O MER implementado e o modelo planejado estão em diagramas separados.

### Atualização da fonte em 02/11/2026

Duas migrations novas entraram no Back-End: `20261029120000-criar-tabela-lot` ([conloq/Back-End#35](https://github.com/conloq/Back-End/pull/35), da #31) e `20261102120000-criar-tabela-login-history` ([conloq/Back-End#37](https://github.com/conloq/Back-End/pull/37), da [#102](https://github.com/conloq/mash/issues/102)). Com elas, o schema da API passa a ter `users`, `recipes`, `temperatures`, `lots` e `login_history`. Essas duas tabelas ainda não foram conferidas por consulta a um banco; a tabela "Banco atual e ambiente conferido" acima continua sendo a observação de 28/10.

O despejo `schema-api.sql` e os arquivos de `evidencias/` são observações de 21/10, de antes da criação e da remoção de `sessions`; as três tabelas de negócio que eles descrevem são as mesmas do schema atual.

## Entidades implementadas nas migrations atuais

O arquivo [`diagrama_mer_mash.mmd`](diagrama_mer_mash.mmd) contém as cinco tabelas de negócio criadas pelas migrations: `users`, `recipes`, `temperatures`, `lots` e `login_history`. `SequelizeMeta` foi omitida por ser tabela administrativa do Sequelize, não parte do MER de negócio.

```mermaid
erDiagram
    users ||--o{ recipes : possui
    recipes ||--o{ temperatures : possui
    users ||--o{ lots : possui
    recipes ||--o{ lots : possui
    users ||--o{ login_history : registra

    users {
        INT id PK
        VARCHAR name
        VARCHAR email UK
        VARCHAR phone "nullable"
        VARCHAR password
        VARCHAR url_image "nullable"
        DATETIME created_at
        DATETIME updated_at
    }
    recipes {
        INT id PK
        VARCHAR name
        INT user_id FK
        DATETIME created_at
        DATETIME updated_at
    }
    temperatures {
        INT id PK
        INT max_temperature_ramp
        INT min_temperature_ramp
        INT max_temperature_limit
        INT min_temperature_limit
        TIME timer
        TIME initialization
        TIME ideal_time
        INT order_ramp "nullable"
        INT recipe_id FK
        DATETIME created_at
        DATETIME updated_at
    }
    lots {
        INT id PK
        VARCHAR name
        INT user_id FK
        INT recipe_id FK
        DATETIME mash_start
        ENUM status "active ou completed"
        DATETIME created_at
        DATETIME updated_at
    }
    login_history {
        INT id PK
        VARCHAR ip_address
        DATETIME logged_at
        VARCHAR location
        BOOLEAN status "nullable"
        INT user_id FK
        DATETIME created_at
        DATETIME updated_at
    }
```

Cada receita pertence a um usuário, cada rampa pertence a uma receita e cada lote pertence a um usuário e a uma receita. Cada acesso em `login_history` pertence a um usuário. Todas as chaves estrangeiras são obrigatórias e usam `ON DELETE CASCADE` e `ON UPDATE CASCADE`; em `lots`, a API recusa antes excluir receita que tenha lote (`409`).

## Entidades planejadas, ainda sem migrations na `main`

O arquivo [`diagrama_mer_planejado.mmd`](diagrama_mer_planejado.mmd) separa as entidades previstas e a adição `temperatures.active_temperature`. `lots` (29/10/2026) e `login_history` (02/11/2026) saíram deste bloco porque já têm migration; `analyses` não possui migration na `main` (escopo vigente no roteiro [conloq/documentation#56](https://github.com/conloq/documentation/issues/56), antigo `conloq/mash#66`). `iodine_configs` vem do schema complementar, ainda sem migration da API. Os nomes `Telemetria_IOT` e `Registro`, citados na #87, não têm definição canônica de colunas e por isso não foram desenhados. Nenhum desses elementos representa o schema atualmente aplicado à API.

## Colunas físicas do modelo atualizado

As tabelas originais abaixo mostram os tipos observados; adições do complemento estão identificadas separadamente.

JSON e atributos dos models usam camelCase; tabelas e colunas físicas usam snake_case, com `define: { underscored: true }`. Exemplos: `urlImage → url_image`, `userId → user_id`, `recipeId → recipe_id`, `orderRamp → order_ramp` e `createdAt → created_at`.

### `users`

| Coluna | Tipo observado | Aceita NULL | Chave / default |
|---|---|---|---|
| `id` | `int(11)` | Não | PK, auto incremento |
| `name` | `varchar(255)` | Não | - |
| `email` | `varchar(255)` | Não | UNIQUE |
| `phone` | `varchar(255)` | Sim | - |
| `password` | `varchar(255)` | Não | - |
| `url_image` | `varchar(255)` | Sim | - |
| `created_at` | `datetime` | Não | default current_timestamp() |
| `updated_at` | `datetime` | Não | default current_timestamp() |

### `recipes`

| Coluna | Tipo observado | Aceita NULL | Chave / default |
|---|---|---|---|
| `id` | `int(11)` | Não | PK, auto incremento |
| `name` | `varchar(255)` | Não | - |
| `user_id` | `int(11)` | Não | FK → users.id |
| `created_at` | `datetime` | Não | default current_timestamp() |
| `updated_at` | `datetime` | Não | default current_timestamp() |

### `temperatures`

| Coluna | Tipo observado | Aceita NULL | Chave / default |
|---|---|---|---|
| `id` | `int(11)` | Não | PK, auto incremento |
| `max_temperature_ramp` | `int(11)` | Não | - |
| `min_temperature_ramp` | `int(11)` | Não | - |
| `max_temperature_limit` | `int(11)` | Não | - |
| `min_temperature_limit` | `int(11)` | Não | - |
| `timer` | `time` | Não | - |
| `initialization` | `time` | Não | - |
| `ideal_time` | `time` | Não | - |
| `order_ramp` | `int(11)` | Sim | - |
| `active_temperature` | `boolean` | Não | Adição do complemento, ainda não aplicada; default FALSE |
| `recipe_id` | `int(11)` | Não | FK → recipes.id |
| `created_at` | `datetime` | Não | default current_timestamp() |
| `updated_at` | `datetime` | Não | default current_timestamp() |

`users.email` possui índice único. O banco não tem UNIQUE composto em `recipes(user_id, name)`; a regra de nome de receita por usuário pertence à aplicação. `updated_at` é mantido pelo Sequelize nas operações da aplicação, sem cláusula `ON UPDATE` no DDL observado.

### `lots` (migration `20261029120000-criar-tabela-lot`)

| Coluna | Tipo de referência | Aceita NULL | Chave / default |
|---|---|---|---|
| `id` | `int` | Não | PK, auto incremento |
| `name` | `varchar(255)` | Não | - |
| `user_id` | `int` | Não | FK → users.id |
| `recipe_id` | `int` | Não | FK → recipes.id |
| `mash_start` | `datetime` | Não | default CURRENT_TIMESTAMP |
| `status` | `enum('active', 'completed')` | Não | default active |
| `created_at` | `datetime` | Não | default CURRENT_TIMESTAMP |
| `updated_at` | `datetime` | Não | default CURRENT_TIMESTAMP |

### `iodine_configs` (complemento, ainda não aplicado)

| Coluna | Tipo de referência | Aceita NULL | Chave / default |
|---|---|---|---|
| `id` | `int` | Não | PK, auto incremento |
| `first_collection_time` | `time` | Não | - |
| `test_interval` | `time` | Não | - |
| `max_tests` | `int` | Não | - |
| `recipe_id` | `int` | Não | FK → recipes.id |
| `created_at` | `datetime` | Não | default CURRENT_TIMESTAMP |
| `updated_at` | `datetime` | Não | default CURRENT_TIMESTAMP |

### `login_history` (migration `20261102120000-criar-tabela-login-history`)

| Coluna | Tipo de referência | Aceita NULL | Chave / default |
|---|---|---|---|
| `id` | `int` | Não | PK, auto incremento |
| `ip_address` | `varchar(255)` | Não | - |
| `logged_at` | `datetime` | Não | default CURRENT_TIMESTAMP |
| `location` | `varchar(255)` | Não | - |
| `status` | `boolean` | Sim | - |
| `user_id` | `int` | Não | FK → users.id, CASCADE |
| `created_at` | `datetime` | Não | default CURRENT_TIMESTAMP |
| `updated_at` | `datetime` | Não | default CURRENT_TIMESTAMP |

Índices: `idx_login_history_user_id` e `idx_login_history_logged_at`. `status` é `true` quando o IP já tinha aparecido antes na mesma conta; não indica se o login deu certo, porque só logins bem-sucedidos são gravados.

## Como criar e evoluir o schema

No clone do Back-End, configure as variáveis `DB_*` para o ambiente desejado. Crie um banco vazio quando necessário e execute:

```bash
npm run db:migrate
npm start
```

`npm start` já executa `prestart` com as migrations. Não usar `sync()` como fonte paralela de criação. Depois de uma migration aplicada em ambiente compartilhado/publicado, mudanças de schema entram por nova migration.

Os testes de schema que criam dados ou fazem rollback devem usar banco descartável, separado do banco de trabalho. Para conferir o banco existente, use somente as consultas de metadados em `evidencias/consultas-schema.sql`.

## Implementado, planejado e simulado

- Implementado e observado: `users`, `recipes`, `temperatures` e `SequelizeMeta`.
- Implementado nas migrations, sem conferência em banco: `lots` ([#31](https://github.com/conloq/mash/issues/31)) e `login_history` ([#102](https://github.com/conloq/mash/issues/102)).
- Escopo por semestre e funcionalidades fora do banco atual: consultar o roteiro [conloq/documentation#56](https://github.com/conloq/documentation/issues/56) e a documentação geral em [`conloq/documentation`](https://github.com/conloq/documentation/blob/main/geral/README.md).
- Sensores, leituras IoT, reprocessamento e avaliações são futuros; não aparecem no MER como implementados.

## Complemento de schema solicitado em 21/10/2026

Por solicitação do Haimon, somente neste repositório, o [SQL complementar](schema-complementar.sql) acrescenta as estruturas abaixo à base descrita em `schema-api.sql`. São definições de referência e não devem ser aplicadas manualmente. Desde então, `lots` e `login_history` foram adotadas por migrations do Back-End; `active_temperature` e `iodine_configs` continuam sem migration. As evidências anteriores continuam descrevendo apenas o schema observado. O [diagrama complementar](diagrama_mer_complementar.mmd) mostra as adições e seus vínculos, abreviando as entidades existentes.

| Adição | Origem e campos |
|---|---|
| `temperatures.active_temperature` | Equivalente de `temperaturas.temperatura_ativa`: BOOLEAN obrigatório, default FALSE; preserva `order_ramp`. Não impõe unicidade de rampa ativa por receita, assim como o legado |
| `lots` | Contrato da [#31](https://github.com/conloq/mash/issues/31): `id`, `name`, `user_id`, `recipe_id`, `mash_start`, `status`, `created_at`, `updated_at`; status `active`/`completed`, default `active` |
| `iodine_configs` | Equivalente de `iodos`: `tempo_primeira_coleta → first_collection_time`, `intervalo_testes → test_interval`, `qtd_max_testes → max_tests`, `receita_id → recipe_id`, além de id e timestamps |
| `login_history` | Equivalente de `Historico_Logins`: `endereco_ip → ip_address`, `data_hora → logged_at`, `localidade → location`, `status`, `usuario_id → user_id`, além de id e timestamps; status continua anulável |

As colunas novas seguem inglês e snake_case. As tabelas novas usam InnoDB e `utf8mb4_general_ci`. O SQL preserva a exclusão em cascata dos vínculos legados de configuração e histórico; para lotes, usa RESTRICT na exclusão de usuário/receita. A migration adotada para `lots` usa CASCADE e a API bloqueia a exclusão de receita com lote. O vínculo entre lote e receita do mesmo usuário precisa de validação na futura API. Os timestamps seguem o padrão atual: default de cadastro; atualização de `updated_at` pela aplicação, sem `ON UPDATE` automático.

Para validar o DDL, usar banco vazio descartável: primeiro `schema-api.sql`, depois `schema-complementar.sql`, uma única vez. O complemento não tem DROP, não copia dados legados e não deve ser aplicado manualmente ao banco da API. A adoção pela aplicação exige novas migrations e alinhamento dos models, em trabalho separado.

## Arquivos

| Arquivo | Papel |
|---|---|
| `schema-api.sql` | DDL de referência obtido de SHOW CREATE TABLE do banco local; sem dados e sem DROP; não substitui migrations nem deve ser importado no banco de trabalho |
| `diagrama_mer_mash.mmd` | MER das tabelas criadas pelas migrations do Back-End; renderizado neste README |
| `schema-complementar.sql` | Adições solicitadas: active_temperature, lotes, configuração de iodo e histórico de login; referência, das quais lotes e histórico de login já têm migration |
| `diagrama_mer_complementar.mmd` | Adições e relacionamentos do complemento; entidades existentes abreviadas |
| `evidencias/` | Metadados, resultado da comparação e consultas de leitura para reprodução |
| `mash.sql` | Script histórico do app legado `cervejaria`; contém DROP e não corresponde à API atual |
| `legacy/README.md` | Documentação anterior, preservada como histórico |

O SQL legado fica preservado para rastreabilidade. Não executar `mash.sql` para criar ou atualizar o banco da API. Não há dados de usuários ou credenciais nos arquivos de evidência.

## Como contribuir

Este repo segue o fluxo de trabalho do Mash, o mesmo dos outros repos da org, sem fluxo próprio: issue neste repo pelo template "Especificação", Draft até ser checada, Ready só na Sprint Planning, branch `<tipo>/<N>-<descricao-curta>`, PR com `Closes #N` e merge pelo Haimon. Passo a passo e mapa de onde criar cada issue: [`conloq/.github/FLUXO.md`](https://github.com/conloq/.github/blob/main/FLUXO.md). Migration que muda o schema da API é issue do `conloq/Back-End` (as migrations ficam lá).
