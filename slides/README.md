# Slides do Trabalho Final de Novas Mídias

Três apresentações web interativas, uma por capítulo do relatório (`novas_midias.tex`), com 15 minutos cada. O conteúdo fica só nos tópicos principais. O detalhe está nos cards de roteiro (tecla `N`).

**Online:** https://bepo7.github.io/Trabalho_novas_midias/ abre uma tela para escolher o tema e leva direto ao deck. O site é publicado pelo GitHub Pages (workflow `.github/workflows/pages.yml`) a cada push na `main` que mexa em `slides/`, e a página de escolha é `slides/index.html`.

| Pasta | Capítulo | Slides | Tempo planejado |
|---|---|---|---|
| `01-cdn/` | Redes de Distribuição de Conteúdo (CDN) | 11 | 15 min |
| `02-ciberseguranca/` | Cibersegurança | 13 | 15 min |
| `03-analytics/` | Analytics: Inteligência Empresarial | 12 | 15 min |

O tempo planejado soma exatamente 15 minutos em cada deck, e o relógio do HUD mostra `mm:ss / 15:00`. Não sobra folga: se atrasar, corte explicação nos slides de conteúdo, não a demo.

Cada pasta tem:

- `index.html`: o deck (precisa da pasta `img/` ao lado e de internet para as fontes);
- `index.offline.html`: arquivo único, com fontes e imagens embutidas. **Use este no dia**, porque funciona sem rede;
- `slides.pdf`: uma página por slide, mais uma página por estado das interações.

## Como abrir

Dê dois cliques em `index.offline.html` (Chrome ou Edge). Não precisa de servidor.

## Atalhos

| Tecla | Ação |
|---|---|
| `→` `←` `Espaço` | avançar / voltar |
| `T` | iniciar / pausar o cronômetro |
| `R` `R` | zerar o cronômetro |
| `N` | cards de roteiro do slide (fala, ação, gancho, pergunta provável) |
| `S` | modo apresentador em outra janela, sincronizado |
| `F` | tela cheia |
| `D` | tema claro / escuro |
| `P` | exportar PDF |
| `?` | lista de atalhos |

## Como apresentar

- **Duas telas.** No projetor, a janela principal em tela cheia (`F`). No notebook, o modo apresentador (`S`), com os cards de roteiro grandes.
- **Cronômetro.** Aperte `T` na primeira palavra. O HUD mostra se o grupo está *no ritmo*, *atrasado* ou *adiantado* em relação ao início previsto de cada slide.
- **Atrasado:** corte explicação, não pule a interação.
- **Adiantado:** use a "pergunta provável" do card como gancho.
- O tema claro é o padrão para projetor.

## Interações ao vivo

| Deck | Slide | O que fazer | Valores esperados |
|---|---|---|---|
| CDN | 5 · Cache HIT e MISS | arrastar a taxa de acerto: 50% → 90% → 99% | 500.000 → 100.000 → 10.000 requisições à origem, a cada 1 milhão |
| Cibersegurança | 10 · DDoS e Anycast | arrastar os PoPs: 1 → 8 → 64 | maior carga: 600 → 114 → 26 Gbps (1 de 1, 2 de 8 e 0 de 64 acima da capacidade) |

As duas são **simulações rotuladas**. Os números são calculados (fórmula da taxa de acerto; atribuição de cada ponto de ataque ao PoP mais próximo, com premissas ilustrativas escritas no slide). A animação das bolinhas é só ilustrativa. No deck de Analytics, a cena das cinco zonas de dados também é ilustrativa.

## Roteiro de tempo

### 01 · CDN

