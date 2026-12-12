# ADR-005: Fila Redis com worker dedicado para o envio de lembretes

- **Status:** Accepted
- **Data:** 2020-02-12
- **Relações:** relates to [ADR-009](ADR-009-migracao-da-vps-para-a-aws.md)

## Contexto e problema

Desde junho de 2019 o lembrete de consulta era enviado por e-mail dentro do próprio comando agendado `lembretes:enviar`, que rodava a cada 10 minutos, de forma síncrona e com uma conexão SMTP por mensagem (`2187466`, `app/Console/Commands/EnviarLembretes.php`). O envio síncrono nasceu provisório: "por enquanto síncrono mesmo, são 3 clínicas" (`contexto/slack/arquitetura.md:8`).

Em 2020-02-11 a Clínica Movimento reclamou de pacientes que recebiam o mesmo lembrete duas ou três vezes. Uma execução tinha levado 14 minutos; como o agendador disparava a cada 10 minutos, a execução seguinte começava antes de a anterior terminar e as duas pegavam os mesmos agendamentos. A lentidão vinha do SMTP da VPS, que ficava lento à tarde (`contexto/slack/arquitetura.md:12-16`).

O problema tinha duas faces: a duplicidade e o tempo de execução, que crescia com o número de clínicas. Impedir só a sobreposição das execuções resolveria a primeira e pioraria a segunda, porque a execução seguinte seria pulada e os lembretes atrasariam (`contexto/slack/arquitetura.md:17-19`).

## Fatores de decisão

- Acabar com o lembrete duplicado reclamado pelas clínicas.
- Tirar o envio de dentro do comando agendado, para que a seleção não dependa da velocidade do envio.
- Não pesar no PostgreSQL, que já ficava apertado na VPS à tarde (`contexto/slack/arquitetura.md:25`).
- Não depender de um provedor de nuvem que a empresa não usava (`contexto/slack/arquitetura.md:28`).

## Opções consideradas

1. **Fila no Redis com um worker dedicado.**
2. **Fila no próprio banco (driver `database`)**: "o mais fácil, não precisa subir nada novo, só a tabela jobs" (`contexto/slack/arquitetura.md:24`). Descartada porque o worker faria polling e lock na tabela o tempo todo, o que pesaria no Postgres, e havia "a dúvida de em qual schema essa tabela ficaria" (`:25-26`).
3. **Fila gerenciada na nuvem (SQS, Simple Queue Service, da AWS)**: descartada porque a empresa não estava na AWS e não abriria conta "só pra ter fila"; "se um dia a gente for pra lá a gente revê" (`contexto/slack/arquitetura.md:27-28`).

Só impedir a sobreposição (`withoutOverlapping`) foi discutido antes, como paliativo. Não resolvia o tempo e ficou como complemento da opção escolhida (`contexto/slack/arquitetura.md:17-19`).

## Decisão

Opção escolhida: **fila no Redis com um worker dedicado**. Registro do fechamento, em 2020-02-12: "fechado: redis + worker dedicado. o comando vira `lembretes:enfileirar`, só seleciona o que tem que sair e despacha um job por lembrete" (`contexto/slack/arquitetura.md:31`). O job é o `EnviarLembreteAgendamento`, na fila `notificacoes`, separada da `default` "pq vai ter outras coisas lá" (`:32`).

O que a decisão trouxe ao código:

- Redis e o serviço `worker` no compose (`e4cf1d5`, 2020-02-12); o job de envio (`2fb26b9`, 2020-02-13); o comando `lembretes:enviar` substituído por `lembretes:enfileirar` (`d79772d`, 2020-02-17).
- Três proteções contra duplicidade, todas pedidas na mesma conversa: `withoutOverlapping` no agendamento (`app/Console/Kernel.php:15`); uma trava em cache por agendamento, de uma hora, para não despachar o mesmo lembrete duas vezes (`8142e75`, 2020-02-27; `app/Console/Commands/EnfileirarLembretes.php:33`), proposta em `contexto/slack/arquitetura.md:34-35`; e a verificação, no job, de que o lembrete ainda não saiu (`app/Jobs/EnviarLembreteAgendamento.php:32`).

