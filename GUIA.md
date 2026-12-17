# Escritório virtual 3D: como o arquivo é montado e onde mexer

Um arquivo HTML só, sem build e sem servidor. Abre com dois cliques no navegador. Ele
precisa de internet para baixar o three.js e as fontes do CDN.

## De onde veio cada coisa

| Parte | Origem |
|---|---|
| Agentes e regras do exemplo | Um time de SDR genérico (triagem, redação, envio, atendimento, agenda, memória). Troque pelos seus |
| Visual (miniatura vista de cima, bonecos voxel, nomes flutuando) | Inspirado no [DeskRPG](https://github.com/dandacompany/deskrpg) e no Hermes3D |
| Ícones | Material Symbols, sem emoji |

Os leads são fictícios. O HTML não chama nenhuma API, não lê banco e não envia nada.

## Como o arquivo está montado

Tudo fica dentro de um `<script type="module">`, em 7 blocos, nesta ordem:

1. **Dados:** `AGENTS` (id, nome, ícone, cor, função, "faz", "pode", "não pode", "onde
   roda"), `STEPS` (as 8 etapas do ciclo), `FIELDS` (9 campos da base) e `LEADS` (nomes
   fictícios). **É aqui que se mexe para mudar o conteúdo.**
2. **Cena 3D:** three.js 0.170 via `importmap` do jsDelivr. Chão de madeira, paredes,
   vidros e árvores feitos só de caixas (`BoxGeometry`). Luz do sol com sombra suave.
3. **Estações:** cada mesa é um `THREE.Group` em `CENTER[id]`. `buildDesk()` cria mesa,
   cadeira e monitor. O monitor é um `<canvas>` 2D usado como textura e redesenhado
   quando algo muda (e-mail sendo digitado, agenda, chat, funil).
4. **Pessoas:** `makePerson()` monta um boneco de caixas com cabeça, braços e pernas em
   pivôs. Girar os pivôs anima o andar, a digitação e a cabeça. Acessórios: óculos,
   headset, boné, cabelo longo.
5. **Pacotes voando:** `fly(origem, destino, {kind, color, label})` move um objeto
   (envelope, cubo, bolha, chip) numa curva, com rastro e brilho na chegada. Retorna uma
   Promise, então o roteiro espera ele chegar.
6. **Roteiro:** `async function ciclo(n)` conta a história em sequência:
   - `status()` muda o texto do agente e `log()` escreve no console;
   - `fly()` move os dados e `walk()` faz alguém andar;
   - `sayAgent()` e `sayLead()` criam balões, e `sleep(ms)` dá as pausas.

   O ciclo roda em loop.
7. **Relógio e controles:** `sleep()` usa um relógio próprio (`simT`), não o
   `setTimeout`. Por isso Pausar e a velocidade 1x/2x/3x valem para tudo ao mesmo tempo.
   A câmera desliza até a mesa da etapa da vez (Tour). Nomes e balões são HTML
   posicionados no 3D com o `CSS2DRenderer`.

## Mudanças comuns

| Quero… | Mexa em |
|---|---|
| Trocar o texto de um agente | o item dele em `AGENTS` |
| Adicionar um agente | 1) um item em `AGENTS`; 2) uma posição em `CENTER`; 3) no bloco das estações, `buildDesk(station('id', x, z))` + `addPerson('id', {...}, st.g, true)`; 4) um ponto em `anchorOf` |
| Mudar a ordem ou o conteúdo da história | `ciclo(n)` e a lista `STEPS` (o número em `setStep(i)` precisa bater com a lista) |
| Mudar as falas do WhatsApp | chamadas `sayAgent(...)` e `sayLead(...)` dentro de `ciclo` |
| Mudar o texto do e-mail | função `emailFor(l)` |
| Mudar as cores | `color` de cada agente; tema geral no `:root` do CSS |
| Funcionar sem internet | baixar `three.module.js`, `OrbitControls.js` e `CSS2DRenderer.js` e apontar o `importmap` para os arquivos locais |

Cada marca ganha a sua cópia do arquivo. Não misture duas marcas no mesmo HTML.

## Como testar

- Abra no navegador em 1600×900 e coloque a velocidade em 3x.
- Espere `window.__office.step` ir de 0 a 7 (o ciclo inteiro).
- Capture as etapas principais e confira que os listeners de `error` e
  `unhandledrejection` terminam vazios.

`window.__office` existe só para teste automático: mostra a etapa atual e quantos
pacotes estão no ar.