| # | Slide | min | início |
|---|---|---|---|
| 1 | Capa | 0,5 | 00:00 |
| 2 | Agenda | 0,5 | 00:30 |
| 3 | O problema: distância | 1,5 | 01:00 |
| 4 | O que é uma CDN | 1,75 | 02:30 |
| 5 | Interação · cache HIT e MISS | 2,5 | 04:15 |
| 6 | Camadas e Origin Shield | 1,5 | 06:45 |
| 7 | Provedores e posicionamento | 1,75 | 08:15 |
| 8 | Roteamento: DNS × Anycast | 1,5 | 10:00 |
| 9 | O caminho de uma requisição | 1,25 | 11:30 |
| 10 | Benefícios e problemas | 1,75 | 12:45 |
| 11 | Fechamento | 0,5 | 14:30 |

### 02 · Cibersegurança

| # | Slide | min | início |
|---|---|---|---|
| 1 | Capa | 0,5 | 00:00 |
| 2 | Agenda | 0,5 | 00:30 |
| 3 | Casos perto de casa | 1,5 | 01:00 |
| 4 | Segurança da informação × cibernética | 1 | 02:30 |
| 5 | Os pilares: CID | 1,5 | 03:30 |
| 6 | Vocabulário básico | 1 | 05:00 |
| 7 | Tipos de malware | 1,5 | 06:00 |
| 8 | WannaCry, 2017 | 1 | 07:30 |
| 9 | Engenharia social e phishing | 1,25 | 08:30 |
| 10 | Interação · DDoS e Anycast | 2 | 09:45 |
| 11 | WAF e gestão de bots | 1,25 | 11:45 |
| 12 | Como as organizações se defendem | 1,5 | 13:00 |
| 13 | Fechamento | 0,5 | 14:30 |

### 03 · Analytics

| # | Slide | min | início |
|---|---|---|---|
| 1 | Capa | 0,5 | 00:00 |
| 2 | Agenda | 0,5 | 00:30 |
| 3 | Cultura data-driven | 1,5 | 01:00 |
| 4 | Os quatro estágios | 1,5 | 02:30 |
| 5 | Big Data e os cinco Vs | 1,25 | 04:00 |
| 6 | Arquiteturas de dados | 1,5 | 05:15 |
| 7 | LGPD em Analytics | 1,25 | 06:45 |
| 8 | Casos de mercado | 1,25 | 08:00 |
| 9 | Globo: do dado bruto à métrica única | 1,75 | 09:15 |
| 10 | IA na Globo: três casos | 1,75 | 11:00 |
| 11 | Análise crítica | 1,5 | 12:45 |
| 12 | Fechamento | 0,75 | 14:15 |

## Identidade visual

Cada deck tem a própria paleta, gerada pela proporção áurea em HSB a partir de uma cor principal: o acento fica a 137,5° da principal no círculo cromático. Vale a regra 2 + 1: duas cores calmas (a principal e um neutro claro) e uma cor forte, usada pouco (formas da capa, marcador da palavra-chave e destaque dentro do bloco escuro). Todos os pares de texto e fundo passam de 4,5:1 de contraste.

| Deck | Principal | Forte | Clara | Escura |
|---|---|---|---|---|
| CDN | `#2477B2` azul | `#DAF230` lima | `#91B6D1` | `#0E2D44` |
| Cibersegurança | `#5F24B2` violeta | `#30F249` verde | `#AC91D1` | `#240E44` |
| Analytics | `#24B2A7` verde-água | `#F2AA30` mostarda | `#91D1CC` | `#0E4440` |

Fontes: Space Grotesk (títulos), Inter (texto) e JetBrains Mono (rótulos).

## Figuras

As mesmas do relatório, reduzidas para a web, com crédito no rodapé de cada slide: servidor único × CDN (Kanoha, CC BY-SA 3.0), Enter Deep × Bring Home (mapas comparando as duas filosofias), Origin Shield (AWS), mapa do WannaCry (Wikimedia Commons) e e-mail de phishing.

## Para editar

O texto de cada slide fica em `index.html`, num bloco `<section class="slide">`. O roteiro de fala fica no atributo `data-notes`, uma ideia por linha, e o tempo do slide em `data-min`. Depois de editar, gere o arquivo offline de novo:

```bash
python3 ~/.claude/skills/interactive-slides/scripts/embed_assets.py index.html -o index.offline.html
```
