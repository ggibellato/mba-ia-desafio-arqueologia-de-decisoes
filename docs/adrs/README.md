# Decisões arquiteturais da Horalis

Esta pasta registra, em ADRs (Architecture Decision Records) no formato MADR (Markdown Architectural Decision Records), as decisões arquiteturais da Horalis de 2019 a 2025, reconstruídas a partir do código, do histórico do git e dos rastros exportados em `contexto/`, `docs/ARQUITETURA.md` e `docs/postmortems/`.

Cada ADR traz o status, a data em que a decisão foi fechada, as relações com as outras e, ao fim, as evidências: commits, arquivos e rastros. O que as fontes não respondem está marcado como **Needs Input**. A ADR-013 registra uma divergência entre fontes sobre o motivo da decisão e diz qual fonte adotou.

Os status seguem o ciclo de vida do MADR: `Accepted` (vigente) e `Superseded` (substituída por outra ADR, que aponta de volta).

## Linha do tempo

| Nº | Decisão | Status | Data | Relações |
|---|---|---|---|---|
| ADR-001 | [Monólito PHP/Laravel com o painel renderizado no servidor em Blade](ADR-001-monolito-laravel-com-painel-blade.md) | Accepted | 2019-04-01 | — |
| ADR-002 | [PostgreSQL como banco de dados](ADR-002-postgresql-como-banco-de-dados.md) | Accepted | 2019-04-01 | — |
| ADR-003 | [Isolamento dos dados por um schema PostgreSQL por clínica](ADR-003-um-schema-por-clinica.md) | Superseded | 2019-04-02 | superseded by ADR-013; depends on ADR-002 |
| ADR-004 | [Sentry para rastreamento de erros](ADR-004-sentry-para-rastreamento-de-erros.md) | Accepted | 2019-09-10 | — |
| ADR-005 | [Fila Redis com worker dedicado para o envio de lembretes](ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md) | Accepted | 2020-02-12 | relates to ADR-009 |
| ADR-006 | [Interface de canal de lembrete e SMS via Twilio](ADR-006-interface-de-canal-de-lembrete-e-sms-via-twilio.md) | Accepted | 2020-03-10 | depends on ADR-005; amended by ADR-014 |
| ADR-007 | [API REST versionada na URL (`/api/v1`) no mesmo monólito](ADR-007-api-rest-versionada-na-url.md) | Accepted | 2021-02-17 | depends on ADR-001 |
| ADR-008 | [Autenticação da API do paciente com Laravel Sanctum (token opaco, um por dispositivo)](ADR-008-autenticacao-da-api-com-sanctum.md) | Accepted | 2021-02-17 | depends on ADR-007; depends on ADR-003; amended by ADR-013 |
| ADR-009 | [Migração da VPS única para a AWS (RDS, ElastiCache e balanceador)](ADR-009-migracao-da-vps-para-a-aws.md) | Accepted | 2021-06-07 | relates to ADR-005 |
| ADR-010 | [Anexos no S3 com download por URL pré-assinada](ADR-010-anexos-no-s3-com-url-pre-assinada.md) | Accepted | 2021-08-10 | depends on ADR-009; relates to ADR-011 |
| ADR-011 | [Sessão do painel no Redis](ADR-011-sessao-do-painel-no-redis.md) | Accepted | 2021-08-10 | depends on ADR-005; depends on ADR-009; relates to ADR-010 |
| ADR-012 | [Criptografia de campo para CPF e notas clínicas, com hash do CPF para a busca](ADR-012-criptografia-de-campo-e-hash-do-cpf.md) | Accepted | 2022-05-04 | — |
| ADR-013 | [Schema único com tenant_id e escopo global na aplicação](ADR-013-schema-unico-com-tenant-id.md) | Accepted | 2022-05-20 | supersedes ADR-003; depends on ADR-012; amends ADR-008 |
| ADR-014 | [WhatsApp como canal principal dos lembretes, direto na Cloud API da Meta, com fallback para SMS](ADR-014-whatsapp-como-canal-principal-com-fallback-sms.md) | Accepted | 2023-09-12 | amends ADR-006 |

## Relações entre as decisões

