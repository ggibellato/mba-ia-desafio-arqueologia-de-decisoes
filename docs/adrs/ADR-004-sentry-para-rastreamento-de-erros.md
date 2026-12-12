# ADR-004: Sentry para rastreamento de erros

- **Status:** Accepted
- **Data:** 2019-09-10
- **Relações:** nenhuma.

## Contexto e problema

Em 2019-09-10 o commit `2bc64ae` ("sentry", Rafael Lima) passou a enviar ao Sentry os erros não tratados da aplicação: incluiu o pacote sentry/sentry-laravel (versão ^1.1) em `composer.json`, chamou a captura de exceções no tratador de exceções (`app/Exceptions/Handler.php`), criou `config/sentry.php` e acrescentou a variável do DSN (Data Source Name) em `.env.example`.

Nenhuma fonte registra o problema que motivou a adoção, quem decidiu ou o que foi comparado. O commit tem só a mensagem "sentry", e o Sentry não aparece nas conversas de `contexto/` nem em `docs/ARQUITETURA.md` como decisão. A primeira menção documental é de 2022: o postmortem do incidente de 2022-04-12 o lista na infraestrutura ("Sentry para erros", `docs/postmortems/2022-04-12-deploy-travado.md:31`).

**Needs Input:** qual problema levou a adotar uma ferramenta de rastreamento de erros em 2019-09 e quem tomou a decisão.

## Fatores de decisão

**Needs Input:** os fatores que pesaram na escolha (custo, hospedagem, integração com Laravel, outros). Nenhuma fonte os registra.

## Opções consideradas

1. **Sentry como serviço externo**, via o pacote sentry/sentry-laravel (`2bc64ae`, 2019-09-10). É o que o repositório mostra.

**Needs Input:** quais alternativas foram avaliadas e por que foram descartadas. Nenhuma fonte cita outra ferramenta.

## Decisão

Opção escolhida: **Sentry**. O registro da decisão é apenas o commit `2bc64ae` (2019-09-10), cujo conteúdo é descrito em "Contexto e problema". Esse commit também configurou o envio de trilhas (breadcrumbs) com logs, consultas SQL (Structured Query Language), valores vinculados às consultas e informações de fila (`config/sentry.php`, versão de `2bc64ae`).

A integração foi atualizada para a versão 4 em `4e03756` (2024-09-24, Thiago Fonseca, "chore(deps): sentry-laravel 4"), que reescreveu `config/sentry.php`. O estado atual é este:

- O tratador de exceções chama `Integration::captureUnhandledException` (`app/Exceptions/Handler.php:27-29`).
- O DSN vem de `SENTRY_LARAVEL_DSN` (`config/sentry.php:11`), vazio em `.env.example:55`; a taxa de amostragem de traces é 0 (`.env.example:56`).
- `send_default_pii` é falso por padrão (`config/sentry.php:54`).

**Needs Input:** a política de dados pessoais enviados ao Sentry. O sistema guarda dados de pacientes, e nenhuma fonte diz se `send_default_pii` falso foi escolha ou apenas o padrão do pacote, nem por que `sql_bindings`, ligado em `2bc64ae`, está desligado em `4e03756` (`config/sentry.php:84`, `:112`).

## Consequências

### Positivas

Observadas no incidente de 2022-04-12 (efeitos reais, não motivos da decisão):

- O Sentry abriu o alerta às 10h14 com o erro de coluna inexistente em volume alto (`docs/postmortems/2022-04-12-deploy-travado.md:41`), e o postmortem registra: "O Sentry detectou o problema em dois minutos e agrupou os erros por mensagem, o que deixou claro que era a coluna faltando" (`:65`).
- O fim do incidente foi confirmado pelo Sentry: "Erros 500 cessam no Sentry" (`:49`).
- Em 2022-06-27 09:10, o Sentry sem erros serviu de verificação após a migração do banco: "Sentry tranquilo até agora" (`contexto/slack/arquitetura.md:147`).

### Negativas

- A detecção de falhas em produção passou a depender de um serviço externo, fora do repositório: a configuração do alerta pedido no postmortem (500 eventos em 5 minutos, `docs/postmortems/2022-04-12-deploy-travado.md:84`) fica no Sentry, e o repositório não mostra se foi criado.

## Evidências

- **Commits:** `2bc64ae` (2019-09-10, "sentry": adoção), `4e03756` (2024-09-24, atualização para sentry-laravel 4).
- **Arquivos:** `app/Exceptions/Handler.php`, `config/sentry.php`, `composer.json:14`, `.env.example:55-56`.
- **Rastros:** `docs/postmortems/2022-04-12-deploy-travado.md:31`, `:41`, `:49`, `:65`, `:84`; `contexto/slack/arquitetura.md:140`, `:147`.
