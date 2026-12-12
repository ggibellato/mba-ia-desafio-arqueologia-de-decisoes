# Horalis: as decisões reconstruídas

Este repositório é um fork da Horalis, um SaaS (software como serviço) de agendamento para clínicas mantido de 2019 a 2025. Sobre o código e o histórico originais, intactos, entraram as decisões arquiteturais reconstruídas como ADRs (registros de decisão de arquitetura), o HLD (documento de design de alto nível) do sistema de hoje e os diagramas C4 dos níveis 1 a 3. Este README conta como a IA foi conduzida nesse trabalho.

O enunciado original está no [README do repositório base](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/blob/683762ff17c93179b597bb06c703a80d82d82d06/README.md).

## Como navegar

| Parte | Onde | O que tem |
|---|---|---|
| Índice das decisões | [docs/adrs/README.md](docs/adrs/README.md) | Linha do tempo das 14 ADRs, grafo das relações em Mermaid, 17 candidatos descartados pela regra dos 3 Es e uma ordem de leitura |
| ADRs | [docs/adrs/](docs/adrs/) | `ADR-001` a `ADR-014` em MADR (Markdown Architectural Decision Records), de 2019 a 2023, cada uma com evidências (commit, arquivo, rastro) e Needs Input onde as fontes não respondem |
| HLD | [docs/HLD.md](docs/HLD.md) | O sistema como está no HEAD: containers, componentes, fluxos, dados, segurança, observabilidade, 14 riscos e o que mudou desde o documento de 2019 |
| C4 | [docs/c4/](docs/c4/) | `horalis-c1.puml` (contexto), `horalis-c2.puml` (containers) e `horalis-c3.puml` (componentes do `app`), em C4-PlantUML |

Ordem sugerida de leitura:

1. O [índice das ADRs](docs/adrs/README.md), para ver a linha do tempo e o grafo antes dos detalhes.
2. As ADRs na ordem que o índice sugere. A ADR-003 (um schema por clínica) e a ADR-013 (schema único com `tenant_id`) se leem juntas: a segunda substitui a primeira e registra a divergência entre as fontes sobre o motivo.
3. O [HLD](docs/HLD.md), que linka as ADRs vigentes em cada parte do sistema.
4. Os diagramas [C1](docs/c4/horalis-c1.puml), [C2](docs/c4/horalis-c2.puml) e [C3](docs/c4/horalis-c3.puml), que retratam o mesmo sistema do HLD. Para compilar: `java -jar plantuml.jar -checkonly "docs/c4/*.puml"`.

## Ferramentas de IA e o papel de cada uma

- **Claude Code**: a ferramenta principal. Leu código, histórico e rastros junto comigo, rodou `git`, `grep` e `docker compose`, escreveu os rascunhos e ajustou cada documento depois da conferência.
- **Subagentes do Claude Code sem o contexto da conversa**: usados três vezes como leitores "de fora". O primeiro resumiu só os rastros, antes de qualquer conclusão minha. O segundo, numa sessão separada, revisou se cada ADR merecia existir e se as relações estavam certas. O terceiro perguntou ao HLD "o que aqui não está no HEAD?".
- **Plugin `adrs-management`** (marketplace do curso):
  - `/adr-map` mapeou o legado em módulos;
  - `/adr-identify` levantou os candidatos a ADR, com nove agentes, um por módulo;
  - `/adr-generate` gerou os rascunhos das ADRs com o prompt ajustado mais abaixo;
  - `/adr-link` rodou só em modo relatório, para confrontar as relações declaradas com as evidências.
- **Plugin `diagrams-generator`**: o agente `c4-diagram-generator` gerou os rascunhos do C1, do C2 e do C3.
- **Ferramentas de conferência, sem IA**:
  - o `plantuml.jar` compilou os diagramas, com o mesmo `-checkonly` do enunciado;
  - o mermaid-cli renderizou o grafo do índice;
  - o Docker Compose subiu a Horalis uma vez, para confirmar o que o código dizia;
  - scripts locais em Python, fora do repositório, conferiram a cada passo se todo hash, caminho e `arquivo:linha` citado existe e se o formato das ADRs está certo.

## Como o trabalho foi organizado

A ordem real, que nem sempre foi a planejada:

