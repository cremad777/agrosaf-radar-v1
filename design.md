---
version: 1.0
name: AGROSAF Radar
description: Painel de vigilância por satélite que avisa donos de propriedades rurais sobre mudanças no terreno.
colors:
  primary: "#206F4A"   # verde-floresta — ação e marca
  surface: "#F9FAFA"   # fundo geral off-white
  card: "#FFFFFF"      # cartões e painéis
  text: "#0E1B16"      # texto principal (verde-quase-preto)
  muted: "#60766F"     # texto secundário
  accent: "#CEA23B"    # dourado — destaque e ênfase no hero
  danger: "#EF4444"    # vermelho — alerta confirmado
  warning: "#F5C518"   # amarelo — alerta em detecção
  info: "#2B88CA"      # azul-céu — dados neutros (umidade, água)
typography:
  headline: { fontFamily: "Space Grotesk", fontWeight: 700 }
  body: { fontFamily: "DM Sans", fontSize: 16, fontWeight: 400 }
  caption: { fontFamily: "DM Sans", fontSize: 14, fontWeight: 500 }
spacing: { xs: 4, sm: 8, md: 16, lg: 24, xl: 40 }
rounded: { sm: 8, md: 10, lg: 12, full: 9999 }
components:
  button: { radius: 12, weight: 500, primaryBg: "#206F4A", primaryText: "#F6F9F7" }
  card: { radius: 12, bg: "#FFFFFF", border: "#DBE5E0" }
  input: { radius: 10, border: "#DBE5E0", focusRing: "#206F4A" }
---

# design.md — AGROSAF Radar

## Overview
Referência concreta: a landing em produção de agrosafradar.com.br (ago/2026) — foto aérea de talhões agrícolas em tela cheia, título grande à esquerda, dois botões (um cheio, um contornado). A sensação-alvo: painel de controle de quem vigia a terra à distância — imagem de satélite primeiro, texto explicando o que a imagem mostra. Contexto de uso: celular na fazenda ou no escritório, muitas vezes sob sol.

## Colors
- Verde `#206F4A` é só de ação e marca: botões primários, links, foco. Nunca em texto corrido.
- Dourado `#CEA23B` destaca uma frase por tela, no máximo — a "palavra que importa" do hero.
- Vermelho `#EF4444` = alerta confirmado; amarelo `#F5C518` = detecção aguardando confirmação. Essa dupla é regra de produto: nunca usar esses dois tons para decoração.
- Azul `#2B88CA` para dados neutros (umidade, chuva); nunca para alertas.
- Fundo `#F9FAFA`, cartões brancos, texto `#0E1B16` (contraste AA 4,5:1 verificado no site).

## Typography
- Duas famílias, papéis fixos: Space Grotesk (700) só em títulos; DM Sans (400 e 500) em todo o resto.
- Escala do site: h1 60px (hero), h2 36px (seções), corpo 16px, botões e legendas 14px/500.
- Sem caixa alta em frases inteiras; caixa alta apenas em rótulos curtos de seção (ex.: "COMO FUNCIONA").

## Layout
- Espaçamento em múltiplos de 4; blocos de seção respiram com 40px+ vertical.
- Conteúdo em coluna única no celular; grade de 3–4 cartões no desktop.
- Alvos de toque mínimos de 44×44px — o usuário está no celular, no campo.
- Hierarquia de cada tela: mapa/imagem primeiro, número ou status depois, texto por último.

## Elevation & Depth
- Interface plana; profundidade só onde há decisão: cartão de alerta e modal de confirmação têm sombra suave.
- Sobre fotos de satélite, usar véu escuro translúcido para o texto branco manter contraste.

## Shapes
- Raio padrão 10px (inputs) e 12px (botões e cartões): cantos arredondados, nunca totalmente redondos em botões retangulares.
- Círculo completo é reservado para marcadores de alerta no mapa e avatar.

## Components
- Botão primário: fundo verde, texto claro `#F6F9F7`, raio 12px. Secundário: contorno claro sobre foto, mesmo raio.
- Cartão de alerta: tipo da mudança + data + selo de status (amarelo/vermelho) + miniatura antes/depois lado a lado.
- Par antes/depois: duas imagens com a mesma moldura e datas visíveis; nunca uma sem a outra.
- Campo de envio de matrícula (PDF): área de arrastar com instrução em uma linha e estado de progresso.
- Estado vazio: sempre diz a próxima ação ("Envie a matrícula para gerar o mapa").
- Carregamento: esqueleto no lugar do mapa; nunca tela branca.

## Do's and Don'ts
**Faça**
1. Mostre a evidência visual (foto antes/depois) junto de todo alerta.
2. Marque o alerta no ponto exato do polígono da propriedade.
3. Escreva ações em uma linha, com verbo primeiro ("Envie a matrícula", "Conferir alerta").

**Não faça**
1. Não use vermelho/amarelo fora do sistema de status de alerta.
2. Não misture as fontes: título nunca em DM Sans, corpo nunca em Space Grotesk.
3. Não esconda o alerta atrás de mais de um toque a partir da notificação.
