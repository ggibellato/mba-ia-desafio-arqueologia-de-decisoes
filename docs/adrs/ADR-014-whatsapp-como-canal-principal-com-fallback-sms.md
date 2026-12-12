# ADR-014: WhatsApp como canal principal dos lembretes, direto na Cloud API da Meta, com fallback para SMS

- **Status:** Accepted
- **Data:** 2023-09-12
- **Relações:** amends [ADR-006](ADR-006-interface-de-canal-de-lembrete-e-sms-via-twilio.md)

## Contexto e problema

Desde 2020 o lembrete de consulta sai por um canal só, escolhido por configuração, atrás da interface `CanalLembrete` ([ADR-006](ADR-006-interface-de-canal-de-lembrete-e-sms-via-twilio.md)). Naquele ano o SMS foi adotado porque o e-mail não reduzia as faltas, e o WhatsApp já era pedido pelas clínicas, mas "whatsapp oficial hoje é bem burocrático" (`contexto/slack/arquitetura.md:49-50`). A decisão de 2020 deixou o caminho preparado: "quando vier whatsapp é só mais uma" implementação (`contexto/slack/arquitetura.md:57`).

Em julho e agosto de 2023, um piloto em 40 clínicas levou as faltas de 18% para 11% (`contexto/slack/geral.md:87`). Em 2023-09-12 foi anunciado que, "a partir de hoje", o WhatsApp é o canal principal dos lembretes em todas as clínicas, com o SMS de fallback (`contexto/slack/geral.md:85`). O WhatsApp só vai para o paciente com `aceita_whatsapp` marcado; sem aceite, ou se a mensagem falhar, sai SMS "como antes" (`contexto/slack/geral.md:86`).

## Fatores de decisão

- Reduzir as faltas: no piloto, de 18% para 11% (`contexto/slack/geral.md:87`).
- O pedido de WhatsApp existia desde 2020 (`contexto/slack/geral.md:89`).
- O SMS é "caro por mensagem" e o paciente lê muito menos que no WhatsApp (`contexto/slack/geral.md:94`).
- Não pagar por mensagem "em cima do que a meta já cobra" nem ter "mais um intermediário guardando dado de paciente" (`contexto/slack/geral.md:96`).
- Manter simples a integração: "template aprovado no gerenciador da Meta e uma chamada HTTP por lembrete" (`contexto/slack/geral.md:97`).
- Não mexer no job de envio: a interface de 2020 permitia acrescentar o canal sem alterá-lo (`contexto/slack/geral.md:90-91`).

## Opções consideradas

1. **WhatsApp pela Cloud API da Meta, direta, como canal principal, com SMS de fallback.**
2. **Ficar só no SMS**: descartada porque "o SMS é o 18% do piloto. é caro por mensagem e paciente lê muito menos que whatsapp" (`contexto/slack/geral.md:93-94`).
3. **WhatsApp por um BSP (Business Solution Provider, intermediário oficial do WhatsApp)**: a equipe olhou dois, e descartou porque "cobram por mensagem em cima do que a meta já cobra, e seria mais um intermediário guardando dado de paciente" (`contexto/slack/geral.md:95-96`).

**Needs Input:** como o piloto de julho e agosto de 2023 foi feito. As fontes falam de 40 clínicas no piloto (`contexto/slack/geral.md:87`), mas o primeiro código de WhatsApp na `main` é de 2023-09-05 (`174d1ba`); falta saber em que versão do sistema o piloto rodou.

**Needs Input:** os dois BSPs avaliados não são nomeados nas fontes, nem os preços comparados. Falta saber quais eram e quanto cobravam.

## Decisão

Opção escolhida: **WhatsApp pela Cloud API da Meta, chamada direta, como canal principal, com SMS de fallback**. O registro do fechamento é o anúncio de 2023-09-12 (`contexto/slack/geral.md:85-86`), no mesmo dia do commit `16d93d2`.

O que a decisão trouxe ao código:

