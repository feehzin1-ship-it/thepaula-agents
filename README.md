# thepaula-agents

**Seis agentes para o Claude Code que constroem, revisam e vigiam um sistema em produção. Nenhum publica sozinho.**

![Os seis agentes e o caminho entre eles](docs/agentes.jpg)

Estes agentes nasceram na construção de um sistema financeiro de verdade, com banco de dados, robôs de automação, API externa com cota e dado pessoal. Cada um tem um papel só. A regra que amarra todos: depois das revisões, quem publica é uma pessoa.

Aqui eles estão em versão genérica, sem nome de empresa, sem segredo e sem caminho de máquina. Cada arquivo traz uma tabela **"Adapte ao seu projeto"** com o que você precisa preencher.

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

## Os agentes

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

## E o planejamento?

Estes agentes cuidam de construir, revisar e operar. Para a etapa de planejamento (pesquisa, requisitos, arquitetura e histórias) eu uso o [BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD), um projeto open source da BMad Code, LLC. Ele não faz parte deste repositório: instale pela origem.

## Licença

[MIT](LICENSE). Use, adapte e compartilhe.

---

## English

Six subagents for [Claude Code](https://code.claude.com/docs/en/sub-agents) that build, review and watch a production system. None of them ships on its own: after the reviews, a person decides to publish.

- **implementador** builds one slice at a time in its own git worktree, with tests.
- **integrador** merges parallel branches, keeps both sides of a conflict and renumbers colliding migrations.
- **revisor-de-producao** is an adversarial, read-only reviewer that returns a ship / no-ship verdict.
- **guarda-da-cota** audits every call to a rate-limited external API.
- **lgpd** hunts personal data where it must not live (audit trail, logs, URLs, external AI).
- **vigia-do-robo** turns a production robot error into cause, fix and regression test.

The agent files are written in Brazilian Portuguese. Copy `agents/*.md` into `~/.claude/agents/` and fill in the "Adapte ao seu projeto" table in each one.
