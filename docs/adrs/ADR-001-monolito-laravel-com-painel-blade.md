# ADR-001: Monólito PHP/Laravel com o painel renderizado no servidor em Blade

- **Status:** Accepted
- **Data:** 2019-04-01
- **Relações:** nenhuma.

## Contexto e problema

O Horalis nasceu como um MVP para três clínicas parceiras: agenda por profissional, cadastro de pacientes, marcação, remarcação e cancelamento pela recepção, lembrete por e-mail e um relatório mensal simples. O prazo era de três meses, com as clínicas em produção no começo de julho, e a ata o chama de "inegociável" porque a primeira mensalidade das parceiras começava a contar em julho (`contexto/atas/2019-04-02-kickoff-tecnico.md:20-28`).

Era preciso escolher a stack e a forma de construir o sistema. O time era Rafael Lima (CTO) e Juliana Prado (desenvolvedora), e o app para o paciente ficou fora do MVP (`contexto/atas/2019-04-02-kickoff-tecnico.md:30`, `:34-40`).

O projeto foi criado a partir do esqueleto padrão do Laravel 5.8, que traz `package.json`, `webpack.mix.js`, `resources/js` e um componente Vue de exemplo (`c5c258b`, 2019-04-01, "projeto inicial (laravel 5.8)"). No mesmo dia, seis horas e meia depois, esse front-end foi removido (`92b00f0`, 2019-04-01 16:40, "remove frontend do skeleton, vamos de blade puro"). A ata do kickoff, de 2019-04-02, registra a decisão no dia seguinte ao commit.

## Fatores de decisão

- O time domina PHP e Laravel e já entregou projetos assim (`contexto/atas/2019-04-02-kickoff-tecnico.md:38`).
- Com três meses de prazo, não havia espaço para aprender uma stack nova (`contexto/atas/2019-04-02-kickoff-tecnico.md:39`).
- Não havia espaço para manter dois projetos, uma API e um front-end (`contexto/atas/2019-04-02-kickoff-tecnico.md:39`).
- As telas do MVP são formulários e listagens, sem necessidade de interface muito dinâmica (`contexto/atas/2019-04-02-kickoff-tecnico.md:40`).

## Opções consideradas

1. **Monólito PHP com Laravel, telas renderizadas no servidor em Blade, sem front-end separado.**
2. **Back-end em Node com uma SPA (Single Page Application) em React.** Descartada "porque ninguém do time tem experiência real com essa combinação e o prazo do MVP não comporta a curva de aprendizado" (`contexto/atas/2019-04-02-kickoff-tecnico.md:42-43`).

**Needs Input:** as fontes não registram se outra forma de usar JavaScript junto do Blade foi avaliada. O esqueleto trazia Vue, e a única explicação para a remoção é a mensagem do commit `92b00f0`. Falta saber se o Vue chegou a ser avaliado e por que foi descartado.

## Decisão

Opção escolhida: **monólito PHP com Laravel e telas renderizadas no servidor em Blade, sem front-end separado**. A ata registra: "Decidido: um monólito em PHP com Laravel, com as telas renderizadas no servidor em Blade. Sem front-end separado" (`contexto/atas/2019-04-02-kickoff-tecnico.md:34`).

A data da ADR é a do commit que efetivou a decisão, `92b00f0` (2019-04-01), que apagou 9 arquivos e 172 linhas do front-end do esqueleto (`package.json`, `webpack.mix.js`, `resources/js/*`, `resources/sass/*`, `public/js/app.js`). A ata de 2019-04-02 a ratificou.

O que a decisão trouxe ao código:

- Um layout Blade único e um CSS escrito à mão (`5a498bb`, 2019-04-04, "layout base do painel"): `resources/views/layouts/painel.blade.php:7` carrega apenas `public/css/painel.css`.
- Cada tela é uma view Blade (agenda, agendamentos, pacientes, profissionais, lista de espera e login) servida por controllers do próprio monólito.
- O `docs/ARQUITETURA.md:11` (`fd9a487`, 2019-06-14) repete a regra: "Não existe front-end separado nem build de JavaScript". O único JavaScript do painel é um atributo inline que pede confirmação antes de cancelar (`resources/views/agenda/index.blade.php:58`, `21df2bb`, 2019-10-02).

## Consequências

### Positivas

- O repositório não tem etapa de build de front-end: hoje não existem `package.json`, `webpack.mix.js` nem `resources/js`.
- O painel permaneceu em Blade por mais de seis anos. O último commit de layout é `034da54` (2025-08-12, "style: ajustes de layout no painel").
- Quando o app do paciente surgiu, em 2021, a API foi acrescentada no mesmo monólito e o painel continuou em Blade: "tudo blade. a api mora no mesmo monolito, em routes/api.php" (`contexto/slack/arquitetura.md:82`).

### Negativas

- A ata deixou a revisão em aberto: "Rafael comentou que pode fazer sentido rever no futuro se houver app ou front mais rico, mas não agora" (`contexto/atas/2019-04-02-kickoff-tecnico.md:43`).

**Needs Input:** a condição de revisão da ata ("se houver app ou front mais rico") foi reavaliada quando o app do paciente chegou, em 2021? As fontes só mostram que a API foi criada ao lado do painel (`contexto/slack/arquitetura.md:80-93`) e não registram nenhuma reavaliação do painel.

## Evidências

- **Commits:** `c5c258b` (2019-04-01, esqueleto Laravel 5.8 com front-end), `92b00f0` (2019-04-01, remoção do front-end do esqueleto), `5a498bb` (2019-04-04, layout base do painel), `fd9a487` (2019-06-14, documentação da arquitetura), `21df2bb` (2019-10-02, único JavaScript inline), `034da54` (2025-08-12, último ajuste de layout).
- **Arquivos:** `resources/views/layouts/painel.blade.php`, `public/css/painel.css`, `resources/views/agenda/index.blade.php`, `routes/web.php`, `docs/ARQUITETURA.md`.
- **Rastros:** `contexto/atas/2019-04-02-kickoff-tecnico.md:20-43` (prazo, decisão, motivos e alternativa descartada) e `:80` (Juliana: rascunho das telas de agenda em Blade até 10/04); `contexto/slack/arquitetura.md:80-82` (painel continua em Blade em 2021-02-17); `docs/ARQUITETURA.md:11`.
