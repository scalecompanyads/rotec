# Rotec Equipamentos — LP de Captação (Riverlake)

Demanda WAR: `6b600716-ac79-4446-8f20-f697d917eeba` · Squad Seals · Gestor Edgar Passos · prazo 16/12/2026

## Promessa central
"Riverlake no Brasil tem um só endereço: Rotec." — distribuição exclusiva + atendimento técnico que dimensiona o equipamento pela aplicação (não só pela tonelagem). CTA único: **Falar com especialista agora** (WhatsApp).

## Estrutura
1. Hero céu (navy da marca), 1 botão + cards de produto em arco 3D (vira carrossel no mobile)
2. Faixa rolante com a linha de produtos
3. Linha Riverlake — 8 cards de produto (card inteiro abre WA com mensagem do tema)
4. "Tonelagem sozinha não escolhe" — 6 parâmetros de dimensionamento + riscos (fundo escuro)
5. Como funciona — 3 etapas com ícone
6. Por que a Rotec — bento (exclusividade, especialista, linha completa, cotação rápida, Serra/ES, marcas Festo/Rexroth/WEG-Cestari/Hengst/Wika)
7. Para quem (segmentos) + mapa "Onde atendemos" (SVG do Brasil inteiro: sede Serra/ES, envio para todos os estados)
8. FAQ com as 9 objeções do briefing
9. CTA final + rodapé

## Conceito visual
- Paleta tirada do logo: navy `#022A5A` (tons 950/800/600) + vermelho `#D20A0A`.
- Motivo: símbolo do logo em marca d'água no hero, no CTA final e no card principal do bento.
- Tipografia: Barlow Condensed (títulos, caixa alta) + Barlow (texto).

## Tracking
- GTM `GTM-TCM5LRDL` (snippet oficial head + noscript). O código colado no WAR era um gtm.js mal formado; usei só o ID.
- Evento `clique_whatsapp` com `cta_posicao` (header, hero, card-*, dimensionamento, como-funciona, por-que, onde-atendemos, faq, final, flutuante). **Falta criar no GTM o acionador do evento personalizado.**
- WhatsApp: 5527998384761, mensagens por tema em `WA_MSG`.

## Imagens
- Logo: `LOGOS.png` da pasta do cliente (OneDrive Mkt › drive-download › LOGOS - Rotec - Safety - Enerpower), recortado e com versão branca.
- Produtos: fotos extraídas da "Apresentação Riverlake.pdf" (pasta STAND RIVERLAKE), ~437px, webp.

## Pendências
- Confirmar com o cliente: prazos de envio por estado, estoque e termos de garantia (o briefing pedia "confirmar"; a página não promete nada específico).
- Ajustes do Edgar (15/12): P801 não é elétrica (removida); bomba elétrica de exemplo = HS5TW 700 bar 1,5 kW (foto enviada por ele); AVANTI.7 é modelo, não linha.
- Foto do cilindro vazado RCH123 exato (usei foto genérica da linha).
- Possível prova extra: pasta "31 ANOS" e vídeos institucionais no OneDrive — não usei porque não estão no briefing.
- Repositório `scalecompanyads/rotec` + Vercel, depois da aprovação.
- Mapa: contornos dos estados do pacote npm @svg-maps/brazil (MIT).
- Ajustes do cliente (Thiago, 18/12): textos mais simples (sem "cara de IA"), botão flutuante maior com texto, "Onde atendemos" = Brasil todo, FAQ reescrito com respostas diretas, bombas não limitadas a 700 bar.
