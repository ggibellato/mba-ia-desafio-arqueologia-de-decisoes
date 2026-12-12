# ADR-008: Autenticação da API do paciente com Laravel Sanctum (token opaco, um por dispositivo)

- **Status:** Accepted
- **Data:** 2021-02-17
- **Relações:** depends on [ADR-007](ADR-007-api-rest-versionada-na-url.md); depends on [ADR-003](ADR-003-um-schema-por-clinica.md); amended by [ADR-013](ADR-013-schema-unico-com-tenant-id.md)

## Contexto e problema

Em 2021-02-17 Rafael Lima e Beatriz Nogueira fecharam o escopo do app do paciente: ver horários livres, marcar, ver os agendamentos e cancelar. Até então "tudo é Blade"; a API passaria a morar no mesmo monolito, em `routes/api.php` (`contexto/slack/arquitetura.md:80-82`). A API REST versionada na URL é a decisão da [ADR-007](ADR-007-api-rest-versionada-na-url.md), tomada na mesma conversa.

Faltava definir como o app se autentica. Beatriz propôs JWT com o pacote tymon/jwt-auth, "que eu usava no meu emprego anterior" (`contexto/slack/arquitetura.md:88`). Juliana Prado objetou que o JWT stateless é "chato de revogar": o paciente perde o celular, a clínica bloqueia o paciente, e é preciso derrubar o token (`:89`).

No dia seguinte surgiu uma segunda questão: o paciente faz login antes de o sistema saber a clínica dele, então era preciso decidir em que schema ficaria a tabela de tokens (`contexto/slack/arquitetura.md:94`).

## Fatores de decisão

- Poder revogar o acesso quando o paciente perde o celular ou a clínica o bloqueia (`contexto/slack/arquitetura.md:89`).
- Não reinventar um mecanismo de sessão por cima do JWT (`:91`).
- Preferir o que é oficial do Laravel e evitar uma dependência de terceiro (`:92`).
- Cada dispositivo ter o seu próprio token (`:93`).
- O login acontece antes de se conhecer a clínica do paciente (`:94`).

## Opções consideradas

1. **Laravel Sanctum, com token opaco guardado no banco e um token por dispositivo.**
2. **JWT com o pacote tymon/jwt-auth**: proposta de Beatriz Nogueira (`contexto/slack/arquitetura.md:88`). Para contornar a revogação, ela sugeriu "blacklist no cache, ou token curto com refresh" (`:90`). Rafael Lima respondeu que isso "reinventa sessão em cima de jwt" (`:91`) e a opção foi descartada.

Nenhuma outra alternativa (Passport, OAuth) é mencionada nas fontes.

## Decisão

Opção escolhida: **Laravel Sanctum, com token opaco guardado no banco e um por dispositivo**. Registro do fechamento, em 2021-02-17 às 10:30: "fechado: REST, /api/v1, Sanctum com um token por dispositivo" (`contexto/slack/arquitetura.md:93`). Os motivos dados na conversa: "token opaco guardado no banco, revogar é apagar a linha" (`:91`) e "é oficial do laravel, menos uma dependência de terceiro" (`:92`).

O que a decisão trouxe ao código:

- O Sanctum foi instalado em `4381c6b` (2021-03-02) e o login do paciente por token entrou em `e75f608` (2021-03-04). O login recebe e-mail, senha, o slug da clínica e, opcionalmente, o nome do dispositivo, e devolve um token do tipo Bearer, criado com o nome do dispositivo (ou `app`, se ele não for informado), com resposta 201 (`app/Http/Controllers/Api/V1/AuthController.php:17-45`). O modelo do paciente usa o recurso de tokens do Sanctum (`app/Models/Paciente.php:9,13`).
- A rota de login é pública e as demais rotas da API passam por `auth:sanctum` e depois por `tenant` (`routes/api.php:9,11`).
- Em 2021-02-18 Rafael Lima definiu que a tabela de tokens ficaria no schema da clínica e que o app mandaria o slug no login e o cabeçalho `X-Clinica` nas demais chamadas, com o middleware ajustando o `search_path` antes do Sanctum (`contexto/slack/arquitetura.md:94-95`). Em `e75f608` o middleware de schema passou a usar o cabeçalho quando não havia usuário autenticado.
- Mudança posterior: em `9356b12` (2022-07-12, "fix(api): tenant identificado pelo dono do token") o middleware que lia o cabeçalho foi removido e as rotas passaram a `['auth:sanctum', 'tenant']`. Hoje a clínica vem do `tenant_id` do paciente dono do token (`app/Http/Middleware/IdentificarTenant.php:17-25`); o slug continua obrigatório só no login (`app/Http/Controllers/Api/V1/AuthController.php:20,24`). A ata de 2022-05-20 previa a clínica "do usuário logado (ou do token, na API)" e a tarefa de ajustar a API para carregar o tenant (`contexto/atas/2022-05-20-reuniao-tenancy.md:52`, `:81`).

