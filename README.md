# thepaula-agents

**Agentes para o Claude Code que planejam, constroem, revisam e vigiam um sistema em produção. Nenhum publica sozinho.**

![Os 35 agentes e fluxos, da ideia à produção](docs/time-completo.jpg)

Estes agentes nasceram na construção de um sistema financeiro de verdade, com banco de dados, robôs de automação, API externa com cota e dado pessoal. Cada um tem um papel só. A regra que amarra todos: depois das revisões, quem publica é uma pessoa.

## Os 35, num lugar só

| Frente | Agentes | Onde |
|---|---|---|
| Papéis | Analista, Produto, Arquiteto, UX, Dev | [`skills/`](skills/) |
| Descobrir | Brainstorming, Forjar ideia, Pesquisa, Elicitação, Brief, PRFAQ | [`skills/`](skills/) |
| Planejar | PRD, UX, Arquitetura, Spec | [`skills/`](skills/) |
| Fatiar | Épicos e histórias, Sprint | [`skills/`](skills/) |
| Construir | Build, Build automático, Testes e2e, Contexto | [`skills/`](skills/) |
| Revisar | Code review, Review, Walkthrough, Retrospectiva, Correção de rumo | [`skills/`](skills/) |
| Apoio | Party mode, Help, Customize | [`skills/`](skills/) |
| Produção | Implementador, Integrador, Revisor, Guarda da cota, LGPD, Vigia do robô | [`agents/`](agents/) |

São 29 na pasta `skills/` e 6 na pasta `agents/`: os formatos são diferentes no Claude Code (skill e subagente), por isso ficam separados.

Este repositório tem duas partes:

- **[`agents/`](agents/)**: seis agentes de produção que eu escrevi. Estão em versão genérica, sem nome de empresa, sem segredo e sem caminho de máquina. Cada arquivo traz uma tabela **"Adapte ao seu projeto"** com o que você precisa preencher.
- **[`skills/`](skills/)**: 29 skills de planejamento e construção. São a minha versão customizada do [BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD), projeto de código aberto da BMad Code, LLC.

## O fluxo

```mermaid
flowchart LR
    P([Pedido]) --> I["Implementador<br/>constrói em cópia isolada"]
    I --> J["Integrador<br/>junta as frentes"]
    J --> R["Revisor de produção"]
    J --> G["Guarda da cota"]
    J --> L["LGPD"]
    R --> H{"Uma pessoa<br/>publica"}
    G --> H
    L --> H
    H --> PR[("Produção")]
    PR --> V["Vigia do robô<br/>erro, causa, correção, teste"]
    V -.-> I
```

## Os seis agentes de produção

![Os seis agentes de produção](docs/agentes.jpg)

| Agente | O que faz | Escreve código? | Quando chamar |
|---|---|---|---|
| [implementador](agents/implementador.md) | Constrói uma parte nova por vez, numa worktree própria, com testes. | Sim, só na própria branch | Para cada frente nova |
| [integrador](agents/integrador.md) | Junta as frentes paralelas numa branch só, resolve conflitos e renumera migrações que colidiram. | Sim, só na branch de integração | Quando duas ou mais frentes terminaram |
| [revisor-de-producao](agents/revisor-de-producao.md) | Revisa como adversário. Procura o que derruba o sistema, perde dado ou vaza. Devolve um veredito. | Não, só lê | Antes de toda publicação |
| [guarda-da-cota](agents/guarda-da-cota.md) | Conta cada chamada a uma API externa com limite e aponta o que estoura ou lê sem necessidade. | Não, só lê | Antes de publicar algo que toca a integração |
| [lgpd](agents/lgpd.md) | Caça dado pessoal onde ele não pode ficar: trilha, log, URL, IA externa. | Não, só lê | Antes de publicar algo que grava dado novo ou chama IA |
| [vigia-do-robo](agents/vigia-do-robo.md) | Lê os erros de um robô em produção, acha a causa, corrige com teste de regressão e guarda o caso. | Sim, com teste que falha se o erro voltar | Quando o robô devolve erro |

## Instalação

