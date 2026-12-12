# ADR-009: Migração da VPS única para a AWS (RDS, ElastiCache e balanceador)

- **Status:** Accepted
- **Data:** 2021-06-07
- **Relações:** relates to [ADR-005](ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md)

## Contexto e problema

Desde o início, a produção rodava numa VPS (servidor virtual privado) única, contratada por Rafael Lima, que cuidava do servidor e dos backups (`contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 2). Nela ficavam nginx, PHP-FPM, PostgreSQL e o cron no mesmo servidor, com backup diário do banco feito pelo provedor, e o deploy era feito com `scripts/deploy.sh`, executado por SSH (`docs/ARQUITETURA.md:63-65`; `scripts/deploy.sh` em `cad4e26^`).

Em 2021-06-07, Rafael Lima registrou no canal de arquitetura: "a migração da VPS pra AWS terminou na sexta. RDS, ElastiCache, aplicação e worker rodando lá. a VPS desliga dia 30" (`contexto/slack/arquitetura.md:105`). A mensagem não traz a data da "sexta" nem a do início da migração. O código mostra preparativos em 2021-05-11 (`69b2887`, "configuração para rodar atrás do load balancer").

Esta ADR registra o resultado: a produção deixou de ser a VPS única e passou a rodar na AWS, com Postgres gerenciado (RDS), Redis gerenciado (ElastiCache), duas instâncias da aplicação atrás de um balanceador e um contêiner de worker (`docs/postmortems/2022-04-12-deploy-travado.md:25-32`). Só existe o resultado: não há ata, e-mail nem discussão sobre o porquê.

**Needs Input:** por que a VPS foi abandonada. A única reação registrada é a de Juliana Prado, "finalmente" (`contexto/slack/arquitetura.md:106`), sem motivo escrito. A menção anterior ao Postgres "apertado na VPS de tarde" (`contexto/slack/arquitetura.md:25`) não é declarada como motivo da migração.

## Fatores de decisão

**Needs Input:** os fatores que levaram à migração não estão em nenhuma fonte consultada. Falta saber o que pesou (capacidade, disponibilidade, custo, operação do servidor, outro fator) e quem os definiu.

## Opções consideradas

1. **Migrar a produção para a AWS, com serviços gerenciados (RDS e ElastiCache) e balanceador.** É o que foi feito (`contexto/slack/arquitetura.md:105`).

Nenhuma outra opção está registrada nas fontes.

**Needs Input:** quais alternativas foram consideradas (por exemplo, outra VPS, outro provedor, ou contêineres próprios na AWS em vez de serviços gerenciados) e por que foram descartadas.

Em 2020, Rafael Lima disse, sobre a fila, "se um dia a gente for pra lá a gente revê" (`contexto/slack/arquitetura.md:28`). Essa frase condiciona uma decisão anterior à entrada na AWS e não é apresentada como motivo da migração.

## Decisão

Opção escolhida: **migrar a produção da VPS para a AWS**. O registro de que a migração terminou é de 2021-06-07 (`contexto/slack/arquitetura.md:105`); a data da ADR é a desse registro, não a de uma decisão, cujo momento não consta nas fontes.

**Needs Input:** quem decidiu e quando a migração foi aprovada ou iniciada. A mensagem de 2021-06-07 foi escrita por Rafael Lima, que a comunica; quem a executou não está dito. Thiago Fonseca "começou hoje" para cuidar de infra nesse mesmo dia (`contexto/slack/arquitetura.md:104`), depois do fim da migração.

Vestígios no repositório:

- Configuração para rodar atrás de um balanceador: `69b2887` (2021-05-11) trocou o canal de log para `stderr` e fez o middleware de proxies confiar em qualquer proxy (`.env.example`, `app/Http/Middleware/TrustProxies.php`).
- Fim do deploy por SSH à VPS: `cad4e26` (2021-06-08) removeu `scripts/deploy.sh`, `scripts/crontab` e `scripts/supervisor/horalis-worker.conf`, além do trecho "Deploy" do `README.md`.
- Agendador em contêiner próprio: `d93c79b` (2021-06-15) criou o serviço `scheduler` no `docker-compose.yml`, no lugar do cron da VPS.
- Rota de verificação de saúde: `3f8c39d` (2021-06-22), `routes/web.php:12`.
- Variáveis `AWS_*` em `.env.example:34-39`, que no repositório apontam para um emulador local de armazenamento.

A infraestrutura em si (RDS, ElastiCache, balanceador, instâncias, pipeline de deploy) não está no repositório: não há infraestrutura como código nem configuração desses recursos. O que se sabe dela vem do Slack e do postmortem de 2022-04-12. A relação dos vestígios com a migração é por proximidade de datas; nenhuma mensagem de commit cita a AWS, e `TrustProxies` já continha a referência ao balanceador da AWS (`HEADER_X_FORWARDED_AWS_ELB`) desde o upgrade de framework `2069974` (2021-01-12), sem motivo registrado.

## Consequências

### Positivas

- A produção passou a ter o banco e o Redis como serviços gerenciados e mais de uma instância da aplicação atrás de um balanceador (`docs/postmortems/2022-04-12-deploy-travado.md:25-32`). Nenhuma fonte registra se isso era o objetivo.
- O deploy deixou de ser um script por SSH a uma máquina: o postmortem descreve um deploy por pipeline que atualiza o código nas duas instâncias, roda `php artisan tenants:migrate` e reinicia o worker (`docs/postmortems/2022-04-12-deploy-travado.md:32`).

### Negativas

- O cron e o supervisor da VPS saíram do repositório (`cad4e26`); o agendamento passou a depender do serviço `scheduler` (`d93c79b`, `docker-compose.yml`).
- A atualização do RDS passou a exigir janela de manutenção: em 2024-02, "atualização do RDS agendada pra quinta 22h, uns 10 min de indisponibilidade" (`contexto/slack/arquitetura.md:159`).
- A condição registrada em 2020 para a fila, "se um dia a gente for pra lá a gente revê" o SQS (`contexto/slack/arquitetura.md:27-28`), passou a se aplicar; nenhuma fonte registra essa revisão (ver [ADR-005](ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md)).
- O `docs/ARQUITETURA.md:63-65` ainda descreve a VPS e o `scripts/deploy.sh`; o texto está superado e foi mantido como está.

**Needs Input:** custo e prazos da migração. A única referência a custo é de 2023-10-17, quando Helena Duarte diz que o custo de infraestrutura caiu depois da unificação do banco para economizar no RDS (`contexto/slack/geral.md:103`); isso trata do banco, não da migração.

## Evidências

- **Commits:** `69b2887` (2021-05-11, configuração para rodar atrás do load balancer), `cad4e26` (2021-06-08, remove script de deploy da VPS), `d93c79b` (2021-06-15, scheduler em contêiner próprio), `3f8c39d` (2021-06-22, rota de health check), `2069974` (2021-01-12, upgrade de framework que trouxe a referência ao balanceador da AWS).
- **Arquivos:** `.env.example:34-39`, `app/Http/Middleware/TrustProxies.php:27`, `docker-compose.yml`, `routes/web.php:12`, `docs/ARQUITETURA.md:63-65`. Removidos em `cad4e26`: `scripts/deploy.sh`, `scripts/crontab`, `scripts/supervisor/horalis-worker.conf`.
- **Rastros:** `contexto/slack/arquitetura.md:104-106` (conclusão da migração), `:27-28` (SQS e "a gente revê", 2020), `:159` (atualização do RDS, 2024); `contexto/atas/2019-04-02-kickoff-tecnico.md` (VPS, seção 2); `contexto/slack/geral.md:103` (custo, 2023); `docs/postmortems/2022-04-12-deploy-travado.md:25-32` (infraestrutura após a migração).
- A infraestrutura da AWS (RDS, ElastiCache, balanceador, pipeline) não está no repositório.