1. **Subir a Horalis e ler o compose.** A primeira tabela foi a do que roda hoje: `nginx`, `app`, `worker`, `scheduler`, `postgres`, `redis` e `s3`, que é um mock do S3 da AWS. Tudo o que viesse depois seria confrontado com ela.
2. **Os rastros.** Comecei pelo `contexto/LEIA-ME.md`, depois li as atas, o e-mail, os dois canais do Slack, o `docs/ARQUITETURA.md` de 2019 e o postmortem. Em paralelo, a IA "de fora" fez o mesmo resumo. Comparar as duas leituras rendeu as lacunas que eu não tinha visto e os três primeiros erros da IA.
3. **O histórico do git.** Montei uma linha do tempo dos 163 commits, com cada mudança classificada como estrutural ou rotina. Depois fiz uma varredura nos diffs, nos READMEs antigos e nos comentários. O código quase nunca guarda o porquê, e a versão `dafd64b` do README foi a melhor fonte para o retrato de hoje.
4. **O mapa e os candidatos.** O `/adr-map` e o `/adr-identify` produziram 32 candidatos. Antes de rodar o segundo, li o agente e descobri que ele limitava o `git log` aos últimos dois anos; o prompt foi adaptado. Pela regra dos 3 Es, 14 viraram ADR, 17 foram descartados com justificativa e um foi incorporado a outra ADR.
5. **A linha do tempo das decisões.** Para cada ADR fixei o número, a data, o status e as relações antes de escrever qualquer texto. O critério da data é o dia em que a decisão foi fechada, segundo um commit ou rastro citado, com duas exceções justificadas nas próprias ADRs.
6. **Uma ADR molde, depois as outras treze.** A ADR-005, da fila no Redis, foi gerada duas vezes, uma em inglês e outra em português, e os desvios das duas viraram o prompt fixo das demais. Cada rascunho foi revisado frase a frase contra as fontes.
7. **A revisão independente das ADRs.** Uma sessão separada, sem contexto, trouxe seis relações novas, riscos que estavam nas ADRs e pertenciam ao HLD, e um Needs Input falso.
8. **As relações e o índice.** O `/adr-link` em modo relatório confirmou as 14 relações. O índice foi montado a partir dos metadados das ADRs, para que a tabela e o Mermaid não divirjam delas.
9. **O HLD.** Foi escrito a partir do código do HEAD e revisado por uma IA sem contexto, que pegou trechos descrevendo a decisão em vez do código.
10. **O C4.** C1 e C2 vieram do HLD junto com o `docker-compose.yml`, usados no lugar do FDD que o gerador espera. Depois veio o C3, e o código foi conferido relação a relação.
11. **Este README**, a partir do diário de prompts e erros mantido durante o trabalho.

## Prompts

Os três que mais influenciaram o resultado. Nos blocos, `<repo>` é a raiz do clone e `<notas pessoais>` substitui os nomes dos arquivos de anotação local, que não fazem parte do repositório.

### Candidatos a ADR com o histórico inteiro (`/adr-identify`, adaptado)

O agente do plugin limita o `git log` a `--since="2 years ago"`, o que deixaria de fora quase todo o histórico da Horalis, que vai de 2019 a 2025. O prompt padrão do comando foi estendido assim, um agente por módulo:

```text
Identify potential ADRs for the <MÓDULO> module with --output-dir=<repo>/docs/adrs

Additional instructions:
- Use the FULL git history (2019-04 to 2025-11). Do NOT use --since or any date limit: most
  decisions in this repository are older than 2 years.
- Also read the context files in contexto/, docs/ARQUITETURA.md and docs/postmortems/ (they hold
  the reasons behind decisions).
- Every claim about code must cite file:line; every date must come from a git commit (hash) or a
  context file you cite. If the reason or alternatives are not in the sources, say so explicitly
  instead of inferring.
- Only write files under docs/adrs/potential-adrs/. Do not modify any other file. Ignore
  <notas pessoais>, scripts/ and .testes/ at the project root.
```

### Gerador de ADR preso ao formato do desafio (`/adr-generate`, adaptado)

Este prompt nasceu dos dois rascunhos da ADR molde. Em inglês, o gerador fugia do formato. Em português, ele traduzia os status e a marcação Needs Input e trocava o formato da data. Além disso, ele leu as anotações locais e copiou delas uma relação que não existe.

