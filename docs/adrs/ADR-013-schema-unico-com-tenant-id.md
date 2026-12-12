# ADR-013: Schema único com tenant_id e escopo global na aplicação

- **Status:** Accepted
- **Data:** 2022-05-20
- **Relações:** supersedes [ADR-003](ADR-003-um-schema-por-clinica.md); depends on [ADR-012](ADR-012-criptografia-de-campo-e-hash-do-cpf.md); amends [ADR-008](ADR-008-autenticacao-da-api-com-sanctum.md)

## Contexto e problema

Desde 2019 cada clínica tinha o seu próprio schema no PostgreSQL ([ADR-003](ADR-003-um-schema-por-clinica.md)), e as migrations rodavam schema por schema com o comando `tenants:migrate`. Em 2022-04-12, a release 2.14 exigia uma coluna nova em todos os schemas. O comando passou por 380 schemas e levou cerca de 5h30. Durante esse intervalo, schemas migrados e não migrados conviveram com o código novo no ar, e as clínicas ainda não migradas receberam erro 500 (`docs/postmortems/2022-04-12-deploy-travado.md:11-13`). O postmortem apontou a causa: o tempo total é a soma do tempo de cada schema e cresce com o número de clínicas (`docs/postmortems/2022-04-12-deploy-travado.md:57`). Dele saiu a ação "Avaliar o modelo de multi-tenancy", com prazo em 2022-05-20 (`docs/postmortems/2022-04-12-deploy-travado.md:80`).

A reunião de 2022-05-20 partiu de dois problemas que qualquer opção precisava resolver: o tempo de migration cresce com o número de clínicas (380 na época, com previsão comercial de passar de 600 até o fim de 2023) e o deploy tem um estado misto, com parte das clínicas no schema novo e parte no antigo (`contexto/atas/2022-05-20-reuniao-tenancy.md:12-17`).

A consulta à DPO (Encarregada de Dados) sobre unificar os dados foi lida na reunião. Ela respondeu em 2022-05-03 que a unificação não é proibida pela LGPD, mas tira a proteção que vinha "de graça" da separação (`contexto/emails/2022-05-03-dpo-criptografia.md:14`).

## Fatores de decisão

- Fazer a migration rodar uma vez só, qualquer que seja o número de clínicas (`contexto/atas/2022-05-20-reuniao-tenancy.md:12-16`, `:55`).
- Acabar com o estado misto durante o deploy (`contexto/atas/2022-05-20-reuniao-tenancy.md:17`, `:55`).
- Não depender de ferramenta que o time não dominava em produção (`contexto/atas/2022-05-20-reuniao-tenancy.md:42`).
- Não aumentar as conexões nem a complexidade de gestão do RDS, cujo limite de conexões já era uma preocupação (`contexto/atas/2022-05-20-reuniao-tenancy.md:33`).
- Manter o isolamento entre clínicas apesar de a separação física deixar de existir, condição da DPO (`contexto/emails/2022-05-03-dpo-criptografia.md:16-32`).

## Opções consideradas

Todas vêm da ata de 2022-05-20.

1. **(d) Schema único com coluna `tenant_id` e escopo global na aplicação.** Proposta de Rafael e Marcos (`contexto/atas/2022-05-20-reuniao-tenancy.md:46-48`).
2. **(a) Manter um schema por clínica, com as migrations em paralelo.** Em protótipo da Juliana, 8 processos reduziriam as 5h30 para cerca de 50 minutos. Descartada porque só reduz o tempo: ele continua crescendo com o número de clínicas, o estado misto continua e o paralelismo é limitado pela carga que o banco aguenta no horário de uso (`contexto/atas/2022-05-20-reuniao-tenancy.md:23-27`).
3. **(b) Um banco por clínica.** Descartada porque pioraria a migração (380 bancos, cada um com conexão própria) e a gestão de conexões, dado o limite do RDS (`contexto/atas/2022-05-20-reuniao-tenancy.md:29-33`).
4. **(c) Schema único com Row Level Security (RLS) do Postgres.** Descartada porque conflita com o pool de conexões (uma requisição poderia herdar a variável de sessão da anterior e ver dados de outra clínica) e porque ninguém do time dominava RLS (`contexto/atas/2022-05-20-reuniao-tenancy.md:35-42`). A ata registra que a ideia "pode ser revisitada se o time ganhar experiência", mas não como base da mudança (`:44`).