## Consequências

### Positivas

- A revogação é a que a conversa de 2021 descreveu: o token fica numa linha do banco (`contexto/slack/arquitetura.md:91`).
- Cada dispositivo tem seu token, identificado pelo nome do dispositivo enviado no login (`app/Http/Controllers/Api/V1/AuthController.php:36`).
- O mecanismo é o oficial do Laravel, sem dependência de terceiro (`contexto/slack/arquitetura.md:92`).
- Desde `9356b12` as chamadas autenticadas não dependem do cabeçalho `X-Clinica`: o tenant sai do dono do token. O teste de isolamento entre clínicas foi alterado nesse commit (`tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`).

### Negativas

- O desenho dos tokens ficou preso ao schema por clínica ([ADR-003](ADR-003-um-schema-por-clinica.md)): a tabela de tokens no schema da clínica obrigou o app a mandar o slug no login e o cabeçalho `X-Clinica` nas demais chamadas, para o middleware ajustar o `search_path` antes do Sanctum (`contexto/slack/arquitetura.md:94-95`). Com a unificação do banco, essa parte teve de mudar ([ADR-013](ADR-013-schema-unico-com-tenant-id.md), `9356b12`).

**Needs Input:** a expiração dos tokens ser `null` é decisão consciente? As fontes não dizem; o commit `40d1dc9` é um upgrade geral e não comenta o assunto.

**Needs Input:** como um token é revogado na prática hoje? A fonte da decisão cita "revogar é apagar a linha" (`contexto/slack/arquitetura.md:91`), mas nenhuma fonte mostra o procedimento nem uma tela que o faça.

O cabeçalho `X-Clinica` existia porque a tabela de tokens ficava no schema de cada clínica e o middleware precisava saber o schema antes do Sanctum (`contexto/slack/arquitetura.md:94-95`). A unificação levou todas as tabelas para um schema único, e a ata de 2022-05-20 definiu que a clínica passaria a ser identificada "do token, na API" (`contexto/atas/2022-05-20-reuniao-tenancy.md:52`, `:81`); o `9356b12` executou isso. Por isso esta decisão foi emendada pela [ADR-013](ADR-013-schema-unico-com-tenant-id.md).

**Needs Input:** o app já instalado ainda envia `X-Clinica`, e o cabeçalho é simplesmente ignorado? Nenhuma fonte responde.

## Evidências

- **Commits:** `4381c6b` (2021-03-02, instala o Sanctum), `e75f608` (2021-03-04, login do paciente por token e uso do cabeçalho `X-Clinica` sem usuário), `9356b12` (2022-07-12, tenant pelo dono do token), `40d1dc9` (2023-07-11, migration `expires_at`).
- **Arquivos:** `app/Http/Controllers/Api/V1/AuthController.php`, `routes/api.php`, `app/Http/Middleware/IdentificarTenant.php`, `config/sanctum.php`, `tests/Feature/Api/AuthTokenTest.php`.
- **Rastros:** `contexto/slack/arquitetura.md:88-93` (decisão de 2021-02-17), `:94-95` (schema da tabela de tokens e cabeçalho `X-Clinica`, 2021-02-18); `contexto/atas/2022-05-20-reuniao-tenancy.md:52`, `:81`.