```text
Generate formal ADR from <potential-adr.md> with --language=pt-BR and --context-dir=<repo>/contexto
and --output-dir=<repo>/docs/adrs

O formato do desafio prevalece sobre as regras do seu roteiro:
- Arquivo: <nome exato da tabela de decisões>; número e data já decididos: ADR-NNN, AAAA-MM-DD.
- Metadados em lista: "- **Status:** X" (Accepted, Proposed, Rejected, Deprecated ou Superseded,
  SEMPRE em inglês), "- **Data:** AAAA-MM-DD" (nunca DD-MM-AAAA), "- **Relações:** <termo> [ADR-NNN](arquivo)"
  usando só supersedes, superseded by, amends, amended by, depends on, relates to — e só as relações da
  lista que eu passar; não invente outras.
- Seções em português: Contexto e problema; Fatores de decisão; Opções consideradas; Decisão;
  Consequências com "### Positivas" e "### Negativas"; Evidências.
- Evidências: commits (hash curto em crase), caminhos de arquivo completos a partir da raiz, em crase,
  e rastros como `contexto/...:linha`. A data da ADR precisa ser a de um commit ou rastro citado.
- Toda frase de motivo, alternativa ou consequência aponta a fonte. O que as fontes não respondem vira
  "**Needs Input:** <o que falta saber>" — a marcação em inglês, sem tradução.
- Onde as fontes divergem sobre o motivo, uma seção "Divergência entre fontes" com as duas versões,
  a fonte adotada e por quê.
- Não leia <notas pessoais>.
- Escreva só em docs/adrs/generated/.
```

### C4 sem FDD: o HLD e o compose no lugar (`c4-diagram-generator`)

O gerador de C4 parte de um FDD (documento de design da funcionalidade), e este repositório não tem nenhum. A entrada escolhida foi o HLD, já conferido contra o código, junto com o `docker-compose.yml`, que impede inventar ou esquecer um container:

```text
Generate C4 diagrams for the Horalis system. There is no FDD; use these two files as the FDD substitute
(read ONLY these two files): docs/HLD.md and docker-compose.yml. Feature name: horalis. Generate ONLY
C1 and C2 plus the analysis .md. Language: Brazilian Portuguese. Portray the system AS IT IS TODAY; never
draw anything from the section "Evolução em relação ao documento de 2019". C2 must contain every compose
service as a container; `s3` is an S3 mock standing in for AWS S3 — say so. Every Rel in C2 has the
technology/protocol as third argument. Only people, external systems and relationships stated in the HLD;
teleconsultation is not an external system. If something is not stated, leave it out. In the report, list
every element and relationship with the HLD section that supports it.
```

O C3 usou o mesmo prompt, com o C2 pronto como entrada extra e a ordem de usar exatamente os dez componentes da tabela do HLD.

## Erros da IA

Foram catorze erros registrados ao longo do trabalho. Cinco estão detalhados abaixo (a primeira seção reúne dois casos do mesmo tipo), e os outros nove aparecem na tabela do fim.

### Afirmar que uma fonte não existe, quando ela existe (duas vezes)

- **O que a IA disse:**
  - No `/adr-identify`, sobre a volta da busca para o banco em 2023: "o motivo do revert não está em nenhuma fonte (… não há menção em Slack ou atas)".
  - No rascunho da ADR-005: o supervisor que mantinha o worker vivo em 2020 "não aparece em nenhum arquivo do repositório".
- **Evidência que denunciou:**
  - O motivo do revert está em `contexto/slack/geral.md:76-79`: "não compensou… é mais um serviço pra manter… pro volume atual a diferença foi pequena", e Rafael responde "pode reverter".
  - O `scripts/supervisor/horalis-worker.conf` entrou em `e4cf1d5`, que a própria ADR-005 citava, e saiu em `cad4e26`. O comando `git log --all -- '*supervisor*'` mostra os dois.
- **Correção:** o descarte do candidato da busca cita o Slack. A ADR-005 cita o arquivo e os dois commits, e o Needs Input passou a ser outro: como o worker é mantido vivo em produção desde a ida para a AWS. O segundo caso passou pela minha revisão e só foi pego pela revisão independente. A lição é que uma afirmação de ausência também se confere com um comando.

### Ler o nome dos cabeçalhos e concluir o comportamento (TrustProxies)

- **O que a IA disse:** no `/adr-map`, ela listou "`TrustProxies` com `X-Forwarded-*` e `AWS_ELB`" como evidência de que a aplicação roda bem atrás do balanceador.
- **Evidência que denunciou:** no HEAD, `app/Http/Middleware/TrustProxies.php:15` tem `protected $proxies;`, ou seja, nenhum proxy é confiado. O `'*'` entrou em `69b2887` (2021-05-11, "configuração para rodar atrás do load balancer") e saiu sem menção no upgrade para o Laravel 10, em `40d1dc9` (2023-07-11). Sem proxy confiado, os cabeçalhos listados não são usados.
- **Correção:** não virou ADR. Virou o primeiro risco do [HLD](docs/HLD.md), como uma possível regressão silenciosa num upgrade de framework.