## Decisão

Opção escolhida: **(d) schema único com `tenant_id` e escopo global na aplicação**. Segundo a ata, todas as tabelas de clínica passam a ter `tenant_id`; uma trait nos models aplica um escopo global que filtra por `tenant_id` e preenche o campo na criação; um middleware identifica a clínica do usuário logado (ou do token, na API); e o `tenants:migrate` deixa de existir, voltando a ser a migration normal (`contexto/atas/2022-05-20-reuniao-tenancy.md:50-53`).

O motivo registrado: "A migration passa a rodar uma vez só, independentemente do número de clínicas, e o deploy deixa de ter estado misto: ou a tabela tem a coluna nova para todo mundo, ou não tem para ninguém" (`contexto/atas/2022-05-20-reuniao-tenancy.md:55`).

A ata fixou uma condição: a unificação só começa depois que a criptografia de campo (`cpf` e `notas_clinicas`) e o `cpf_hash` estiverem em produção, com os dados existentes convertidos (`contexto/atas/2022-05-20-reuniao-tenancy.md:64-72`; [ADR-012](ADR-012-criptografia-de-campo-e-hash-do-cpf.md)). Rafael aceitou essa ordem por e-mail em 2022-05-04 (`contexto/emails/2022-05-03-dpo-criptografia.md:52`).

Execução no git: escopo global nos models (`396964c`, 2022-06-07), middleware de identificação da clínica (`e75b0d0`, 2022-06-08), tabelas da clínica no schema `public` com `tenant_id` (`08fab1a`, 2022-06-09), comando de cópia dos dados dos schemas (`f60eb60`, 2022-06-14), testes de isolamento entre clínicas (`f61f605`, 2022-06-21) e remoção do schema por clínica (`827b1b7`, 2022-06-28). A janela de migração em produção foi registrada como concluída em 2022-06-27, "contagens batendo em todas as tabelas" (`contexto/slack/arquitetura.md:147`). Em 2022-07-12, a API passou a identificar o tenant pelo dono do token (`9356b12`).

A unificação também alterou a autenticação da API ([ADR-008](ADR-008-autenticacao-da-api-com-sanctum.md)): o cabeçalho `X-Clinica` existia para o middleware escolher o schema antes do Sanctum (`contexto/slack/arquitetura.md:94-95`); com um schema só, a ata definiu que a clínica viria "do token, na API" (`contexto/atas/2022-05-20-reuniao-tenancy.md:52`, `:81`), e o `9356b12` (2022-07-12) removeu o cabeçalho.

## Divergência entre fontes

As fontes divergem sobre o **motivo** da unificação.

- **Ata de 2022-05-20:** o motivo é o deploy. A economia de RDS foi um "efeito colateral bem-vindo", citado por Thiago (menos conexões e menos metadados, instância menor), e "**Não foi motivo da escolha**": Rafael pediu para não vender a mudança internamente como economia, "porque o motivo é o deploy" (`contexto/atas/2022-05-20-reuniao-tenancy.md:55`, `:62`).
- **Slack #geral, 2023-10-17:** Helena Duarte, ao montar a apresentação para o conselho, escreve que "a unificação do banco foi pra economizar no RDS", e Thiago Fonseca responde "sim, a conta caiu bastante depois disso" (`contexto/slack/geral.md:103-104`).

**Fonte adotada: a ata.** Ela é o registro contemporâneo, feito na reunião em que se decidiu e por quem decidiu, e nega de forma explícita o motivo econômico. A mensagem do Slack é 17 meses posterior e de quem não participou da reunião (os participantes constam em `contexto/atas/2022-05-20-reuniao-tenancy.md:7`). A confirmação de Thiago diz que a conta caiu, o que é o efeito colateral que a própria ata previu, e não que esse foi o motivo. Esta ADR registra o motivo como o deploy e a queda de custo como consequência.

