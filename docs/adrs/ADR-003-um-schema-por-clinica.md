# ADR-003: Isolamento dos dados por um schema PostgreSQL por clínica

- **Status:** Superseded
- **Data:** 2019-04-02
- **Relações:** superseded by [ADR-013](ADR-013-schema-unico-com-tenant-id.md); depends on [ADR-002](ADR-002-postgresql-como-banco-de-dados.md)

## Contexto e problema

No kickoff técnico de 2019-04-02, a Horalis ia guardar dados de saúde de pacientes de várias clínicas, que a LGPD (Lei Geral de Proteção de Dados Pessoais) trata como dados sensíveis. Helena trouxe a orientação do advogado da empresa (Dr. Otávio): isolar os dados de cada clínica uns dos outros "da forma mais forte que for viável", para que "um erro de programação não exponha pacientes de uma clínica para outra" (`contexto/atas/2019-04-02-kickoff-tecnico.md:55`).

O banco já estava definido como PostgreSQL (`contexto/atas/2019-04-02-kickoff-tecnico.md:47`). Faltava decidir como separar as clínicas dentro dele.

## Fatores de decisão

- Atender a orientação jurídica de isolar os dados de saúde da forma mais forte viável (`contexto/atas/2019-04-02-kickoff-tecnico.md:55`).
- Uma consulta esquecida não pode mostrar dados de outra clínica (`contexto/atas/2019-04-02-kickoff-tecnico.md:60`).
- Custo operacional já previsto: rodar as migrations em todos os schemas e criar o schema de cada clínica nova (`contexto/atas/2019-04-02-kickoff-tecnico.md:62`).

## Opções consideradas

1. **Um schema por clínica no mesmo banco**, com as mesmas tabelas em cada um.
2. **Banco único com coluna `clinica_id` em cada tabela**, filtrando por ela nas consultas. Descartada "pelo risco de vazamento de dados entre clínicas: basta uma consulta sem o filtro para mostrar dados de outra clínica" (`contexto/atas/2019-04-02-kickoff-tecnico.md:59-60`).

**Needs Input:** a ata registra só essas duas opções. Falta saber se banco por clínica ou isolamento por linha no próprio PostgreSQL (row-level security) foram consideradas e por que não foram escolhidas.

## Decisão

Registro da ata: "**Decidido:** isolamento por **um schema por clínica** no banco" (`contexto/atas/2019-04-02-kickoff-tecnico.md:57`). Cada clínica ganha o seu schema (`clinica_<slug>`) com as mesmas tabelas, e a aplicação identifica a clínica pelo usuário logado e aponta para o schema certo em cada requisição. O motivo é a orientação do advogado sobre a LGPD, somada ao argumento de que, com schemas separados, "uma consulta esquecida não enxerga outra clínica" (`contexto/atas/2019-04-02-kickoff-tecnico.md:60`). A responsabilidade ficou com Rafael (`contexto/atas/2019-04-02-kickoff-tecnico.md:62`, `:70`).

Implementação, em maio de 2019:

- `3b304c1` (2019-05-06): tabela de clínicas com o nome do schema de cada uma e o gerenciador de schemas.
- `7a4da6a` (2019-05-08): migrations das tabelas da clínica separadas e `search_path` trocado por middleware a cada requisição.
- `797ec44` (2019-05-10): comando `tenants:migrate`, que aplica as migrations da clínica em cada schema.
- `47031f4` (2019-05-17): comando `tenants:criar`, para entrar uma clínica nova.

O modelo ficou descrito em `docs/ARQUITETURA.md:23-35`, com a mesma justificativa de LGPD (`:28`). Esta decisão foi substituída pela [ADR-013](ADR-013-schema-unico-com-tenant-id.md), e o código do schema por clínica foi removido em `827b1b7` (2022-06-28).

## Consequências

### Positivas

- Os dados de cada clínica ficam em schemas separados: uma consulta sem filtro não alcança outra clínica (`contexto/atas/2019-04-02-kickoff-tecnico.md:60`).
- O isolamento passou a ser verificável na troca do `search_path`: Juliana testou com dois schemas em 2019-05-14 (`contexto/slack/arquitetura.md:5`).

### Negativas

- Toda migration precisa rodar em todos os schemas, e cada clínica nova exige a criação de um schema (`contexto/atas/2019-04-02-kickoff-tecnico.md:62`).
- O desenho da API em 2021 dependeu do modelo: o token de acesso do paciente ficava "no schema da clínica", e o aplicativo mandava o identificador da clínica no login (`contexto/slack/arquitetura.md:94-95`).
- O custo da migração cresceu com o número de clínicas: em 2022-04-12, com 380 schemas e cerca de 50 segundos por schema, a migration levaria mais de 5 horas (`contexto/slack/arquitetura.md:140-141`).

**Needs Input:** a ata não registra estimativa de crescimento do número de clínicas em 2019. Falta saber se o custo linear das migrations foi avaliado contra uma escala esperada.

## Evidências

- **Commits:** `3b304c1` (2019-05-06), `7a4da6a` (2019-05-08), `797ec44` (2019-05-10), `47031f4` (2019-05-17); remoção em `827b1b7` (2022-06-28).
- **Arquivos (na história, ausentes do HEAD):** `app/Http/Middleware/DefinirSchemaTenant.php`, `app/Tenancy/GerenciadorSchemas.php`, `app/Console/Commands/TenantsMigrate.php`, `app/Console/Commands/CriarTenant.php`. Rastro no HEAD: `database/migrations/2019_05_06_140000_create_tenants_table.php`.
- **Rastros:** `contexto/atas/2019-04-02-kickoff-tecnico.md:55-62` (decisão, motivo e alternativa); `docs/ARQUITETURA.md:23-35`; `contexto/slack/arquitetura.md:5-6`, `:94-95`, `:140-141`.