A fila entrou no ar em 2020-02-17, com o worker num contêiner reiniciado por supervisor, e o comando de seleção passou a rodar em 3 segundos (`contexto/slack/arquitetura.md:42-43`).

## Consequências

### Positivas

- O lembrete duplicado sumiu: "nenhuma reclamação de duplicado desde ontem" (`contexto/slack/arquitetura.md:44`).
- A seleção deixou de depender do tempo de envio (de 14 minutos para 3 segundos).
- Os jobs ficam guardados no Redis e podem ser reprocessados: no incidente de 2022-04-12, os lembretes que falharam foram reenviados com `queue:retry` (`docs/postmortems/2022-04-12-deploy-travado.md:50`, `:68`).
- A interface de canal da [ADR-006](ADR-006-interface-de-canal-de-lembrete-e-sms-via-twilio.md) pôde ser chamada de dentro do job, sem mexer no agendamento.

### Negativas

- Todo lembrete passa a depender de dois componentes a mais, o Redis e o worker. No incidente de 2022-04-12 o worker teve de ser pausado à mão; cerca de 1.900 lembretes saíram atrasados e cerca de 300 não saíram (`docs/postmortems/2022-04-12-deploy-travado.md:21`, `:48`, `:74`).
- A fila entrega "pelo menos uma vez". O carimbo `lembrete_enviado_em` só é gravado depois do envio (`app/Jobs/EnviarLembreteAgendamento.php:36-38`): se o provedor aceita a mensagem e o job é interrompido antes, a nova tentativa reenvia. Foi o que aconteceu em 2024-03-11, com o provedor de SMS instável; o ajuste de 2024-03-12 (`83763e2`) passou o job para 30 segundos e 3 tentativas com espera crescente, o worker para `--timeout=60` e manteve o `retry_after` de 90 segundos (`contexto/slack/arquitetura.md:162-168`; `app/Jobs/EnviarLembreteAgendamento.php:17-21`; `docker-compose.yml:42`; `config/queue.php:69`). A janela diminuiu, mas não fechou.
- Na mesma conversa, Marcos Teixeira registrou que o `retry_after` da conexão precisa ser maior que o tempo limite do worker (`contexto/slack/arquitetura.md:166`): os tempos do job, do worker e da conexão têm de mudar juntos.

**Needs Input:** a escolha do Redis em vez do SQS ficou condicionada a "se um dia a gente for pra lá a gente revê" (`contexto/slack/arquitetura.md:28`). A empresa migrou para a AWS em 2021, e a fila continuou no Redis (ElastiCache), mas nenhuma fonte registra que essa revisão aconteceu. Falta saber se o SQS foi reavaliado e por que a fila permaneceu no Redis.

Em 2020 o worker era mantido no ar pelo supervisor da VPS (`contexto/slack/arquitetura.md:42`), configurado em `scripts/supervisor/horalis-worker.conf` (criado em `e4cf1d5`, removido em `cad4e26` com a saída da VPS, [ADR-009](ADR-009-migracao-da-vps-para-a-aws.md)). **Needs Input:** como o worker é mantido vivo em produção desde a migração para a AWS; nenhuma fonte descreve.

## Evidências

- **Commits:** `e4cf1d5` (2020-02-12, Redis e worker no compose), `2fb26b9` (2020-02-13, job de envio), `d79772d` (2020-02-17, `lembretes:enviar` vira `lembretes:enfileirar`), `8142e75` (2020-02-27, trava contra duplicado), `83763e2` (2024-03-12, ajuste de tempo e tentativas).
- **Arquivos:** `app/Console/Commands/EnfileirarLembretes.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Kernel.php`, `docker-compose.yml`, `config/queue.php`, `scripts/supervisor/horalis-worker.conf` (2020-2021); antes da decisão, `app/Console/Commands/EnviarLembretes.php` (removido em `d79772d`).
- **Rastros:** `contexto/slack/arquitetura.md:7-8` (envio síncrono provisório), `:12-44` (problema, opções e decisão), `:162-169` (ajuste de 2024); `docs/postmortems/2022-04-12-deploy-travado.md` (efeito no incidente de 2022).
- O `docs/ARQUITETURA.md:47-51`, de 2019, ainda descreve o envio síncrono anterior a esta decisão.
