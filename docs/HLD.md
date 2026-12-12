# HLD da Horalis — estado atual

HLD (High Level Design, desenho de alto nível) da Horalis como ela está no HEAD do repositório. Cada afirmação foi conferida no código, no `docker-compose.yml` ou nos rastros (`contexto/`, `docs/postmortems/`). As escolhas que têm ADR vigente linkam a ADR, onde estão o porquê e as evidências.

O que existe só em produção, fora do repositório (AWS, balanceador, pipeline de deploy), vem dos rastros e está dito assim. O ambiente descrito pelo código é o do `docker-compose.yml`, que é o de desenvolvimento.

## Objetivo técnico

A Horalis é um SaaS (Software as a Service, software como serviço) de agendamento para clínicas. O sistema precisa:

- dar à recepção e aos profissionais de cada clínica um painel web para agenda, pacientes, profissionais, anexos e lista de espera;
- dar ao paciente, pelo app de celular, uma API para ver horários livres, marcar, listar e cancelar consultas;
- avisar o paciente da consulta com antecedência de 24 horas (`config/lembretes.php:5`), por WhatsApp e, se não for possível, por SMS;
- manter os dados de centenas de clínicas no mesmo sistema sem que uma enxergue os dados de outra. Em fevereiro de 2025 eram 900 clínicas ativas (`contexto/slack/geral.md:125`);
- proteger dados pessoais e de saúde dos pacientes, tratados pela LGPD (Lei Geral de Proteção de Dados Pessoais) como sensíveis.

## Arquitetura geral

Um monólito Laravel 10 em PHP 8.2 (`composer.json`) que serve o painel em Blade e a API do app no mesmo código ([ADR-001](adrs/ADR-001-monolito-laravel-com-painel-blade.md), [ADR-007](adrs/ADR-007-api-rest-versionada-na-url.md)). O trabalho assíncrono (lembretes) roda num processo `worker` separado, alimentado por uma fila no Redis e disparado por um processo `scheduler` ([ADR-005](adrs/ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md)).

```
navegador (recepção) ─┐                                      ┌─> PostgreSQL (dados de todas as clínicas)
                      ├─> nginx ─> app (PHP-FPM, Laravel) ───┼─> Redis (sessão, cache, fila)
app do paciente ──────┘                                      ├─> armazenamento S3 (grava anexos, assina URLs)
                                                             └─> Sentry (erros)
navegador ─(URL pré-assinada)─> armazenamento S3 (download direto do anexo)

scheduler (schedule:work) ─> lembretes:enfileirar ─> PostgreSQL (seleção) ─> Redis (fila notificacoes)
worker ─> Redis (fila) ─> PostgreSQL (agendamento) ─> WhatsApp (Meta) / SMS (Twilio)
```

Os containers do `docker-compose.yml`:

| Container | Tecnologia | Papel |
|---|---|---|
| `nginx` | nginx 1.27.5 | Recebe HTTP na porta 8080, serve `public/` e repassa o PHP ao `app` por FastCGI (`docker/nginx/default.conf`) |
| `app` | PHP-FPM com Laravel 10 (imagem de `docker/Dockerfile`) | Painel, API e regras de negócio; a cada subida espera o banco e roda as migrations, e o seed só quando não há clínica (`docker/entrypoint.sh:4-15`, `database/seeders/DatabaseSeeder.php:12`) |
| `worker` | a mesma imagem do `app` | `queue:work redis --queue=notificacoes,default --tries=3 --timeout=60` (`docker-compose.yml:42`) |
| `scheduler` | a mesma imagem do `app` | `schedule:work`, que dispara `lembretes:enfileirar` a cada 10 minutos (`app/Console/Kernel.php:15`) |
| `postgres` | PostgreSQL 16.15 | Banco único de todas as clínicas ([ADR-002](adrs/ADR-002-postgresql-como-banco-de-dados.md)); a subida cria também o banco de testes `horalis_test` (`docker/postgres/criar-banco-testes.sql`) |
| `redis` | Redis 7.2.16 | Fila, cache e sessão |
| `s3` | adobe/s3mock 4.7.0 | Simula, no desenvolvimento, o armazenamento de objetos compatível com S3 usado para anexos; exposto na porta 9090 porque o navegador baixa o anexo direto dele ([ADR-010](adrs/ADR-010-anexos-no-s3-com-url-pre-assinada.md)) |

