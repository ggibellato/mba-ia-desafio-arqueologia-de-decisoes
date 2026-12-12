# ADR-006: Interface de canal de lembrete e SMS via Twilio

- **Status:** Accepted
- **Data:** 2020-03-10
- **Relações:** depends on [ADR-005](ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md); amended by [ADR-014](ADR-014-whatsapp-como-canal-principal-com-fallback-sms.md)

## Contexto e problema

Até março de 2020 o lembrete de consulta saía só por e-mail. Em 2020-03-10, Helena Duarte relatou que, depois de conversar com 6 clínicas, todas diziam que "paciente não lê e-mail", e que a Odonto Vila Mariana tinha medido faltas de 22% em fevereiro. As clínicas pediam SMS e, muitas, também WhatsApp (`contexto/slack/arquitetura.md:46-49`).

Duas perguntas foram decididas na mesma conversa: qual canal usar para chegar ao paciente e como o envio se liga ao job de lembretes, que já existia desde a [ADR-005](ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md). Helena pediu que o código ficasse preparado para um futuro WhatsApp (`contexto/slack/arquitetura.md:55`).

## Fatores de decisão

- Reduzir as faltas, já que o e-mail não era lido pelo paciente (`contexto/slack/arquitetura.md:46-47`).
- Entregar rápido: "whatsapp oficial hoje é bem burocrático. sms dá pra fazer rápido" (`contexto/slack/arquitetura.md:50`).
- Não construir infraestrutura própria de envio: "provedor externo, não vou inventar nada" (`contexto/slack/arquitetura.md:54`).
- Deixar o job de envio ignorante do provedor, para aceitar outros canais depois (`contexto/slack/arquitetura.md:55-57`).
- Manter a configuração simples no começo (`contexto/slack/arquitetura.md:58-59`).

## Opções consideradas

1. **SMS via Twilio, atrás de uma interface de canal.**
2. **Continuar só com e-mail, ajustando texto e horário** (24 h e 2 h antes), proposta de Marcos Teixeira (`contexto/slack/arquitetura.md:51`). Descartada: Helena respondeu que "o paciente não abre o e-mail, não é questão de horário" (`:52`), e Rafael Lima concordou (`:53`).
3. **WhatsApp já em 2020.** Adiado por ser "bem burocrático" (`contexto/slack/arquitetura.md:50`); Helena pediu "deixa preparado" (`:55`).

**Needs Input:** outros provedores de SMS não aparecem nas fontes. O Twilio foi escolhido porque Rafael "olhei o Twilio, API simples e tem número brasileiro" (`contexto/slack/arquitetura.md:54`), sem comparação registrada. Falta saber quais outros provedores foram considerados e por que foram descartados.

## Decisão

Opção escolhida: **SMS via Twilio, atrás de uma interface de canal**. Registro de 2020-03-10: "o job não chama o Twilio direto. cria uma interface `CanalLembrete` com `enviar($paciente, $mensagem)`, e o e-mail vira só uma implementação dela" e "o SMS é outra implementação. quando vier whatsapp é só mais uma" (`contexto/slack/arquitetura.md:56-57`).

A seleção do canal ficou simples: à pergunta de Juliana Prado se a clínica escolheria nas configurações, Rafael respondeu "por enquanto simples: um canal pra todo mundo, configurado no .env" (`contexto/slack/arquitetura.md:58-59`). Rafael fez a interface e Marcos plugou o Twilio por cima (`contexto/slack/arquitetura.md:60-61`).

O que a decisão trouxe ao código:

- A interface, com o e-mail reduzido a uma implementação dela; o mailable e a view de e-mail antigos foram removidos (`850b301`, 2020-03-10; `app/Lembretes/CanalLembrete.php:7-14`).
- O canal de SMS sobre a API REST do Twilio (`8aad430`, 2020-03-12; `app/Lembretes/Canais/SmsTwilio.php`) e a ligação da interface à implementação no container (`app/Providers/AppServiceProvider.php:19`).
- A configuração do canal e das credenciais do Twilio pelo ambiente (`ecca671`, 2020-03-16; `config/lembretes.php:17-22`).

O e-mail deixou de ser o canal: o padrão de `LEMBRETES_CANAL` passou de `email` para `sms` em `ecca671`; a implementação de e-mail só foi apagada do código em `5b4aca3` (2023-12-05), quando a cadeia da [ADR-014](ADR-014-whatsapp-como-canal-principal-com-fallback-sms.md) já usava só WhatsApp e SMS.

O SMS entrou em produção em 2020-03-16, primeiro nas 3 clínicas parceiras (`contexto/slack/arquitetura.md:65`). A [ADR-014](ADR-014-whatsapp-como-canal-principal-com-fallback-sms.md) emendou depois esta decisão: o canal único do `.env` foi substituído por uma lista de canais com WhatsApp principal e SMS como fallback.

## Consequências

### Positivas

- O job de envio não conhece o provedor; trocar ou acrescentar canal é uma nova implementação da interface (`contexto/slack/arquitetura.md:56-57`). Em 2023 o WhatsApp entrou "como mais uma implementação do `CanalLembrete`", e "quase não mexemos no job" (`contexto/slack/geral.md:90`).
- O canal de log para desenvolvimento pôde ser acrescentado sem tocar no job (`8e6ba6a`, 2020-07-08).

### Negativas

- Dependência de um provedor externo pago, com custo por mensagem: "uns centavos" (`contexto/slack/arquitetura.md:64`). Em 2023, Rafael disse que o SMS "é caro por mensagem e paciente lê muito menos que whatsapp" (`contexto/slack/geral.md:94`).
- Um único canal para todas as clínicas, sem escolha por clínica (`contexto/slack/arquitetura.md:58-59`).


## Evidências

- **Commits:** `850b301` (2020-03-10, interface de canal), `8aad430` (2020-03-12, canal de SMS pelo Twilio), `ecca671` (2020-03-16, configuração no ambiente), `8e6ba6a` (2020-07-08, canal de log), `5b4aca3` (2023-12-05, remoção do canal de e-mail).
- **Arquivos:** `app/Lembretes/CanalLembrete.php`, `app/Lembretes/Canais/SmsTwilio.php`, `app/Providers/AppServiceProvider.php`, `config/lembretes.php`.
- **Rastros:** `contexto/slack/arquitetura.md:46-65` (problema, alternativas, decisão, entrada em produção), `:62-64` (conta no Twilio e custo por SMS); `contexto/slack/geral.md:90`, `:94` (uso da interface e custo, em 2023).
- O `docs/ARQUITETURA.md:49-51`, de 2019, ainda descreve o lembrete só por e-mail, anterior a esta decisão.
