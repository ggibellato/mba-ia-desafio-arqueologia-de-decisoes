# ADR-002: PostgreSQL como banco de dados

- **Status:** Accepted
- **Data:** 2019-04-01
- **Relações:** nenhuma.

## Contexto e problema

O projeto precisava de um banco relacional para a persistência do sistema. O primeiro commit (`c5c258b`, 2019-04-01, "projeto inicial (laravel 5.8)") já traz o PostgreSQL: o serviço `postgres:11` no `docker-compose.yml` e a conexão `pgsql` apontando para o host `postgres` no `.env.example` (`docker-compose.yml`, `.env.example`, ambos em `c5c258b`).

A única menção ao assunto nas fontes está na ata do kickoff técnico de 2019-04-02, na lista "Outros pontos de stack": "Banco: Postgres (o Rafael já deixou configurado)" (`contexto/atas/2019-04-02-kickoff-tecnico.md:47`). Isso registra que o banco já estava configurado antes da reunião, não por que ele foi escolhido.

**Needs Input:** por que o PostgreSQL foi adotado e quem decidiu além de "o Rafael já deixou configurado". As fontes não trazem motivo técnico, de custo nem de equipe.

## Fatores de decisão

**Needs Input:** os fatores de decisão não estão registrados. A ata do kickoff afirma apenas que o banco já estava configurado (`contexto/atas/2019-04-02-kickoff-tecnico.md:47`).

## Opções consideradas

As fontes não registram alternativas ao PostgreSQL. A ata do kickoff, que discute alternativas para outros pontos da stack (como o front-end), não compara bancos (`contexto/atas/2019-04-02-kickoff-tecnico.md:40-47`).

1. **PostgreSQL**: a opção que está no primeiro commit (`c5c258b`).

**Needs Input:** quais outros bancos foram considerados, se algum, e por que foram descartados.

## Decisão

Opção adotada: **PostgreSQL**, presente desde o primeiro commit do projeto (`c5c258b`, 2019-04-01). O registro de 2019-04-02 diz que ele "já [estava] configurado" (`contexto/atas/2019-04-02-kickoff-tecnico.md:47`); o motivo da escolha é o Needs Input do contexto.

No código de hoje, o PostgreSQL continua como conexão padrão (`config/database.php:18`), o `.env.example` aponta para o host `postgres` (`.env.example:11-16`), o compose sobe `postgres:16.15-alpine` (`docker-compose.yml:48-50`) e a imagem da aplicação instala as extensões `pdo_pgsql` e `pgsql` (`docker/Dockerfile:7`).

A versão da imagem do compose mudou ao longo do tempo sem que o banco mudasse: 11 (`c5c258b`, 2019-04-01), 13 (`ea99585`, 2022-01-18), 15 (`3962b4f`, 2023-04-11), 16 (`c83bd4a`, 2024-05-14) e `16.15-alpine` (`989d7cc`, 2025-11-18).

## Consequências

### Positivas

- O isolamento por clínica de 2019 ([ADR-003](ADR-003-um-schema-por-clinica.md)) se apoiou num recurso do PostgreSQL: um schema por clínica e a troca do `search_path` a cada requisição (`docs/ARQUITETURA.md:23`, `:32`).

**Needs Input:** os ganhos esperados com a escolha não estão registrados nas fontes.

### Negativas

**Needs Input:** os custos assumidos com a escolha não estão registrados nas fontes.

**Needs Input:** a versão do PostgreSQL em produção. As versões acima são só as da imagem do compose de desenvolvimento.

## Evidências

- **Commits:** `c5c258b` (2019-04-01, projeto inicial com PostgreSQL), `ea99585` (2022-01-18), `3962b4f` (2023-04-11), `c83bd4a` (2024-05-14) e `989d7cc` (2025-11-18), todos de mudança de versão da imagem.
- **Arquivos:** `docker-compose.yml`, `config/database.php`, `.env.example`, `docker/Dockerfile`.
- **Rastros:** `contexto/atas/2019-04-02-kickoff-tecnico.md:47` (único registro; diz que o banco já estava configurado, sem motivo nem alternativas).