### Descrever a decisão em vez do código (HLD)

- **O que a IA escreveu** no rascunho do HLD:
  - "token Sanctum por dispositivo", que é a decisão de 2021. O código cria um token novo a cada login (`app/Http/Controllers/Api/V1/AuthController.php:36`).
  - que as migrations rodam "na primeira subida", quando o `migrate` roda a cada subida (`docker/entrypoint.sh:4-15`).
  - que "uma limpeza do Redis derruba lembretes e logins", quando o cache usa outro banco lógico (`config/database.php:146`).
  - a produção descrita no presente, a partir de rastros de 2021 e 2022.
- **Evidência que denunciou:** uma revisão feita por uma IA sem contexto, com uma só pergunta: "o que neste HLD não está no HEAD?". Conferi cada resposta no código.
- **Correção:** todos os pontos foram corrigidos, e a produção passou a ser descrita "segundo os rastros de 2021 e 2022". A revisão também trouxe o que faltava, como o download de anexo direto do navegador ao S3 e o comando `pacientes:criptografar`. A lição é que o HLD tende a herdar o vocabulário das ADRs, mas o que foi decidido nem sempre é o que está no código.

### Linhas e nomes de arquivo inventados nos rascunhos das ADRs

- **O que a IA escreveu:**
  - Mesmo com o prompt exigindo `arquivo:linha`, a ADR-010 citava as linhas 85 a 90 de `app/Http/Controllers/AnexoController.php`. O arquivo tem 32 linhas, e o download está em `app/Http/Controllers/AnexoController.php:26-30`.
  - A ADR-007 linkava um `ADR-008-autenticacao-do-app-com-sanctum.md` que não existe.
  - A ADR-007 também afirmava que não havia documentação do contrato da API no repositório, mas o README na versão `dafd64b` lista as rotas da v1.
- **Evidência que denunciou:** os scripts de conferência ganharam uma checagem que compara cada `arquivo:N` com o tamanho do arquivo. O resto foi pego na leitura frase a frase. O próprio gerador tinha avisado que copiou os números dos arquivos do `/adr-identify` sem reconferir.
- **Correção:** tudo foi corrigido nas ADRs, e essa checagem passou a rodar em todo documento da entrega, este README incluído.

### Os demais

| Erro | Como foi pego | Correção |
|---|---|---|
| Inventou um motivo para o PostgreSQL ("o Rafael já deixou configurado") | A ata registra o parêntese como um fato, não como motivo | [ADR-002](docs/adrs/ADR-002-postgresql-como-banco-de-dados.md) com Needs Input |
| Inflou uma divergência sobre a LGPD (Lei Geral de Proteção de Dados Pessoais) | O `docs/ARQUITETURA.md` e a ata de 2019 dizem a mesma coisa | Não entrou como divergência |
| Tratou como implementada uma trava que no Slack só foi proposta | A fonte certa é o commit `8142e75`, não o Slack | A ADR cita o commit |
| Atribuiu ao postmortem uma menção ao mailhog | Um `grep` no postmortem não acha nada | Só o `docs/ARQUITETURA.md` cita o mailhog |
| Contou 28 migrations | `ls database/migrations` mostra 26 | Número corrigido |
| Inventou a relação entre a fila e a migração para a AWS, copiando as anotações locais | Naquele momento, nenhuma fonte citada ligava as duas decisões | O prompt passou a proibir a leitura das anotações e a relação saiu. Depois, a revisão independente achou a ligação real (o supervisor do worker sai em `cad4e26`, junto com a VPS), e o `relates to` voltou com essa evidência |
| Disse que a pasta não era um repositório git | O clone é completo, com 163 commits | Os hashes são conferidos por script |
| O C2 omitiu `worker → Sentry` | `app/Exceptions/Handler.php:27` é código comum ao worker | Relação incluída |
| O C3 omitiu quatro relações entre componentes | `use` e `alterarStatus` no código dos controllers | Relações incluídas |

O padrão que fica: com instruções frouxas, a IA inventa. Com instruções restritivas ("só o que está na fonte"), ela passa a omitir. Nos dois casos, quem pega o erro é a conferência contra o código e o histórico.
