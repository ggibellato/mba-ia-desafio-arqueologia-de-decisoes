# ADR-007: API REST versionada na URL (`/api/v1`) no mesmo monólito

- **Status:** Accepted
- **Data:** 2021-02-17
- **Relações:** depends on [ADR-001](ADR-001-monolito-laravel-com-painel-blade.md)

## Contexto e problema

Até 2021 todo o sistema era o painel em Blade dentro do monólito Laravel. Em 2021-02-17, Rafael Lima e Beatriz Nogueira fecharam o escopo da primeira versão do app do paciente (ver horários livres, marcar, ver os agendamentos e cancelar), e Beatriz precisou de uma API: "hoje tudo é Blade, né?" (`contexto/slack/arquitetura.md:80-82`).

O app é distribuído pelas lojas de aplicativos, e Beatriz apontou a restrição que guiou o desenho do contrato: "app de loja não dá pra forçar atualização, tem paciente que vai ficar meses com a versão velha instalada". Daí a regra de não quebrar o contrato; se mudar muito, "vira /api/v2 e a v1 continua viva até o pessoal atualizar" (`contexto/slack/arquitetura.md:83-84`).

O plano de 2019 era outro: o `docs/ARQUITETURA.md:69` (introduzido em `fd9a487`, 2019-06-14) previa o "App do paciente em React Native, consumindo uma API GraphQL". A discussão de 2021 não menciona GraphQL.

## Fatores de decisão

- Não quebrar clientes instalados que o time não consegue forçar a atualizar (`contexto/slack/arquitetura.md:83-84`).
- Enxergar a versão no log e rotear por ela com facilidade (`contexto/slack/arquitetura.md:86`).
- Manter a troca de versão simples para o app: "no app é só a base url" (`contexto/slack/arquitetura.md:86`).
- Reaproveitar o monólito existente, onde "a api mora [...] em routes/api.php" (`contexto/slack/arquitetura.md:82`).

## Opções consideradas

1. **API REST no monólito, com a versão na URL (`/api/v1`).**
2. **Versão no header**, sugerida por Marcos Teixeira ("não seria mais 'correto'?", `contexto/slack/arquitetura.md:85`). Beatriz admitiu que "até seria", mas preferiu a URL por ser mais fácil de enxergar no log e de rotear (`:86`).
3. **API GraphQL**, prevista em `docs/ARQUITETURA.md:69`. Não aparece como alternativa em nenhum rastro de 2021.

Um serviço de API separado do monólito não foi discutido na thread; a única fala sobre o local é que a API mora no monólito (`contexto/slack/arquitetura.md:82`).

## Decisão

Opção escolhida: **API REST no mesmo monólito, com a versão no prefixo da URL**. Rafael Lima respondeu "vai de URL. simples" (`contexto/slack/arquitetura.md:87`) e fechou em 2021-02-17: "REST, /api/v1, Sanctum com um token por dispositivo" (`:93`). A autenticação com Sanctum é tratada na [ADR-008](ADR-008-autenticacao-da-api-com-sanctum.md).

No código, as rotas ficam em `routes/api.php`, sob o prefixo `v1`, e são carregadas sob o prefixo `api` (`app/Providers/RouteServiceProvider.php`). A implementação começou em 2021-03-02 (`4381c6b`) e seguiu com login (`e75f608`, 2021-03-04), horários (`c1f87bc`, 2021-03-09), agendamentos (`5d1b376`, 2021-03-11), cancelamento (`b267361`, 2021-03-17) e testes da v1 (`4f09b9c`, 2021-03-23). Foi para produção em 2021-03-24 (`contexto/slack/arquitetura.md:100`).

**Needs Input:** por que o GraphQL previsto em `docs/ARQUITETURA.md:69` foi abandonado em favor de REST. Nenhum commit ou rastro discute GraphQL, e `contexto/LEIA-ME.md` não diz quem tomou a decisão de mudar.

**Needs Input:** por que a API ficou no monólito. A única fonte é a frase "a api mora no mesmo monolito" (`contexto/slack/arquitetura.md:82`), sem motivo nem comparação com um serviço separado.

## Consequências

### Positivas

- O contrato da v1 se manteve: em 2023-08-01 Beatriz registrou que "o app 3.0 continua usando /api/v1, não precisou de v2" (`contexto/slack/arquitetura.md:157`).
- A atualização de dependências do monólito não alterou a API para fora: no upgrade para Laravel 10, a resposta à pergunta de Beatriz foi "nada, só dependência" (`contexto/slack/arquitetura.md:155-156`).
- O formato de resposta evoluiu só por acréscimo de campos: profissional e serviço (`5da94bb`, 2021-10-05) e convênio (`bc6e413`, 2022-04-11).

### Negativas

- A API compartilha o ciclo de deploy do monólito: no incidente de 2022-04-12 o app teve erro 500 em `GET /api/v1/agendamentos` durante a migração de schemas (`docs/postmortems/2022-04-12-deploy-travado.md:20`).
- O contrato foi rascunhado no Postman (`contexto/slack/arquitetura.md:96`), e em 2022-01-19 o link da documentação no README apontava para um workspace antigo (`contexto/slack/arquitetura.md:138`). Só em 2025 o contrato da v1 passou a ser listado no README do repositório (versão `dafd64b`, 2025-09-16, `README.md`).

**Needs Input:** a política de depreciação da v1 e quando seria criada uma v2. A regra "a v1 continua viva até o pessoal atualizar" (`contexto/slack/arquitetura.md:84`) não tem critério de encerramento registrado.

## Evidências

- **Commits:** `fd9a487` (2019-06-14, plano com GraphQL), `4381c6b` (2021-03-02), `e75f608` (2021-03-04), `c1f87bc` (2021-03-09), `5d1b376` (2021-03-11), `b267361` (2021-03-17), `4f09b9c` (2021-03-23), `5da94bb` (2021-10-05), `bc6e413` (2022-04-11).
- **Arquivos:** `routes/api.php`, `app/Providers/RouteServiceProvider.php`, `app/Http/Controllers/Api/V1/AgendamentoController.php`, `app/Http/Controllers/Api/V1/HorarioController.php`, `tests/Feature/Api`.
- **Rastros:** `contexto/slack/arquitetura.md:80-87` (proposta, objeção e escolha da URL), `:93` (fechamento), `:96` (rascunho no Postman), `:100` (produção), `:138` (link quebrado), `:155-157` (v1 mantida); `docs/ARQUITETURA.md:69` (GraphQL previsto); `docs/postmortems/2022-04-12-deploy-travado.md:20`.