Em produção, segundo os rastros de 2021 e 2022 (nada mais recente descreve a infraestrutura), a aplicação roda na AWS desde 2021, com PostgreSQL gerenciado (RDS), Redis gerenciado (ElastiCache), duas instâncias da aplicação atrás de um balanceador e um contêiner de worker (`contexto/slack/arquitetura.md:105`, `docs/postmortems/2022-04-12-deploy-travado.md:28-31`; [ADR-009](adrs/ADR-009-migracao-da-vps-para-a-aws.md)). Essa infraestrutura não está no repositório.

## Componentes

Componentes do container `app`, por responsabilidade:

| Componente | Onde | O que faz |
|---|---|---|
| Painel | `routes/web.php`, `app/Http/Controllers/*.php`, `resources/views/`, `public/css/painel.css` | Telas Blade de agenda, agendamentos, pacientes, profissionais, anexos e lista de espera, renderizadas no servidor |
| API v1 do app | `routes/api.php`, `app/Http/Controllers/Api/V1/`, `app/Http/Resources/AgendamentoResource.php` | Token do paciente, horários livres, agendamentos (listar, criar, reagendar, cancelar) ([ADR-007](adrs/ADR-007-api-rest-versionada-na-url.md)) |
| Autenticação | `app/Http/Controllers/Auth/LoginController.php`, `app/Http/Controllers/Api/V1/AuthController.php` | Sessão para a equipe; token Sanctum para o paciente, criado a cada login e rotulado com o nome do dispositivo (`app/Http/Controllers/Api/V1/AuthController.php:36`) ([ADR-008](adrs/ADR-008-autenticacao-da-api-com-sanctum.md)) |
| Isolamento entre clínicas | `app/Tenancy/`, `app/Http/Middleware/IdentificarTenant.php` | Middleware `tenant` define a clínica da requisição a partir do usuário (ou do dono do token); a trait `BelongsToTenant` aplica um escopo global por `tenant_id` e o preenche na criação ([ADR-013](adrs/ADR-013-schema-unico-com-tenant-id.md)) |
| Agenda e disponibilidade | `app/Agenda/Disponibilidade.php`, `config/feriados.php` | Calcula horários livres a partir das faixas, bloqueios, feriados e agendamentos; usado pelo painel e pela API |
| Lembretes | `app/Console/Commands/EnfileirarLembretes.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Lembretes/` | Seleciona os agendamentos das próximas 24 horas, enfileira um job por lembrete e envia pela cadeia de canais ([ADR-005](adrs/ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md), [ADR-006](adrs/ADR-006-interface-de-canal-de-lembrete-e-sms-via-twilio.md), [ADR-014](adrs/ADR-014-whatsapp-como-canal-principal-com-fallback-sms.md)) |
| Anexos | `app/Anexos/ArmazenamentoAnexos.php`, `app/Http/Controllers/AnexoController.php` | Grava no armazenamento S3 e entrega o download por URL temporária de 10 minutos ([ADR-010](adrs/ADR-010-anexos-no-s3-com-url-pre-assinada.md)) |
| Criptografia de campo | `app/Criptografia/HashCpf.php`, `app/Models/Paciente.php`, `app/Models/Agendamento.php`, `app/Console/Commands/CriptografarDadosPacientes.php` | Cifra `cpf` e `notas_clinicas` e guarda o `cpf_hash` para a busca; o comando `pacientes:criptografar` converte dados antigos ([ADR-012](adrs/ADR-012-criptografia-de-campo-e-hash-do-cpf.md)) |
| Eventos de agenda | `app/Events/AgendamentoStatusAlterado.php`, `app/Listeners/` | A mudança de status dispara um evento; um listener registra no log e outro marca a lista de espera |
| Relatório de faltas | `app/Console/Commands/RelatorioFaltas.php` | Comando `relatorios:faltas {clinica} --mes` que conta faltas por profissional |

## Fluxo de requisição

**Painel (recepção marca uma consulta):**

