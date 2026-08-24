# PRD v1 — AGROSAF Radar

## 1. Header

- **Equipe:** Valentino Arturo Crosara do Valle (fundador — produto, dados e operação)
- **Última atualização:** 14/08/2026 (v1.1 — problema e escopo alinhados ao produto em produção)
- **Design/telas:** ainda não há design.md (previsto para a Aula 04)
- **Repositório/produção:** site no ar em `agrosafradar.com.br` (deploy na Vercel)

## 2. Problem

- **Quem é o cliente?** Dono de propriedade rural que não vive nela (herdeiros, investidores, produtores com mais de uma área) e produtores em atividade. Usa o celular como principal ferramenta; visita a terra poucas vezes por ano.
- **Qual é o problema?** Mudanças no terreno — desmatamento, construção, trilha, movimentação de terra, ocupação irregular — são descobertas meses depois, quando já viraram prejuízo ou risco de perder a área. Embargos (IBAMA/ICMBio) muitas vezes só aparecem na hora de financiar ou vender.
- **Como sabemos?** A família do fundador (avô comprou terras no cerrado como investimento; os pais são os primeiros clientes) vive esse problema: ninguém consegue vigiar a área entre uma visita e outra. Frequência de ocorrências por propriedade: SEM EVIDÊNCIA quantificada — medir com os alertas reais das próximas 4 semanas.
- **Solução atual?** Caseiro/vizinho avisando por telefone, visita presencial ou nada. Sites públicos de satélite mostram o país inteiro e não avisam por propriedade.

## 3. Goals

- **Métrica de output:** mudança detectada notificada ao dono em até 24 horas após o processamento da nova imagem de satélite (ciclo de 5 dias).
- **Métricas de input:** (1) número de propriedades cadastradas com polígono gerado a partir do documento da terra; (2) % de alertas abertos pelo dono (antes/depois visualizado) em até 24 horas após a notificação.
- **Non-goals (fora de escopo agora):**
  - Não faz previsão climática nem previsão de safra.
  - Não substitui análise de campo: indícios (minerais, solo) são triagem, não laudo.
  - Não cobre área urbana nem imóveis não rurais.
  - Não vende insumos nem faz marketplace.
- **Guardrail:** a taxa de alertas falsos confirmados não pode aumentar ao acelerar a notificação.

## 4. Solution

**Milestone 1 (P0 — o produto não funciona sem):**
- Como dono, quero cadastrar a propriedade enviando o documento da terra (matrícula ou memorial em PDF) e ter o mapa desenhado automaticamente, para não depender de visita técnica.
- Como dono, quero que a cada 5 dias uma nova imagem de satélite (a mais limpa, sem nuvens) seja comparada com a anterior, para vigilância contínua sem equipamento.
- Como dono, quero ver cada mudança marcada no ponto exato do mapa, com status distinto — amarelo = detecção, vermelho = confirmado — para decidir se aciono alguém.
- Como dono, quero as fotos de antes e depois lado a lado no painel, para conferir com meus próprios olhos antes de agir.
- Como dono, quero receber notificação no celular quando houver alerta confirmado, para agir sem precisar abrir o site.

**Milestone 2 (P1):**
- Como dono, quero a checagem de conformidade (embargos IBAMA/ICMBio, unidade de conservação, terra indígena) da minha área, para não descobrir problema na hora de financiar ou vender.
- Como dono, quero exportar um alerta como relatório em PDF (fotos, datas, área afetada), para instruir advogado em ação possessória ou denúncia ambiental.

**Stack:** TypeScript + Next.js (React, Tailwind) — stack com mais código público; a IA erra menos nela. Supabase (Postgres + PostGIS + Auth) — banco geoespacial e login prontos no mesmo serviço. Vercel + Cloudflare — deploy contínuo e domínio já em produção. Imagens: Sentinel-2 (ciclo de 5 dias, gratuito).

**Dados (rascunho):** `Usuario` (id, nome, contato) · `Propriedade` (id, nome, poligono, dono_id) · `Alerta` (id, propriedade_id, tipo, status: deteccao|confirmado, confianca, criado_em). Um alerta pertence ao terreno; propriedades podem existir duplicadas entre contas.

**Tópicos em aberto:** critério objetivo de promoção detecção → confirmado; canal final de notificação (WhatsApp API vs. push); custo de processamento de imagem em escala (>15.000 ha).

## 5. Launch Plan

- **Demo Day (08/10):** demo ao vivo com 1 propriedade real da família cadastrada, alertas reais do último ciclo no mapa, antes/depois lado a lado e 1 notificação recebida no celular durante a apresentação — sem dados fictícios.
- **Rollout:** em produção com a família como primeiros clientes; próximos 10 donos de área convidados até o Demo Day. Modelo de receita já definido: planos Essencial (R$ 490/mês) e Completo (R$ 790/mês), preço fixo pelo tamanho da propriedade.
- **Critério de pronto:** um dono que nunca viu o produto envia a matrícula e vê o mapa da própria propriedade gerado em até 10 minutos.

## 6. Meeting Notes

- **14/08/2026 — decisão:** manter Supabase como backend (migração concluída em julho) em vez de Neon+Clerk da stack base do curso; refazer login e banco não cabe antes do Demo Day. Pendência registrada: rotação de tokens.
- **14/08/2026 — correção (v1.1):** seção Problem reescrita — o produto detecta mudanças no terreno (desmatamento, construção, invasão), não focos de queimada; alinhado ao site em produção.

## 7. Appendix

- "Detetive de Stack" da Aula 02 (entregue separadamente no Canvas).
- Produto em produção: `agrosafradar.com.br` (no ar desde 25/07/2026) — landing descreve os 4 passos (cadastro por documento, ciclo de 5 dias, alerta no ponto exato, antes/depois) e os dois planos.
- Regra de cor do mapa documentada: amarelo = detecção por satélite; vermelho = confirmado.
