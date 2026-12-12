# ADR-012: Criptografia de campo para CPF e notas clínicas, com hash do CPF para a busca

- **Status:** Accepted
- **Data:** 2022-05-04
- **Relações:** nenhuma.

## Contexto e problema

Desde o kickoff de 2019, cada clínica tinha o seu próprio schema no banco (`docs/ARQUITETURA.md:28`; `contexto/atas/2019-04-02-kickoff-tecnico.md:55`). Em maio de 2022 a equipe avaliava passar a guardar os dados de todas as clínicas juntos, identificando a clínica de cada registro. A DPO (Encarregada de Dados) externa, Paula Mendes, respondeu por e-mail em 2022-05-03 que isso não é proibido pela LGPD (Lei Geral de Proteção de Dados Pessoais), mas "muda o nível de proteção que hoje vem 'de graça' pela separação" (`contexto/emails/2022-05-03-dpo-criptografia.md:14`).

Ela pediu que as notas clínicas (dado de saúde, sensível) e o CPF dos pacientes fossem gravados já criptografados pela aplicação, campo a campo, de modo que quem olhasse a tabela visse só texto embaralhado (`contexto/emails/2022-05-03-dpo-criptografia.md:16-17`). Pediu também que a busca por CPF continuasse funcionando, porque "a recepção busca paciente por CPF o tempo todo" e o CPF criptografado "não pode ser pesquisado diretamente" (`:23`). Por isso as duas partes, a criptografia e o hash para a busca, são uma decisão só. Na resposta de 2022-05-04, Rafael Lima aceitou: "Vamos fazer a criptografia de CPF e notas clínicas antes de qualquer unificação, com o hash para a busca por CPF do jeito que você descreveu" (`:52`).

## Fatores de decisão

- Proteger dado de saúde e CPF contra quem acessa o banco diretamente, ou contra uma consulta que traga registros de outra clínica, cenário que a unificação em uma base só amplia (`contexto/emails/2022-05-03-dpo-criptografia.md:20`).
- Manter a busca de paciente por CPF na recepção (`:23`).
- A chave do cálculo do hash deve ficar separada do banco, como a chave de criptografia (`:23`).
- A criptografia deve estar em produção, com os dados existentes já convertidos, antes da unificação; a DPO não recomendou fazer as duas coisas ao mesmo tempo nem "criptografar depois" (`:26`).

## Opções consideradas

1. **Criptografia de campo feita pela aplicação (CPF e notas clínicas), com um hash com chave do CPF numa coluna própria para a busca.**
2. **Apenas a criptografia em repouso do banco gerenciado na AWS.** Descartada: a DPO diz que ela é boa e "deve continuar", mas protege contra outro risco (levarem o disco ou um backup) e não protege contra acesso pela aplicação nem contra consultas que tragam dados em texto claro (`contexto/emails/2022-05-03-dpo-criptografia.md:20`).

Para a busca por CPF, a DPO descreve só o hash com chave; a busca direta no CPF criptografado é inviável pela razão acima (`:23`). Nenhuma fonte registra outras alternativas.

## Decisão

Opção escolhida: **criptografia de campo para `cpf` e `notas_clinicas`, mais um hash com chave do CPF para a busca**, como condição prévia da unificação. Registro da decisão, em 2022-05-04: `contexto/emails/2022-05-03-dpo-criptografia.md:52`; o encaminhamento à equipe a resume como "CPF e notas clínicas criptografados campo a campo + hash do CPF para busca, e só depois disso a gente mexe na estrutura do banco" (`:65`).

O que a decisão trouxe ao código:

- Criptografia de campo com o recurso `encrypted` do Laravel em `cpf` (`app/Models/Paciente.php:36`) e `notas_clinicas` (`app/Models/Agendamento.php:52`); a coluna `cpf` passou de `varchar(14)` para `text` (`1be1d22`, 2022-05-10; `database/migrations/2022_05_10_142000_altera_cpf_para_text_em_pacientes.php:10`).
- Coluna `cpf_hash` com HMAC-SHA256 dos dígitos do CPF e chave própria `CPF_HASH_KEY`, independente da `APP_KEY`, usada na busca e na verificação de CPF duplicado (`98ff77d`, 2022-05-12; `app/Criptografia/HashCpf.php`; `config/app.php:133`; `database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php:12`; `app/Http/Controllers/PacienteController.php:55`, `:71`).
- Comando `pacientes:criptografar` para converter os dados existentes e preencher o hash (`1896d92`, 2022-05-17; `app/Console/Commands/CriptografarDadosPacientes.php`).
- Testes da criptografia e da busca por CPF (`0b019de`, 2022-05-24).