## Consequências

### Positivas

- A migration roda uma vez só e o estado misto deixa de existir, que era o objetivo (`contexto/atas/2022-05-20-reuniao-tenancy.md:55`). O comando `tenants:migrate` e a coluna de schema da tabela de clínicas saíram do código em `827b1b7` (`database/migrations/2022_06_28_113000_remove_schema_from_tenants_table.php`).
- O custo de infraestrutura caiu: "a conta caiu bastante depois disso" (`contexto/slack/geral.md:104`). Era um efeito colateral previsto, não o motivo (ver "Divergência entre fontes").
- O isolamento ganhou testes automatizados entre clínicas, mitigação pedida pela ata e pela DPO (`contexto/atas/2022-05-20-reuniao-tenancy.md:59`; `contexto/emails/2022-05-03-dpo-criptografia.md:31`; `f61f605`; `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`).

### Negativas

- A separação física entre clínicas deixa de existir, o que aumenta o peso dos dados sensíveis em texto claro. A ata trata isso pela condição da criptografia de campo ([ADR-012](ADR-012-criptografia-de-campo-e-hash-do-cpf.md)) (`contexto/atas/2022-05-20-reuniao-tenancy.md:60`).
- O isolamento passa a depender de a consulta usar o escopo global: SQL cru, `DB::table` e `withoutGlobalScopes` podem trazer dados de outra clínica. A mitigação combinada foi revisão obrigatória desses usos (`contexto/atas/2022-05-20-reuniao-tenancy.md:59`).
- A DPO também pediu restringir e registrar o acesso direto ao banco de produção e atualizar o RIPD (Relatório de Impacto à Proteção de Dados) (`contexto/emails/2022-05-03-dpo-criptografia.md:30-32`).

**Needs Input:** a ata diz que "os jobs carregam o `tenant_id` no payload" (`contexto/atas/2022-05-20-reuniao-tenancy.md:52`), mas o job de envio de lembrete recebe só o identificador do agendamento (`app/Jobs/EnviarLembreteAgendamento.php:23`). Falta saber se o plano foi abandonado, e por quê.

**Needs Input:** a coluna `tenant_id` foi criada como opcional em `08fab1a` (`database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php:23`), e nenhuma migration posterior a torna obrigatória. Falta saber se isso era provisório, para a cópia dos dados.

**Needs Input:** se a restrição de acesso direto ao banco de produção, a revisão obrigatória de `withoutGlobalScopes` e `DB::table`, e a atualização do RIPD foram feitas. A ata só registra "Avisar a Paula para atualizar o RIPD" (`contexto/atas/2022-05-20-reuniao-tenancy.md:86`), e nenhuma fonte confirma a execução.

## Evidências

- **Commits:** `396964c` (2022-06-07), `e75b0d0` (2022-06-08), `08fab1a` (2022-06-09), `f60eb60` (2022-06-14), `f61f605` (2022-06-21), `827b1b7` (2022-06-28), `9356b12` (2022-07-12).
- **Arquivos:** `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Http/Middleware/IdentificarTenant.php`, `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`, `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`.
- **Rastros:** `contexto/atas/2022-05-20-reuniao-tenancy.md:10-88` (contexto, opções, decisão, condição e responsáveis); `contexto/emails/2022-05-03-dpo-criptografia.md:14-52` (condições da DPO e aceite); `docs/postmortems/2022-04-12-deploy-travado.md:11-13`, `:57`, `:80` (gatilho); `contexto/slack/arquitetura.md:147` (janela de migração); `contexto/slack/geral.md:103-104` (divergência sobre o motivo).
- O `docs/ARQUITETURA.md`, de 2019, ainda descreve o modelo de um schema por clínica anterior a esta decisão.