Cada seta é uma relação declarada nos metadados das ADRs (uma seta por par). As relações `superseded by` e `amended by` aparecem como a seta da outra ponta (`supersedes`, `amends`).

```mermaid
graph LR
  ADR001["ADR-001: Monólito Laravel com painel Blade"]
  ADR002["ADR-002: PostgreSQL"]
  ADR003["ADR-003: Um schema por clínica (Superseded)"]
  ADR004["ADR-004: Sentry"]
  ADR005["ADR-005: Fila Redis com worker dedicado"]
  ADR006["ADR-006: Interface de canal + SMS (Twilio)"]
  ADR007["ADR-007: API REST /api/v1"]
  ADR008["ADR-008: Autenticação da API com Sanctum"]
  ADR009["ADR-009: Migração da VPS para a AWS"]
  ADR010["ADR-010: Anexos no S3 com URL pré-assinada"]
  ADR011["ADR-011: Sessão do painel no Redis"]
  ADR012["ADR-012: Criptografia de campo + hash do CPF"]
  ADR013["ADR-013: Schema único com tenant_id"]
  ADR014["ADR-014: WhatsApp com fallback para SMS"]

  ADR003 -->|depends on| ADR002
  ADR005 -->|relates to| ADR009
  ADR006 -->|depends on| ADR005
  ADR007 -->|depends on| ADR001
  ADR008 -->|depends on| ADR007
  ADR008 -->|depends on| ADR003
  ADR010 -->|depends on| ADR009
  ADR010 -->|relates to| ADR011
  ADR011 -->|depends on| ADR005
  ADR011 -->|depends on| ADR009
  ADR013 -->|supersedes| ADR003
  ADR013 -->|depends on| ADR012
  ADR013 -->|amends| ADR008
  ADR014 -->|amends| ADR006
```

A ADR-004 (Sentry) não tem relação com as outras: nenhuma fonte a liga a outra decisão.

## Candidatos avaliados que não viraram ADR

Uma decisão pede ADR quando passa pela regra dos 3 Es: é **estrutural** (molda o sistema e é cara de desfazer), **evidente** (dá para apontar onde ela está no código ou no histórico) e **estável** (vale por um tempo, não é teste nem arranjo provisório). Os candidatos abaixo foram levantados nas mesmas fontes e ficaram de fora pelo "E" indicado.

