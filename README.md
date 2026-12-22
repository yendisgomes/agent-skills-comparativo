# Comparativo de skills para agentes de código

### GitPages
https://yendisgomes.github.io/agent-skills-comparativo/

## Objetivo

Skills, playbooks e workflows para agentes de código costumam ser explicados em textos longos, cada um com seu próprio vocabulário. Esta página coloca três abordagens conhecidas lado a lado, na mesma tarefa, para responder a três perguntas:

- Quem conduz cada etapa: você, o agente ou subagentes?
- O que cada etapa chama de fato: skill, playbook, subagente, script ou modelo?
- Qual abordagem combina com o seu jeito de trabalhar?

## O que é comparado

| Abordagem | Autoria | Ideia central |
|---|---|---|
| [Skills](https://github.com/mattpocock/skills) | Matt Pocock | Caixa de ferramentas: skills pequenas que você combina |
| [pstack](https://github.com/cursor/plugins/tree/main/pstack) | Lauren Tan (@poteto) | Um comando, `/poteto-mode`, que escolhe o playbook certo |
| [Superpowers](https://github.com/obra/superpowers) | Jesse Vincent (@obra) e Prime Radiant | Linha de montagem: as skills disparam sozinhas, em ordem |

## O que há na página

- **[Comparar](https://yendisgomes.github.io/agent-skills-comparativo/#comparar):** avance etapa por etapa em quatro situações (funcionalidade grande, bug difícil, ajuste pequeno e rodar a noite toda). Traz também perguntas respondidas pelos três, um quiz e os comandos de instalação no Claude Code.
- **[O que cada etapa chama](https://yendisgomes.github.io/agent-skills-comparativo/#chamadas):** a árvore de chamadas de cada etapa, com filtro por tipo e nomes de modelo no Cursor ou no Claude Code.

## Como rodar

Tudo está em um único arquivo, sem build nem dependências para instalar. Baixe o `index.html` e abra no navegador. As fontes vêm do Google Fonts; sem internet, a página usa as do sistema.

## De onde vêm as informações

O conteúdo foi resumido dos próprios repositórios em 22 de dezembro de 2026, nestas versões: skills de Matt Pocock 1.3.2, pstack 0.15.51 e Superpowers 7.1.0. Os três mudam com frequência, então confira a fonte antes de decidir algo importante.

A pontuação do quiz e a cor que indica quem conduz cada etapa são interpretações, não dados dos autores. Este projeto é independente e não tem vínculo com eles.