Os agentes são arquivos Markdown no formato de subagentes do [Claude Code](https://code.claude.com/docs/en/sub-agents).

```bash
git clone https://github.com/feehzin1-ship-it/thepaula-agents.git

# para todos os seus projetos
mkdir -p ~/.claude/agents
cp thepaula-agents/agents/*.md ~/.claude/agents/

# ou só para um projeto
mkdir -p <seu-projeto>/.claude/agents
cp thepaula-agents/agents/*.md <seu-projeto>/.claude/agents/
```

Depois abra cada arquivo e preencha a tabela "Adapte ao seu projeto".

## Como usar

No Claude Code, peça pelo nome do agente:

```text
Use o implementador para criar a tela de conciliação a partir da branch main.

Use o integrador para juntar as branches tela-conciliacao e robo-conferencia.

Rode o revisor-de-producao em git diff main...integracao.

Rode o guarda-da-cota e o lgpd no mesmo diff, em paralelo.

Use o vigia-do-robo: o robô devolveu este erro: <cole o erro>.
```

Os três que só leem podem rodar ao mesmo tempo. O veredito do revisor vem na primeira linha: `PODE PUBLICAR`, `PODE PUBLICAR COM RESSALVAS` ou `NÃO PUBLICAR`.

## Regras que valem para todos

1. **Ninguém publica sozinho.** Nenhum agente dá `git push`. Publicar é decisão de uma pessoa, depois dos avais.
2. **Segredo não se abre.** Nenhum agente lê `.env` nem arquivo de credencial.
3. **Sistema real não entra em teste.** ERP, banco e IA paga são sempre simulados.
4. **Afirmação tem endereço.** Todo achado vem com `arquivo:linha` e um cenário concreto de falha.
5. **Dado pessoal fica onde precisa.** Nunca em trilha, log, URL, nome de arquivo ou IA externa.
6. **Uma frente, uma cópia.** Cada frente trabalha na própria worktree e não toca na dos outros.

## Por que agentes separados

- **Quem revisa não escreveu.** O revisor começa sem o contexto de quem construiu, então não herda as suposições dele.
- **Quem audita só lê.** Os três revisores não têm ferramenta de edição. Eles não conseguem "consertar e seguir".
- **Cada um cabe na cabeça.** Um papel por agente deixa as instruções curtas e o resultado previsível.

Na prática, o revisor barra de verdade. É comum uma mudança voltar uma ou duas vezes antes de receber o `PODE PUBLICAR`.

## O método: 29 skills, da ideia à revisão

A pasta [`skills/`](skills/) traz a versão do [BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD) que eu uso no dia a dia, renomeada com o prefixo `agentes-felipe-depaula-`. O método é da BMad Code, LLC, e a licença original (MIT) está em [LICENSE-BMAD](LICENSE-BMAD). Para a versão mais nova, use a origem.

| Etapa | Skill | O que faz |
|---|---|---|
| Papéis | `agent-analyst` | Analista: pesquisa de mercado, concorrência e requisitos |
| | `agent-pm` | Produto: cria o PRD e descobre requisitos |
| | `agent-architect` | Arquiteto: desenho técnico do sistema |
| | `agent-ux-designer` | UX: experiência e interface |
| | `agent-dev` | Dev: implementa histórias e mudanças de código |
| Descobrir | `brainstorming` | Sessão de ideias com técnicas de criatividade |
| | `forge-idea` | Testa uma ideia crua com personas que procuram os pontos fracos |
| | `deep-recon` | Pesquisa para apoiar uma decisão: mercado, domínio, técnica, concorrência |
| | `advanced-elicitation` | Faz a IA reconsiderar a própria resposta: socrático, pre-mortem, red team |
| | `product-brief` | Cria, atualiza ou valida o brief do produto |
| | `prfaq` | Working Backwards: o anúncio escrito antes de o produto existir |
| Planejar | `prd` | Cria, atualiza ou valida o PRD |
| | `ux` | Registra a visão de UX: aparência e comportamento |
| | `architecture` | Registra as decisões que mantêm as partes do sistema coerentes |
| | `spec` | Condensa qualquer entrada numa especificação curta |
| Fatiar | `create-epics-and-stories` | Quebra os requisitos em épicos e histórias |
| | `sprint-planning` | Confere se o plano está completo e gera o status da sprint |
| Construir | `build` | Transforma o trabalho em código funcionando, revisado e verificado |
| | `build-auto` | Uma iteração de um ciclo de desenvolvimento sem supervisão |
| | `qa-generate-e2e-tests` | Gera testes automatizados de API e de ponta a ponta |
| | `project-context` | Prepara as instruções do repositório para os agentes |
| Revisar | `code-review` | Revisão com vários revisores independentes em paralelo |
| | `review` | Lentes de revisão: crítica adversarial, casos de borda, lacunas |
| | `walkthrough` | Conduz a pessoa pela revisão de uma mudança |
| | `retrospective` | Revê um épico concluído, com evidências |
| | `correct-course` | Avalia o impacto de uma mudança no meio da sprint |
| Apoio | `party-mode` | Mesa-redonda entre os agentes |
| | `help` | Diz onde você está e qual é a próxima skill |
| | `customize` | Cria e atualiza as customizações das skills |

Para instalar as skills:

```bash
mkdir -p ~/.claude/skills
cp -r thepaula-agents/skills/* ~/.claude/skills/
```

Várias skills chamam scripts da pasta `_bmad` do projeto. Para ter essa base, instale o BMad pela origem (`npx skills add bmad-code-org/BMAD-METHOD --skill bmad`) e rode a configuração dele.

## Licença

- Os agentes de [`agents/`](agents/) e este README: [MIT](LICENSE).
- As skills de [`skills/`](skills/) derivam do BMAD-METHOD, Copyright (c) 2025 BMad Code, LLC, também sob licença MIT: [LICENSE-BMAD](LICENSE-BMAD). BMad™ e BMad Method™ são marcas da BMad Code, LLC; este repositório não é afiliado nem endossado por ela.

---

## English

Agents and skills for [Claude Code](https://code.claude.com/docs/en/sub-agents). The six subagents in `agents/` build, review and watch a production system. None of them ships on its own: after the reviews, a person decides to publish.

- **implementador** builds one slice at a time in its own git worktree, with tests.
- **integrador** merges parallel branches, keeps both sides of a conflict and renumbers colliding migrations.
- **revisor-de-producao** is an adversarial, read-only reviewer that returns a ship / no-ship verdict.
- **guarda-da-cota** audits every call to a rate-limited external API.
- **lgpd** hunts personal data where it must not live (audit trail, logs, URLs, external AI).
- **vigia-do-robo** turns a production robot error into cause, fix and regression test.

The `skills/` folder holds my customized copy of the [BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD) skills (planning, building and review workflows), Copyright (c) 2025 BMad Code, LLC, MIT licensed (see `LICENSE-BMAD`). This repository is not affiliated with or endorsed by BMad Code.

The agent files are written in Brazilian Portuguese. Copy `agents/*.md` into `~/.claude/agents/` and fill in the "Adapte ao seu projeto" table in each one.