| Candidato | Evidência | Por que não é ADR (3 Es) |
|---|---|---|
| Lembrete enviado por e-mail, de forma síncrona, dentro do comando agendado (2019) | `2187466`; `contexto/slack/arquitetura.md:7-8` | Não **estável**: nasceu provisório ("por enquanto síncrono mesmo, são 3 clínicas") e foi trocado pela fila oito meses depois. Aparece como contexto da [ADR-005](ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md). |
| Busca de pacientes com Laravel Scout + Meilisearch (2023) | `a08461f`, `c99efbb`; `contexto/slack/geral.md:65-81` | Não **estável**: foi um teste de duas semanas, revertido por inteiro ("não compensou… é mais um serviço pra manter"). A busca continua no banco. |
| Upgrades do framework: Laravel 6, 8, 9 e 10 e versões do PHP | `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9`; `contexto/slack/arquitetura.md:154-156` | Não **estrutural**: manutenção de versão do mesmo framework, sem mudança de arquitetura ("nada, só dependência"). |
| Troca do php-cs-fixer pelo Pint (2023) | `d179407`; `contexto/slack/geral.md:49-58` | Não **estrutural**: ferramenta de formatação de código. |
| Ajuste de tempo limite, tentativas e espera dos jobs (2024) | `83763e2`; `contexto/slack/arquitetura.md:162-169` | Não **estrutural**: configuração dentro da fila já decidida na [ADR-005](ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md), onde o ajuste é citado. |
| Correção do fuso nos lembretes (2022) | `81c9949`; `contexto/slack/geral.md:25-42` | Não **estrutural**: correção de um defeito. |
| App do paciente em GraphQL e microsserviço da agenda (planos de 2019) | `fd9a487`; `docs/ARQUITETURA.md:69-70` | Não **evidente**: são planos que nunca viraram código (`git log -S'graphql' -i` só encontra o próprio documento). O abandono do GraphQL está como Needs Input na [ADR-007](ADR-007-api-rest-versionada-na-url.md). |
| Link de teleconsulta no agendamento (2020) | `e28ebbc`, `b753a26` | Não **estrutural**: é um campo de URL livre, digitado pela recepção, sem integração com serviço de vídeo. |
| Status "faltou" e "realizado" no agendamento (2020) | `fc66a73`; `contexto/slack/arquitetura.md:72` | Não **estrutural**: regra de negócio. |
| Lista de espera (2023) | `7af58ab`, `3f24942` | Não **estrutural**: funcionalidade de produto sobre o modelo existente. |
| Evento de mudança de status do agendamento com listeners (2022) | `8aad4ed`, `9c5c3ab` | Não **estrutural** no nível de arquitetura: mecanismo interno do framework, usado por uma funcionalidade. |
| Serviço de disponibilidade compartilhado entre painel e API (2025) | `e3b2252`, `8cd4f7d` | Não **estrutural**: refatoração interna, sem mudança de comportamento nem de componente. |
| Ambiente de desenvolvimento: MinIO trocado por s3mock, compose que migra sozinho, imagens com versão fixa | `23ac85a`, `eff7ee9`, `989d7cc`; `contexto/slack/arquitetura.md:177` | Não **estrutural**: afeta só o ambiente local, não o sistema em produção. |
| Regras de deploy: sem deploy na sexta, fora do horário comercial, congelamento no fim do ano | `contexto/slack/arquitetura.md:40`; `docs/postmortems/2022-04-12-deploy-travado.md:81` | Não **estrutural** nem **evidente** no código: são regras de processo do time. |
| Login do painel por sessão, com papéis (2019) | `4cef92a`; `docs/ARQUITETURA.md:57-59` | Não **estrutural** como escolha própria: é o padrão do framework, sem decisão registrada. A sessão em Redis tem ADR própria ([ADR-011](ADR-011-sessao-do-painel-no-redis.md)). |
| Identidade do paciente separada da equipe (2021) | `e75f608`, `7e10085` | Não **estrutural** por si: é parte da API do app e da sua autenticação ([ADR-007](ADR-007-api-rest-versionada-na-url.md), [ADR-008](ADR-008-autenticacao-da-api-com-sanctum.md)). |
| Controle de conflito de horário na aplicação (2021) | `7be0a67` | Não **estrutural**: regra de agenda implementada no código da aplicação. |

O agendador em contêiner próprio (`d93c79b`, 2021-06-15) passa nos 3 Es, mas não é uma decisão separada: é consequência da saída da VPS e está registrado na [ADR-009](ADR-009-migracao-da-vps-para-a-aws.md).

## Ordem sugerida de leitura

1. [ADR-001](ADR-001-monolito-laravel-com-painel-blade.md) e [ADR-002](ADR-002-postgresql-como-banco-de-dados.md): a base de 2019.
2. [ADR-003](ADR-003-um-schema-por-clinica.md) e [ADR-013](ADR-013-schema-unico-com-tenant-id.md), com a [ADR-012](ADR-012-criptografia-de-campo-e-hash-do-cpf.md) no meio: o isolamento entre clínicas, a decisão desfeita e a condição de criptografia.
3. [ADR-005](ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md), [ADR-006](ADR-006-interface-de-canal-de-lembrete-e-sms-via-twilio.md) e [ADR-014](ADR-014-whatsapp-como-canal-principal-com-fallback-sms.md): a evolução dos lembretes.
4. [ADR-007](ADR-007-api-rest-versionada-na-url.md) e [ADR-008](ADR-008-autenticacao-da-api-com-sanctum.md): a API do app do paciente.
5. [ADR-009](ADR-009-migracao-da-vps-para-a-aws.md), [ADR-010](ADR-010-anexos-no-s3-com-url-pre-assinada.md) e [ADR-011](ADR-011-sessao-do-painel-no-redis.md): a infraestrutura na AWS e as várias instâncias.
6. [ADR-004](ADR-004-sentry-para-rastreamento-de-erros.md): observabilidade.

O retrato do sistema de hoje está no [HLD](../HLD.md) e nos diagramas C4 em [`docs/c4/`](../c4/).
