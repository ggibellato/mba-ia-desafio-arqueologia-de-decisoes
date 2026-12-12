# ADR-011: Sessão do painel no Redis

- **Status:** Accepted
- **Data:** 2021-08-10
- **Relações:** depends on [ADR-005](ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md); depends on [ADR-009](ADR-009-migracao-da-vps-para-a-aws.md); relates to [ADR-010](ADR-010-anexos-no-s3-com-url-pre-assinada.md)

## Contexto e problema

A sessão do painel era guardada em arquivo no disco do servidor (`storage/framework/sessions`), como descreve o `docs/ARQUITETURA.md:59`, escrito em 2019. Com uma única instância da aplicação isso bastava.

Em 2021-08-09, no fim do dia, Thiago Fonseca colocou uma segunda instância da aplicação atrás do balanceador (`contexto/slack/arquitetura.md:113`). No dia seguinte surgiram duas reclamações: um anexo que dava 404 "uma vez sim, uma vez não" e usuários "deslogados do nada" (`contexto/slack/arquitetura.md:114-117`). Juliana Prado explicou a segunda: "sessão também tá em arquivo, storage/framework/sessions. trocou de instância, perdeu a sessão" (`contexto/slack/arquitetura.md:118`). Rafael Lima mandou tirar a segunda instância até resolver (`:119-120`).

O problema era que a sessão em arquivo é local a cada instância, o que impede rodar mais de uma instância atrás do balanceador. A falha dos anexos tinha a mesma causa e foi tratada na [ADR-010](ADR-010-anexos-no-s3-com-url-pre-assinada.md).

## Fatores de decisão

- Permitir que o usuário continue logado ao trocar de instância (`contexto/slack/arquitetura.md:117-118`).
- Reaproveitar o Redis que a empresa já tinha no ElastiCache, sem subir nada novo: "a sessão vai pro Redis, que a gente já tem no ElastiCache" (`contexto/slack/arquitetura.md:122`).
- Fazer a troca com o mínimo de mudança: "é só SESSION_DRIVER=redis, usa a conexão que já existe" (`contexto/slack/arquitetura.md:126`).

## Opções consideradas

1. **Sessão no Redis, na conexão que já existia.** É a opção registrada no Slack e a que foi implementada.
2. **Manter a sessão em arquivo.** Era o estado anterior, e foi o que causou o deslogamento ao trocar de instância (`contexto/slack/arquitetura.md:118`).

**Needs Input:** quais outras alternativas foram avaliadas para compartilhar a sessão entre instâncias e por que foram descartadas. Nenhuma fonte discute outra opção; a conversa de 2021-08-10 só registra a escolha do Redis e o motivo de ele já existir (`contexto/slack/arquitetura.md:122,126`).

## Decisão

Opção escolhida: **sessão do painel no Redis**. Em 2021-08-10, Rafael Lima decidiu: "e no mesmo movimento a sessão vai pro Redis, que a gente já tem no ElastiCache" (`contexto/slack/arquitetura.md:122`), e completou que a troca era só mudar o driver de sessão para Redis, usando a conexão existente (`:126`). A fila de lembretes ([ADR-005](ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md)) já usava Redis, e a migração para a AWS de 2021-06 incluiu o ElastiCache (`contexto/slack/arquitetura.md:105`).

A mudança entrou no código em 2021-08-17, no commit `4e96d46` ("feat: sessões no redis", Thiago Fonseca): o driver de sessão passou de `file` para `redis` no valor padrão (`config/session.php:21`) e no `.env.example:22`. A conexão da sessão ficou sem valor próprio (`config/session.php:75`, `SESSION_CONNECTION` ausente do `.env.example`), e o tempo de vida da sessão é de 120 minutos (`config/session.php:34`, `.env.example:23`). O mesmo commit alterou também o driver de cache; o motivo dessa mudança não consta nas fontes e não faz parte desta decisão.

Em 2021-08-18 o deploy foi anunciado: "anexos copiados (uns 41 mil arquivos), sessão no redis, duas instâncias de volta no balanceador" (`contexto/slack/arquitetura.md:131`).

**Needs Input:** a data em que a mudança foi ao ar. O Slack de 2021-08-13 fala em deploy "segunda cedo" (`contexto/slack/arquitetura.md:129`), o commit é de terça 2021-08-17, e o aviso de 2021-08-18 é a primeira confirmação de que a sessão já estava no Redis (`:131`). Nenhuma fonte registra o momento exato do deploy.

## Consequências

### Positivas

- As duas instâncias voltaram ao balanceador em 2021-08-18 com a sessão compartilhada (`contexto/slack/arquitetura.md:131`).
- Nenhuma peça nova de infraestrutura foi necessária, porque a conexão Redis já existia (`contexto/slack/arquitetura.md:126`).

### Negativas

- A sessão do painel passa a depender do Redis que já servia a fila de lembretes da [ADR-005](ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md): fila e sessão apontam para Redis (`.env.example:21-22`) e a sessão usa a conexão existente (`config/session.php:75`). Nenhuma fonte discute o efeito dessa dependência sobre a sessão.

## Evidências

- **Commits:** `4e96d46` (2021-08-17, "feat: sessões no redis"; troca `file` por `redis` em `config/session.php` e `.env.example`).
- **Arquivos:** `config/session.php:21` (driver), `config/session.php:34` (tempo de vida), `config/session.php:75` (conexão), `.env.example:22-23`, `docker-compose.yml:63-69`.
- **Rastros:** `contexto/slack/arquitetura.md:113-120` (incidente de 2021-08-10), `:122` e `:126` (decisão), `:129-131` (deploy); `docs/ARQUITETURA.md:59` (sessão em arquivo antes da decisão).