1. O navegador envia `POST /agendamentos` ao `nginx`, que repassa ao PHP-FPM no `app` (`docker/nginx/default.conf`).
2. O grupo de rotas exige sessão (`auth`) e a clínica (`tenant`) (`routes/web.php:21`). A sessão vem do Redis ([ADR-011](adrs/ADR-011-sessao-do-painel-no-redis.md)), e o middleware `IdentificarTenant` define a clínica do usuário logado (`app/Http/Middleware/IdentificarTenant.php`).
3. O `AgendamentoController` valida os dados, confere bloqueios e conflito de horário e grava. O escopo global filtra as consultas por `tenant_id`, e o gancho `creating` da trait `BelongsToTenant` preenche o `tenant_id` do registro novo (`app/Tenancy/BelongsToTenant.php:15-21`).
4. O PostgreSQL guarda o agendamento; a resposta é uma página Blade renderizada no servidor.

**App do paciente (marca uma consulta):**

1. `POST /api/v1/auth/token` com e-mail, senha e o slug da clínica devolve um token Bearer (`app/Http/Controllers/Api/V1/AuthController.php`).
2. As outras rotas da API exigem o token (`auth:sanctum`) e a clínica, tirada do dono do token (`routes/api.php:11`).
3. `GET /api/v1/horarios` consulta o serviço de disponibilidade; `POST /api/v1/agendamentos` grava com trava no profissional e responde `409` se o horário foi ocupado no meio do caminho (`7be0a67`).

**Download de anexo:** `GET /anexos/{id}` confere sessão e clínica e redireciona o navegador para uma URL pré-assinada de 10 minutos; o arquivo vem direto do armazenamento S3, sem passar pelo `app` (`app/Http/Controllers/AnexoController.php:26-30`, endpoint público em `config/filesystems.php:56`).

**Lembrete:**

1. O `scheduler` roda `lembretes:enfileirar` a cada 10 minutos, sem sobreposição (`app/Console/Kernel.php:15`).
2. Para cada clínica, o comando seleciona os agendamentos ativos das próximas 24 horas sem lembrete e despacha um job por agendamento na fila `notificacoes`, com uma trava de uma hora no cache por agendamento (`app/Console/Commands/EnfileirarLembretes.php:21-37`).
3. O `worker` consome o job, que confere se o lembrete ainda é devido e chama a cadeia de canais: WhatsApp pela Cloud API da Meta para quem deu o aceite e, se não houver aceite ou a mensagem falhar, SMS pelo Twilio (`app/Lembretes/CanalComFallback.php`, `config/lembretes.php:7`). Depois grava `lembrete_enviado_em` (`app/Jobs/EnviarLembreteAgendamento.php:36-38`).

## Modelo de dados

Um banco PostgreSQL com um schema só. As tabelas do dia a dia de cada clínica têm a coluna `tenant_id` ([ADR-013](adrs/ADR-013-schema-unico-com-tenant-id.md)).

| Entidade | Tabela | Pontos principais |
|---|---|---|
| Clínica | `tenants` | Nome, slug e fuso horário da clínica (usado no cálculo do "agora" dos lembretes) |
| Usuário da equipe | `users` | Login do painel, `tenant_id` e papel (`admin`, `recepcao`, `profissional`) |
| Profissional, serviço | `profissionais`, `servicos` | O serviço define a duração do atendimento |
| Disponibilidade, bloqueio | `disponibilidades`, `bloqueios` | Faixas por dia da semana; bloqueios de um ou vários dias |
| Paciente | `pacientes` | `cpf` cifrado, `cpf_hash` para busca, senha do app, aceite de WhatsApp (`aceita_whatsapp`) |
| Agendamento | `agendamentos` | Paciente, profissional, serviço, início, fim, status (agendado, confirmado, cancelado, faltou, realizado), `notas_clinicas` cifradas, convênio, link de teleconsulta, `lembrete_enviado_em` |
| Anexo | `anexos` | Chave do arquivo no armazenamento S3, por agendamento |
| Lista de espera | `lista_espera` | Paciente aguardando vaga; `avisado_em` |
| Tokens do app | `personal_access_tokens` | Tokens Sanctum, um por login, com o nome do dispositivo |
| Jobs que falharam | `failed_jobs` | Jobs da fila que esgotaram as tentativas |

O conjunto completo está em `database/migrations/` (26 migrations).

## Interfaces públicas

