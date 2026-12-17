# Escritório Virtual 3D para agentes de IA

Um escritório em miniatura, em 3D, que mostra o seu time de agentes de IA trabalhando:
cada agente numa mesa, os dados voando entre elas, o lead respondendo no WhatsApp e a
reunião sendo marcada no CRM. Serve para explicar ao cliente, ao sócio ou ao time o que
os agentes fazem sozinhos, sem mostrar uma linha de código.

![Escritório virtual 3D](preview.png)

**[Abrir a demonstração](https://estrategistaemgrowth-hub.github.io/escritorio-virtual-3d-agentes/)**

- Um arquivo HTML só, sem build e sem servidor (three.js pelo CDN)
- Clique numa mesa para ver o que o agente faz, o que pode, o que não pode e onde roda
- Tour automático da câmera, pausa, velocidade 1x/2x/3x
- Dados fictícios, com aviso na tela de que é simulação. O arquivo não chama nenhuma API

## Como adaptar para os seus agentes

**Com um agente de IA** (Hermes Agent, Claude Code, Codex):
1. Clone o repositório.
2. Abra [`PROMPT-para-o-hermes.md`](PROMPT-para-o-hermes.md), troque os trechos entre
   colchetes (seus agentes e o ciclo) e cole no chat.
3. O agente faz uma cópia adaptada e testa no navegador.

**Na mão:** os dados ficam no topo do script (`AGENTS`, `STEPS`, `LEADS`) e a história
fica em `ciclo(n)`. O [`GUIA.md`](GUIA.md) mostra onde mexer em cada caso.

## Skill para o Hermes Agent

A pasta [`skill/office-3d-animation`](skill/office-3d-animation) guarda o método para o
agente reaproveitar. Para instalar, copie a pasta para:
- Windows: `%LOCALAPPDATA%\hermes\skills\creative\office-3d-animation`
- Linux e Mac: `~/.hermes/skills/creative/office-3d-animation`

No Claude Code, copie para `~/.claude/skills/office-3d-animation`.

## Créditos

Visual inspirado no [DeskRPG](https://github.com/dandacompany/deskrpg) e no Hermes3D.
Feito com [three.js](https://threejs.org/).

## Autor

**Robson Fernandes**, estrategista em growth marketing e agentes de IA. Eu monto
escritórios de agentes de verdade (SDR, atendimento, cobrança) para empresas, e este
arquivo nasceu para mostrar um deles funcionando.

Estruturação comercial e orquestração de IA:
**[estrategistaemgrowth.com](https://estrategistaemgrowth.com/)**

- LinkedIn: [linkedin.com/in/estrategistaemgrowth](https://www.linkedin.com/in/estrategistaemgrowth)
- Instagram: [@estrategistaemgrowth](https://www.instagram.com/estrategistaemgrowth/)

## Licença

[MIT](LICENSE)
