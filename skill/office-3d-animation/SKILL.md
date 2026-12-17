---
name: office-3d-animation
description: "Use when asked for a 3D animated agent office in HTML."
version: 1.0.0
author: Robson Fernandes (estrategistaemgrowth.com)
license: MIT
metadata:
  hermes:
    tags: [threejs, html, animation, 3d, office, agents]
    related_skills: [claude-design]
---

# Escritório virtual 3D animado (HTML único)

## When to Use
Pedido de animação/escritório 3D mostrando agentes de IA trabalhando (e-mail, WhatsApp, CRM, hub),
estilo DeskRPG/Hermes3D. Se houver um `escritorio-virtual-3d.html` de referência, COPIE e edite os
dados em vez de recomeçar. Nunca misture marcas diferentes no mesmo arquivo.

## Arquitetura que funcionou
- three.js 0.170 via importmap do jsDelivr (OrbitControls, CSS2DRenderer). Funciona em file://, exige internet.
- Dados no topo: AGENTS (id, name, icon, color, role, idle, faz, pode[], nao[], onde), STEPS,
  CENTER[id]=[x,z], anchorOf[id] (ponto de onde saem/chegam os pacotes).
- Tudo de BoxGeometry; bonecos voxel com pivôs de braço/perna/cabeça = andar/digitar barato.
- Monitores = canvas 2D como CanvasTexture; marcar tex.needsUpdate a cada redesenho.
- fly(from,to,{kind,color,label}): Bezier quadrática + rastro, retorna Promise; roteiro em async ciclo(n).
- sleep() num relógio próprio simT (não setTimeout) → Pausar/velocidade valem para tudo.
- Rótulos e balões = CSS2DObject; ícones Material Symbols, sem emoji.
- Câmera: tween até CENTER da etapa (Tour); arrastar desliga o Tour.

## Armadilhas
- Esperar as fontes (document.fonts.load) antes de desenhar os canvas, senão sai fonte padrão.
- Caixa sólida como estante esconde os livros: fundo + laterais finas.
- Objeto fora do piso (celular do lead) some no enquadramento da mesa: manter perto da mesa dona.
- Usar leads fictícios e escrever na tela que é simulação.

## Verificação
Navegador em 1600x900 (CDP Emulation.setDeviceMetricsOverride); expor window.__office.step;
acelerar 3x; esperar step do 0 ao último; capturar telas das etapas-chave; listeners
error/unhandledrejection devem terminar vazios.
