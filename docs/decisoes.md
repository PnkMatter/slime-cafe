# Slime Café: Registro de Decisões

Registro cronológico do que foi decidido durante a ideação.

## Decididas

| # | Decisão | Detalhe |
|---|---|---|
| 1 | Gênero | Block puzzle (estilo Block Blast / Woodoku), grade 8x8, 3 peças por rodada |
| 2 | Alternativas descartadas | Match-3 (mercado saturado, fases geradas mais difíceis de balancear) e merge/drop estilo Suika (física atrapalha a progressão por fases) |
| 3 | Plataformas | iOS e Android |
| 4 | Fases | Geradas por seed e parâmetros, validadas por bot que simula partidas (faixa alvo de vitória 40% a 70%) |
| 5 | Dificuldade | Curva em dente de serra |
| 6 | Nome | **Slime Café** (outras opções avaliadas: Latte Blobs, Blobby Brew, Cozy Blocks) |
| 7 | Estética | Lo-fi, relaxante, café, paleta pastel (10 cores no documento do projeto) |
| 8 | Blocos | Visual de slime: macios e firmes ao mesmo tempo, com camada de slime em volta |
| 9 | Pets | Slimes de cores, estilos, feições e firmezas diferentes, cada um com raridade |
| 10 | Obtenção | Máquina de bolinhas com moedeiro, sorteando um slime |
| 11 | Duplicatas | Sobem a aura do slime com certo número de cópias |
| 12 | Equipar | O slime equipado substitui a skin dos blocos e aumenta o multiplicador de pontos |
| 13 | Anúncios | Somente opcionais, com recompensa. Sem pay-to-win |
| 14 | Multiplicador | Pequeno (+3% a +15%), aplicado a moedas e pontuação final, não às metas de fase; desativado em desafio diário e rankings |
| 15 | Gacha justo | Pity system, contador visível, probabilidades visíveis, moeda ganha jogando |
| 16 | Slimes no lançamento | 24 a 30, produzidos de forma modular |
| 17 | Slots | 1 slime equipado na v1 |
| 18 | Café como meta-jogo | Menu é o café; álbum completo desbloqueia decoração |
| 19 | Cópias extras | Após aura máxima viram geleia, trocável por slimes específicos |

## Em aberto

- Disponibilidade do nome (App Store, Google Play, INPI, domínio, redes sociais).
- Engine: Unity (sugerida) ou Godot.
- Multiplicador simbólico (recomendado) ou relevante para a progressão.
- Valores da economia e taxas do gacha.
- Mercados de lançamento.
- Conformidade: probabilidades visíveis (Apple e Google) e ECA Digital sobre caixas de recompensa.

## Notas de ferramentas

- **IA para arte:** Leonardo AI sugerido para começar (plano gratuito com tokens diários); Scenario para manter consistência de estilo depois; Midjourney para identidade visual. Verificar a licença comercial de cada plano antes de publicar.
- **Filtro de conteúdo:** o prompt original do cenário foi bloqueado no Leonardo. Suspeitos: "glossy jelly slime", "chubby" e "relaxing". A versão segura está em [arte-prompts.md](arte-prompts.md).
- **Unity:** não há integração direta com o editor. Os scripts C# são escritos por arquivo e adicionados à pasta `Assets`.