- **Painel web** (`routes/web.php`): `GET /` (redireciona para `/agenda`), `GET /login`, `POST /login`, `POST /logout`; com sessão: `/agenda`, `/agendamentos/novo`, `POST /agendamentos`, `PATCH /agendamentos/{id}/status`, `POST /agendamentos/{id}/anexos`, `GET /anexos/{id}`, `/pacientes`, `/pacientes/busca`, `/pacientes/{id}`, `POST /pacientes`, `/profissionais`, `/lista-espera`.
- **API v1 do app do paciente** (`routes/api.php`), REST com JSON e versão na URL ([ADR-007](adrs/ADR-007-api-rest-versionada-na-url.md)):
  - `POST /api/v1/auth/token` — público; devolve o token.
  - `GET /api/v1/horarios`, `GET /api/v1/agendamentos`, `POST /api/v1/agendamentos`, `DELETE /api/v1/agendamentos/{id}` — com `Authorization: Bearer <token>`.
  - Limite de 60 requisições por minuto por usuário ou IP (`app/Providers/RouteServiceProvider.php:27-29`).
  - O contrato está resumido no README do repositório na versão `dafd64b` (2025-09-16).
- **Verificação de saúde**: `GET /health` responde `{"status": "ok"}` (`routes/web.php:12`).
- **Integrações de saída**: Meta WhatsApp Cloud API (`https://graph.facebook.com`, versão configurável, `config/lembretes.php:11`), Twilio (SMS), armazenamento S3 (anexos) e Sentry (erros).

## Escalabilidade

- **Aplicação sem estado local**: a sessão fica no Redis ([ADR-011](adrs/ADR-011-sessao-do-painel-no-redis.md)) e os anexos no armazenamento S3 ([ADR-010](adrs/ADR-010-anexos-no-s3-com-url-pre-assinada.md)). Isso foi o que permitiu, em 2021, rodar duas instâncias atrás do balanceador (`contexto/slack/arquitetura.md:131`).
- **Trabalho assíncrono separado**: o envio de lembretes não ocupa as requisições do painel nem da API; quando a fila entrou, a seleção passou a rodar em 3 segundos (`contexto/slack/arquitetura.md:43`), e o envio escala com o worker ([ADR-005](adrs/ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md)).
- **Banco único**: todas as clínicas num schema só, de modo que uma migration roda uma vez, qualquer que seja o número de clínicas ([ADR-013](adrs/ADR-013-schema-unico-com-tenant-id.md)). O limite é a capacidade de uma instância de banco gerenciado.
- **Serviços gerenciados** em produção (RDS e ElastiCache), segundo os rastros ([ADR-009](adrs/ADR-009-migracao-da-vps-para-a-aws.md)).

## Segurança

- **Autenticação**: sessão do Laravel para a equipe; token opaco do Sanctum, guardado no banco e revogável, para o paciente (um token novo a cada login) ([ADR-008](adrs/ADR-008-autenticacao-da-api-com-sanctum.md)).
- **Isolamento entre clínicas**: middleware `tenant` mais o escopo global por `tenant_id` em todos os models da clínica, com testes de isolamento (`tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`) ([ADR-013](adrs/ADR-013-schema-unico-com-tenant-id.md)).
- **Dados sensíveis**: `cpf` e `notas_clinicas` cifrados campo a campo pela aplicação; busca por CPF pelo `cpf_hash`, um HMAC com chave própria ([ADR-012](adrs/ADR-012-criptografia-de-campo-e-hash-do-cpf.md)).
- **Anexos**: nunca públicos; o download é uma URL pré-assinada de 10 minutos ([ADR-010](adrs/ADR-010-anexos-no-s3-com-url-pre-assinada.md)).
- **WhatsApp só com aceite** do paciente (`aceita_whatsapp`) ([ADR-014](adrs/ADR-014-whatsapp-como-canal-principal-com-fallback-sms.md)).
- **Web**: proteção CSRF do Laravel no painel; `nginx` nega arquivos ocultos (`docker/nginx/default.conf`); CORS aberto (`*`) para `api/*` (`config/cors.php:18-22`).

## Observabilidade

- **Erros**: exceções não tratadas vão para o Sentry (`app/Exceptions/Handler.php:27-29`) ([ADR-004](adrs/ADR-004-sentry-para-rastreamento-de-erros.md)). O DSN vem de variável de ambiente (`config/sentry.php:11`).
- **Logs**: na saída padrão do contêiner (`LOG_CHANNEL=stderr`, `.env.example:7`), que é onde aparecem também os envios dos canais em desenvolvimento (driver `log`).
- **Saúde**: `GET /health`, sem checar dependências.
- **Fila**: jobs que esgotam as tentativas vão para `failed_jobs` e podem ser reprocessados (`queue:retry`), como no incidente de 2022 (`docs/postmortems/2022-04-12-deploy-travado.md:50`).
- **Eventos de negócio**: mudanças de status de agendamento e avisos da lista de espera são registrados no log (`app/Listeners/`).