- O canal WhatsApp, uma chamada HTTP ao Graph API da Meta com um template aprovado, usado só para paciente com `aceita_whatsapp` e telefone (`174d1ba`, 2023-09-05; `app/Lembretes/Canais/WhatsAppCloud.php`). A versão da API, o token, o identificador do número e o nome do template vêm de variáveis de ambiente (`config/lembretes.php:9-15`).
- O opt-in no cadastro do paciente: coluna `aceita_whatsapp`, com padrão falso, capturada no painel (`e1dc55f`, 2023-09-06; `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`). O aceite "fica no cadastro do paciente no painel. no app entra na próxima versão" (`contexto/slack/geral.md:92`).
- A cadeia de canais: o `CanalComFallback` percorre os canais na ordem configurada, pula os que não aceitam o paciente, e, se um falha, registra aviso e tenta o próximo; se todos falham, lança exceção (`16d93d2`, 2023-09-12; `app/Lembretes/CanalComFallback.php`). A configuração trocou o canal único por env pela lista ordenada `['whatsapp', 'sms']` (`config/lembretes.php:7`), montada pela `FabricaDeCanais`. Nas palavras da equipe: "mais uma implementação do `CanalLembrete`, com uma cadeia que tenta o whatsapp e cai pro sms. quase não mexemos no job" (`contexto/slack/geral.md:90`).
- Testes da cadeia, incluindo "sem aceite vai por SMS" e "falha no WhatsApp cai para SMS" (`0e38e8f`, 2023-09-19; `tests/Unit/CanalComFallbackTest.php`).

Esta decisão emenda a [ADR-006](ADR-006-interface-de-canal-de-lembrete-e-sms-via-twilio.md), que previa um canal por configuração: passa a existir uma lista ordenada com fallback. A interface e a implementação de SMS daquela decisão seguem em uso.

## Consequências

### Positivas

- No piloto, as faltas caíram de 18% para 11% (`contexto/slack/geral.md:87`). As fontes tratam o 18% como o resultado com SMS (`contexto/slack/geral.md:94`).
- O canal entrou sem alterar o job de envio ("quase não mexemos no job", `contexto/slack/geral.md:90`); a equipe comentou: "a interface de 2020 se pagou" (`contexto/slack/geral.md:91`).
- O paciente sem aceite, ou com falha no WhatsApp, continua recebendo o lembrete por SMS (`contexto/slack/geral.md:86`).

### Negativas

- O lembrete depende de um template aprovado no gerenciador da Meta, fora do repositório (`contexto/slack/geral.md:97`). O texto da mensagem segue como parâmetro desse template (`app/Lembretes/Canais/WhatsAppCloud.php`).
- O WhatsApp só alcança quem deu o aceite no painel; o aceite pelo app ficou para "a próxima versão" (`contexto/slack/geral.md:92`).
- A equipe passa a operar diretamente a conta e o template na Meta, sem intermediário (`contexto/slack/geral.md:96-97`).

**Needs Input:** o motivo do opt-in. As fontes dizem o que ele faz, mas não se existe por exigência da Meta, por obrigação legal ou por escolha de produto.

**Needs Input:** se o app do paciente chegou a enviar o aceite. As fontes só registram "no app entra na próxima versão" (`contexto/slack/geral.md:92`), sem rastro posterior.

## Evidências

- **Commits:** `174d1ba` (2023-09-05, canal WhatsApp pela Cloud API), `e1dc55f` (2023-09-06, opt-in no cadastro do paciente), `16d93d2` (2023-09-12, WhatsApp como canal principal com fallback para SMS), `0e38e8f` (2023-09-19, testes do fallback); `5b4aca3` (2023-12-05, remoção do canal de e-mail).
- **Arquivos:** `app/Lembretes/CanalComFallback.php`, `app/Lembretes/FabricaDeCanais.php`, `app/Lembretes/Canais/WhatsAppCloud.php`, `config/lembretes.php`, `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`.
- **Rastros:** `contexto/slack/geral.md:85-97` (anúncio, piloto, alternativas e motivos); `contexto/slack/arquitetura.md:49-57` (pedido de WhatsApp e preparo da interface em 2020).
- O `docs/ARQUITETURA.md:9`, anterior a esta decisão, ainda diz que os pacientes só recebem lembretes por e-mail.
