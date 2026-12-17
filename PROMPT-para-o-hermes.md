# Prompt para adaptar o escritório (Hermes Agent, Claude Code ou outro agente)

Cole o texto abaixo no chat do agente. Troque o que está entre [colchetes].

---

Na pasta [CAMINHO DA PASTA] tem um escritório virtual 3D em HTML (`index.html`).
Leia primeiro `GUIA.md` e depois `index.html`.

Quero uma CÓPIA adaptada para [NOME DO AGENTE / MARCA], salva como `[NOME DO ARQUIVO].html`.
Não altere o original.

Agentes (cada um numa mesa, com cor e ícone Material Symbols, sem emoji):
[para cada agente:
 - Nome — o que faz
 - Pode: ...
 - Não pode: ...
 - Onde roda: ...]

Ciclo animado que se repete, uma etapa por vez:
[1. ...
 2. ...
 3. ...]

Texto da base de conhecimento (aparece no painel da Memória): [cole aqui ou apague esta linha]

Regras:
- Mexa nos dados do topo (AGENTS, STEPS, FIELDS, LEADS), nas estações (CENTER, anchorOf, buildDesk/addPerson)
  e no roteiro `ciclo(n)`. Mantenha o resto da estrutura (fly, walk, bubble, sleep no relógio simT).
- Dados fictícios. A tela deve dizer que é simulação e que nada é enviado.
- PT-BR, linguagem simples.
- Teste no navegador antes de entregar: rode o ciclo inteiro (window.__office.step do 0 ao último),
  capture telas das etapas principais e confirme zero erros de JavaScript.
  Me diga o que testou e o que não conseguiu testar.