A ata de 2022-05-20 registra a criptografia como condição para a unificação: "A unificação só começa depois que estiver em produção a criptografia de campos pedida pela DPO", e informa que os casts e o `cpf_hash` "já estão em produção desde 17/05" (`contexto/atas/2022-05-20-reuniao-tenancy.md:64-72`).

## Consequências

### Positivas

- Quem lê a tabela diretamente vê só texto cifrado; o teste de criptografia confere que o valor bruto no banco não é o texto claro (`tests/Feature/CriptografiaTest.php:23-25`).
- A busca por CPF continua funcionando por igualdade exata, pelo hash (`app/Http/Controllers/PacienteController.php:71`). Escrever o CPF com ou sem pontuação gera o mesmo hash (`tests/Unit/HashCpfTest.php:13`).
- A chave do hash é separada da chave de criptografia, como a DPO pediu; trocar a chave muda o hash (`tests/Unit/HashCpfTest.php:19-23`).
- A sequência pedida foi cumprida: os commits da unificação do banco vêm depois (`396964c`, 2022-06-07).

### Negativas

- `cpf` e `notas_clinicas` não podem ser filtrados, ordenados nem indexados no banco; a coluna `cpf` teve de virar `text`.
- Qualquer leitura fora do Eloquent (SQL cru, `DB::table`) recebe texto cifrado, e a ata exige revisão desses usos (`contexto/atas/2022-05-20-reuniao-tenancy.md:59`). Atualizações que não passam pelo Eloquent deixam o `cpf_hash` desatualizado; o teste simula isso (`tests/Feature/CriptografiaTest.php:34`).

**Needs Input:** a ata deixou como ação pendente da Juliana Prado, até 2022-05-27, confirmar a conversão dos dados em todos os schemas (`contexto/atas/2022-05-20-reuniao-tenancy.md:72`, `:78`). Nenhuma fonte registra a conclusão.

A ata fixou a técnica: o cast `encrypted` do Laravel em `cpf` e `notas_clinicas` (que cifra com a chave da aplicação, `config/app.php:131`) e o `cpf_hash` com HMAC-SHA256 e chave própria (`contexto/atas/2022-05-20-reuniao-tenancy.md:68-69`). **Needs Input:** se outras técnicas (criptografia no banco, serviço de chaves) foram consideradas; as fontes não registram.

**Needs Input:** onde a `CPF_HASH_KEY` e a `APP_KEY` ficam em produção e se há política de rotação. O repositório só traz uma chave fixa de desenvolvimento (`.env.example:42-43`).

**Needs Input:** por que só CPF e notas clínicas foram incluídos. As fontes não citam outros campos pessoais (telefone, e-mail, data de nascimento).

## Evidências

- **Commits:** `1be1d22` (2022-05-10, criptografia de CPF e notas clínicas), `98ff77d` (2022-05-12, busca por CPF com hash), `1896d92` (2022-05-17, comando de conversão), `0b019de` (2022-05-24, testes).
- **Arquivos:** `app/Models/Paciente.php`, `app/Models/Agendamento.php`, `app/Criptografia/HashCpf.php`, `app/Console/Commands/CriptografarDadosPacientes.php`, `config/app.php`.
- **Rastros:** `contexto/emails/2022-05-03-dpo-criptografia.md:14-26`, `:52`, `:65` (pedido da DPO, aceite e encaminhamento); `contexto/atas/2022-05-20-reuniao-tenancy.md:59`, `:64-72`, `:78` (condição para a unificação); `docs/ARQUITETURA.md:28` (isolamento por schema anterior).
- Em 2023, uma busca de pacientes com Scout/Meilisearch foi testada e revertida (`a08461f`, 2023-05-16; `c99efbb`, 2023-06-06). Ela não indexava o CPF e não tem relação com esta decisão; o motivo do revert está em `contexto/slack/geral.md:76-79`.