## Riscos

Problemas observados no código e nas fontes durante a reconstrução. Não são decisões registradas; ficam aqui para quem for mexer no sistema.

1. **Proxy do balanceador não confiado.** `app/Http/Middleware/TrustProxies.php:15` está como `protected $proxies;` (nenhum proxy confiado). O valor `'*'`, colocado em `69b2887` para rodar atrás do balanceador, saiu no upgrade para o Laravel 10 (`40d1dc9`) sem menção na mensagem. Atrás do balanceador, o IP do cliente e o esquema HTTPS podem ser lidos errado, e o limite de 60 requisições por minuto por IP (`app/Providers/RouteServiceProvider.php:28`) pode passar a contar todos os pacientes não autenticados como um só.
2. **Escopo de clínica que depende de contexto.** O `TenantScope` só filtra quando há uma clínica ativa na requisição (`app/Tenancy/TenantScope.php:13-17`). Jobs e comandos rodam sem esse contexto e filtram `tenant_id` à mão (`app/Console/Commands/EnfileirarLembretes.php:26`). O job de lembrete recebe só o id do agendamento (`app/Jobs/EnviarLembreteAgendamento.php:23`), embora o plano de 2022 previsse o `tenant_id` no payload (`contexto/atas/2022-05-20-reuniao-tenancy.md:52`). Uma consulta nova fora de requisição pode ler dados de todas as clínicas.
3. **`tenant_id` opcional em sete tabelas.** Nas tabelas convertidas em 2022 a coluna foi criada como anulável (`database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php:9-17`, `:23`), e nenhuma migration posterior a torna obrigatória; nelas um registro sem clínica não é barrado pelo banco. A `lista_espera`, criada depois, já tem a coluna obrigatória (`database/migrations/2023_08_08_152000_create_lista_espera_table.php:13`).
4. **Tokens do app sem expiração e sem revogação pela interface.** `config/sanctum.php:52` define `expiration` como `null`, a coluna `expires_at` existe mas não é usada (`database/migrations/2023_07_11_140500_add_expires_at_to_personal_access_tokens_table.php`), e não há rota de logout ou revogação em `routes/api.php`. Cada login cria um token novo. Um celular perdido mantém o acesso até alguém apagar o token no banco.
5. **Papéis do painel não aplicados.** Os papéis existem em `users`, mas `User::ehAdmin()` não é chamado em lugar nenhum e as rotas só exigem `auth` e `tenant` (`routes/web.php:21`): qualquer usuário da clínica faz qualquer operação.
6. **Conflito de horário só travado na API, e o painel sem regra de expediente.** A API trava o profissional e responde `409` (`7be0a67`); o painel confere bloqueio e conflito e grava sem trava (`app/Http/Controllers/AgendamentoController.php:49-57`). Duas gravações simultâneas — duas recepcionistas, ou a recepção e o app — podem ocupar o mesmo horário. O painel também não confere as faixas de disponibilidade nem os feriados: permite marcar fora do expediente.
7. **Lembrete duplicado ainda possível.** O carimbo `lembrete_enviado_em` é gravado depois do envio (`app/Jobs/EnviarLembreteAgendamento.php:36-38`); se o provedor aceitar a mensagem e o job for interrompido, a nova tentativa reenvia. Na cadeia de canais, se o WhatsApp estourar o tempo limite de 10 s (`app/Lembretes/Canais/WhatsAppCloud.php:33`) depois de a Meta aceitar a mensagem, a cadeia cai para o SMS (`app/Lembretes/CanalComFallback.php`) e o paciente recebe os dois. E quando a trava de uma hora expira (`app/Console/Commands/EnfileirarLembretes.php:33`), um lembrete que segue falhando volta à fila a cada hora dentro da janela de 24 h. Os tempos do job (30 s), do worker (60 s) e do `retry_after` (90 s, `config/queue.php:69`) precisam mudar juntos.
8. **Redis como ponto único.** Fila, cache e sessão estão no mesmo servidor Redis (`.env.example:19-22`); o cache usa outro banco lógico (`config/database.php:146`), separado de fila e sessão (`config/database.php:137`), então limpar o cache não os afeta, mas a queda do servidor derruba lembretes e logins ao mesmo tempo. A persistência do Redis de produção não é visível no repositório.
9. **Feriados desatualizados.** `config/feriados.php` tem feriados móveis só até 2020 (`config/feriados.php:16-22`): a agenda pode oferecer horários em feriados móveis posteriores.
10. **Aviso da lista de espera que não avisa.** O listener `AvisarListaEspera` marca `avisado_em` e grava no log (`app/Listeners/AvisarListaEspera.php:31-38`), mas não envia mensagem ao paciente.
11. **Busca de pacientes literal.** A busca por nome usa `ILIKE '%...%'` (`app/Http/Controllers/PacienteController.php:17-21`); a queixa de 2023 sobre nomes com erro de digitação ou sem acento continua sem solução (`contexto/slack/geral.md:65`).
12. **Saúde rasa, login sem limite e alerta não verificável.** `GET /health` não confere banco nem Redis; pela leitura do código, a rota está no grupo `web`, que abre sessão, então cada sonda do balanceador grava uma sessão no Redis (dúvida: não confirmado rodando). O `POST /login` do painel não tem limite de tentativas (`routes/web.php:14-17`). O alerta de volume no Sentry pedido no postmortem (`docs/postmortems/2022-04-12-deploy-travado.md:84`) é configuração externa, e o repositório não mostra que existe.
13. **Infraestrutura sem registro no repositório.** RDS, ElastiCache, balanceador, bucket e pipeline não têm código nem configuração aqui; a única descrição é o Slack e o postmortem ([ADR-009](adrs/ADR-009-migracao-da-vps-para-a-aws.md)). O mesmo vale para o template de WhatsApp na Meta.
14. **Documentação de arquitetura desatualizada.** `docs/ARQUITETURA.md` não muda desde 2019 (`dd800dc`) e descreve um sistema que já não existe; quem o lê toma o passado por presente.

