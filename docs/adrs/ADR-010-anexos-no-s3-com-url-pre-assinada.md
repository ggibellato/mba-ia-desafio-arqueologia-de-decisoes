# ADR-010: Anexos no S3 com download por URL pré-assinada

- **Status:** Accepted
- **Data:** 2021-08-10
- **Relações:** depends on [ADR-009](ADR-009-migracao-da-vps-para-a-aws.md); relates to [ADR-011](ADR-011-sessao-do-painel-no-redis.md)

## Contexto e problema

Desde junho de 2019 os anexos de agendamento (exames e documentos enviados pela recepção) ficavam no disco local do servidor, em storage/app/anexos (pasta fora do Git), e o download passava pelo Laravel, que conferia o login antes de entregar o arquivo (`33e9bfb`, 2019-06-07; `app/Http/Controllers/AnexoController.php` na versão inicial; descrição em `docs/ARQUITETURA.md:16` e `:55`, texto de 2019).

Em 2021-08-09, no fim do dia, a segunda instância da aplicação entrou atrás do balanceador (`contexto/slack/arquitetura.md:113`). Em 2021-08-10 a Clínica Movimento relatou que "o anexo sumiu": o exame subido de manhã dava 404, e o erro se reproduzia "uma vez sim uma vez não" (`contexto/slack/arquitetura.md:114-115`). A causa apontada foi que o anexo ia para o disco local de uma instância e o download caía na outra (`contexto/slack/arquitetura.md:116`). A decisão de voltar a uma instância foi provisória, "até resolver" (`contexto/slack/arquitetura.md:119-120`).

## Fatores de decisão

- Os anexos precisam estar acessíveis a partir de qualquer instância da aplicação atrás do balanceador (`contexto/slack/arquitetura.md:116`).
- O arquivo "nunca fica público" (`contexto/slack/arquitetura.md:121`).
- O download deve expirar em "poucos minutos" (`contexto/slack/arquitetura.md:121`).
- O armazenamento já existente no disco local precisava ser levado para o novo destino, o que gerou um comando de cópia (`contexto/slack/arquitetura.md:125`).

## Opções consideradas

1. **Armazenar os anexos no S3 e entregar o download por URL pré-assinada temporária.**
2. **Manter o disco local do servidor, com download pelo Laravel**: é o desenho anterior, que falhou com duas instâncias (`33e9bfb`; `contexto/slack/arquitetura.md:116`).

**Needs Input:** quais outras alternativas ao S3 foram avaliadas em 2021-08-10 (por exemplo, disco compartilhado entre as instâncias ou sticky session no balanceador). Nenhuma fonte as menciona; a conversa registra apenas a decisão (`contexto/slack/arquitetura.md:121`).

## Decisão

Opção escolhida: **anexos no S3, com download por URL pré-assinada**. Registro de Rafael Lima, em 2021-08-10 11:05: "anexos vão pro S3. download por URL pré-assinada (`temporaryUrl`), expirando em poucos minutos. o arquivo nunca fica público" (`contexto/slack/arquitetura.md:121`). A sessão foi movida para o Redis no mesmo movimento (`contexto/slack/arquitetura.md:122`), o que é tratado na [ADR-011](ADR-011-sessao-do-painel-no-redis.md).

O que a decisão trouxe ao código e à infraestrutura:

- O disco `s3` e o serviço S3 local no compose de desenvolvimento (`72295a3`, 2021-08-10), e os anexos gravados no S3 com download por redirect para uma URL temporária (`1eec607`, 2021-08-11; `app/Anexos/ArmazenamentoAnexos.php:14-16`, `:41-47`; `app/Http/Controllers/AnexoController.php:26-30`). A validade da URL, `VALIDADE_MINUTOS`, é de 10 minutos desde `1eec607`.
- Um comando para copiar os anexos locais para o S3 (`220dd2e`, 2021-08-12), removido depois de executado (`d7a7363`, 2022-08-09).
- Um endereço público próprio para assinar as URLs, distinto do endpoint interno (`config/filesystems.php:56`; `app/Anexos/ArmazenamentoAnexos.php:49-58`).
- Bucket com bloqueio de acesso público e criptografia e uma role da aplicação só com put/get, criados por Thiago Fonseca e prontos em produção em 2021-08-12 (`contexto/slack/arquitetura.md:123`, `:127`).

Cerca de 41 mil arquivos foram copiados e as duas instâncias voltaram ao balanceador em 2021-08-18; os arquivos locais foram apagados em 2021-08-19 (`contexto/slack/arquitetura.md:131`, `:134`).

## Consequências

### Positivas

- Upload e download passaram a funcionar alternando instâncias: "testei upload e download alternando instância, tudo ok" (`contexto/slack/arquitetura.md:132`).
- As duas instâncias voltaram ao balanceador (`contexto/slack/arquitetura.md:131`).
- O arquivo não é servido de forma pública: o acesso é por URL temporária (`contexto/slack/arquitetura.md:121`; `app/Anexos/ArmazenamentoAnexos.php:41-47`).

### Negativas

- O desenvolvimento local passou a precisar de um serviço compatível com S3 no compose, com dois endereços, o interno e o público para assinar as URLs (`docker-compose.yml:71`; `config/filesystems.php:56`). Em 2025-07-08 o serviço local trocou de MinIO para a imagem adobe/s3mock (`23ac85a`).
- A descrição de `docs/ARQUITETURA.md:16` e `:55` (disco local, download pelo Laravel) ficou desatualizada em relação a esta decisão.

**Needs Input:** por que a validade ficou em 10 minutos. A conversa diz "poucos minutos" (`contexto/slack/arquitetura.md:121`) e o valor 10 só aparece no código (`app/Anexos/ArmazenamentoAnexos.php:16`).

**Needs Input:** quem mantém o bucket, a role e a criptografia. A configuração é citada em `contexto/slack/arquitetura.md:123`, mas não está no repositório, e não há como verificá-la aqui.

**Needs Input:** por que o serviço S3 local trocou de MinIO para adobe/s3mock em 2025. Só consta a mensagem do commit `23ac85a`.

## Evidências

- **Commits:** `33e9bfb` (2019-06-07, upload de anexos em disco local), `72295a3` (2021-08-10, disco s3 e serviço S3 local no compose), `1eec607` (2021-08-11, anexos no S3 com URL temporária), `220dd2e` (2021-08-12, comando de migração dos anexos locais), `d7a7363` (2022-08-09, remoção dos comandos de migração), `23ac85a` (2025-07-08, troca do S3 local).
- **Arquivos:** `app/Anexos/ArmazenamentoAnexos.php`, `app/Http/Controllers/AnexoController.php`, `config/filesystems.php`, `docker-compose.yml`, `docs/ARQUITETURA.md`.
- **Rastros:** `contexto/slack/arquitetura.md:113-134` (gatilho, decisão e execução).