## Evolução em relação ao documento de 2019

O `docs/ARQUITETURA.md` (2019) descreve um desenho que mudou. Para quem chegar por ele, o que não vale mais:

| 2019 | Hoje | Onde está a decisão |
|---|---|---|
| Laravel 5.8 | Laravel 10 / PHP 8.2 | upgrades sem ADR (manutenção de versão) |
| Um schema por clínica, com `search_path`, `tenants:migrate` e `tenants:criar` | Schema único com `tenant_id` e escopo global | [ADR-003](adrs/ADR-003-um-schema-por-clinica.md), substituída pela [ADR-013](adrs/ADR-013-schema-unico-com-tenant-id.md) |
| `lembretes:enviar`, síncrono, por e-mail | Fila com `lembretes:enfileirar` e worker; WhatsApp com fallback para SMS | [ADR-005](adrs/ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md), [ADR-006](adrs/ADR-006-interface-de-canal-de-lembrete-e-sms-via-twilio.md), [ADR-014](adrs/ADR-014-whatsapp-como-canal-principal-com-fallback-sms.md) |
| Anexos em disco local (storage/app/anexos), sessão em arquivo | Anexos no S3, sessão no Redis | [ADR-010](adrs/ADR-010-anexos-no-s3-com-url-pre-assinada.md), [ADR-011](adrs/ADR-011-sessao-do-painel-no-redis.md) |
| VPS única, cron, `scripts/deploy.sh` | AWS (RDS, ElastiCache, balanceador), `scheduler` em contêiner | [ADR-009](adrs/ADR-009-migracao-da-vps-para-a-aws.md) |
| mailhog no ambiente de desenvolvimento | e-mail fora dos lembretes; canais em modo `log` no dev | [ADR-006](adrs/ADR-006-interface-de-canal-de-lembrete-e-sms-via-twilio.md) |
| Pacientes sem acesso; app futuro com GraphQL | API REST `/api/v1` com Sanctum | [ADR-007](adrs/ADR-007-api-rest-versionada-na-url.md), [ADR-008](adrs/ADR-008-autenticacao-da-api-com-sanctum.md) |

Também saíram, depois de testados ou trocados: a busca com Scout e Meilisearch (2023, revertida), o php-cs-fixer (trocado pelo Pint) e o MinIO no desenvolvimento (trocado pelo s3mock). O índice das decisões, com os candidatos que não viraram ADR, está no [índice das ADRs](adrs/README.md).
