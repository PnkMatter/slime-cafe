# Slime Café: Documento de Início do Projeto

*Versão 0.2*

## 1. Visão geral

**Nome:** Slime Café. Subtítulo sugerido para as lojas: *Slime Café: Relaxing Block Puzzle*.

**Resumo:** jogo de puzzle de blocos para iOS e Android, com fases geradas automaticamente, dificuldade progressiva e uma coleção de companheiros (slimes) obtidos por um sistema de gacha justo, em que anúncios são sempre opcionais e dão recompensas.

**Plataformas:** iOS e Android (smartphones, orientação retrato).

**Público-alvo:** jogadores casuais de 16 a 45 anos, em sessões curtas (2 a 10 minutos), que gostam de Block Blast, Woodoku e Candy Crush.

## 2. Objetivos

- Lançar um jogo casual simples, viciante e sustentável com equipe mínima.
- Não depender de design manual de fases: todo o conteúdo é gerado e validado por código.
- Monetizar de forma ética: sem pay-to-win e sem anúncios obrigatórios.
- Criar uma camada de colecionismo que incentive o retorno diário.

**Fora do escopo da v1:** multiplayer em tempo real, chat, editor de fases, ranking global complexo.

## 3. Pilares de design

1. **Fácil de aprender, difícil de largar:** as regras se entendem em 5 segundos.
2. **Sempre justo:** toda fase é vencível e a dificuldade sobe de forma gradual.
3. **Progressão visível:** o jogador sempre sente que está evoluindo.
4. **Respeito ao jogador:** anúncios são uma escolha, nunca uma barreira.

## 4. Mecânica principal

- Tabuleiro 8x8.
- A cada rodada, 3 peças que o jogador arrasta para o tabuleiro.
- Linhas ou colunas completas são limpas e geram pontos, com bônus de combo.
- Vitória ao cumprir a meta; derrota quando nenhuma peça cabe ou o limite de jogadas acaba.

**Tipos de meta:** atingir uma pontuação, limpar N linhas, quebrar blocos de gelo ou pedra, libertar gemas presas no tabuleiro.

## 5. Geração procedural de fases

Cada fase é definida por um **seed** e por **parâmetros de dificuldade**:

| Parâmetro | Efeito |
|---|---|
| Blocos pré-colocados | Mais blocos iniciais deixam a fase mais difícil |
| Obstáculos | Gelo, pedra e blocos de duas limpezas |
| Tipo e valor da meta | Escalam com o número da fase |
| Limite de jogadas | Aparece nas fases mais avançadas |
| Viés de peças | Mais peças difíceis nas fases difíceis |

**Vencibilidade:** um bot simula centenas de partidas por fase. Se a taxa de vitória sair da faixa alvo (ex.: 40% a 70%), os parâmetros são ajustados automaticamente.

**Curva de dificuldade:** "dente de serra", com 3 a 4 fases progressivamente mais difíceis seguidas de uma fase fácil.

## 6. Identidade

**Conceito:** cafeteria aconchegante e lo-fi, onde slimes pastel são os blocos, os mascotes e os colecionáveis.

**Pendente:** pesquisar a disponibilidade do nome na App Store, Google Play, INPI, domínio e redes sociais.

## 7. Direção de arte e game feel

**Paleta pastel:**

| Cor | Hex |
|---|---|
| Blush | #F7E1E6 |
| Peach | #FFD6A5 |
| Lilac | #E6D6F7 |
| Sage | #D6EAD4 |
| Lemon | #FEF3B0 |
| Mauve | #E6D6E7 |
| Coral | #FFC1B6 |
| Aqua | #D0F0ED |
| Sand | #EAD8B0 |
| Sky | #DCE6F7 |

**Blocos:** macios e firmes ao mesmo tempo. Cada bloco tem um núcleo sólido envolto por uma camada de slime translúcida, com brilho suave e borda gelatinosa.

**Game feel:**

- Squash and stretch ao encaixar a peça, com leve tremor de gelatina.
- Blocos vizinhos que se fundem visualmente ao formar uma linha.
- Som de "plop" e vibração leve (háptico).
- Trilha lo-fi original ou com licença livre de royalties.

**Legibilidade:**

- Diferenciar as peças por forma, brilho e padrão, não só por cor.
- Garantir contraste entre bloco e tabuleiro, inclusive com slimes claros (Lemon, Blush).
- Opção de alto contraste e modo para daltonismo.

**Desempenho:** sprites e shaders simples, sem física real de fluidos.

## 8. Slimes (pets) e coleção

Os slimes variam em cor, estilo, feições e firmeza, e cada um tem uma raridade.

| Raridade | Nome temático | Multiplicador (proposta inicial) |
|---|---|---|
| Comum | Gotinha | +3% |
| Raro | Gelatina | +6% |
| Épico | Cremoso | +10% |
| Lendário | Cósmico | +15% |

**Produção modular:** corpo × cor × rosto × acessório × aura. Poucos assets geram muitos pets.

**Lançamento:** 24 a 30 slimes nas 4 raridades.

**Equipar:** 1 slime ativo na v1. O slime equipado substitui a skin dos blocos da fase e aplica seu multiplicador. Mais slots em versões futuras.

## 9. Sistema de aura

Cópias repetidas de um slime sobem sua aura.

| Nível | Cópias acumuladas | Efeito |
|---|---|---|
| Aura 0 | 1 | Aparência base |
| Aura 1 | 2 | Brilho suave |
| Aura 2 | 4 | Partículas e novo efeito ao limpar linhas |
| Aura 3 | 8 | Animação exclusiva e pequeno aumento no multiplicador |
| Aura MAX | 16 | Forma especial do slime |

Cópias além do nível máximo viram **geleia**, moeda para trocar por slimes específicos.

## 10. Gacha e economia

**Máquina de bolinhas:** máquina com moedeiro que sorteia um slime a cada giro.

**Moedas:** ganhas jogando (fases, missões, conquistas) e, opcionalmente, assistindo anúncios. Na v1 não há compra direta de giros.

**Regras de justiça:**

- Pity system com contador visível de giros até a garantia.
- Probabilidades de cada raridade visíveis ao jogador.
- Multiplicador pequeno, aplicado a moedas e pontuação final, não às metas de fase.
- Multiplicadores desativados no desafio diário e em rankings.
- Raridade pesa mais em estética (aura, animações) do que em poder.

**Conformidade a verificar antes do lançamento:**

- Exigência da Apple e do Google de exibir probabilidades em sorteios com itens virtuais.
- Regras brasileiras de proteção a crianças e adolescentes (ECA Digital) sobre caixas de recompensa.

## 11. O café como meta-jogo

- O menu principal é o próprio café, com a máquina de bolinhas no balcão.
- O slime equipado aparece atrás do balcão.
- Completar páginas do álbum desbloqueia decoração do café (móveis, luzes, playlist lo-fi).

## 12. Monetização

**Anúncios com recompensa (sempre opcionais):**

- Continuar uma partida após perder (1 vez por partida).
- Dobrar as moedas ao vencer uma fase.
- Ticket de gacha grátis (limite de 3 a 5 por dia).

**Outras fontes:**

- Compra única para remover anúncios intrusivos.
- Pacotes cosméticos opcionais (temas de tabuleiro, skins), sem impacto na jogabilidade.
- No máximo um anúncio intersticial raro e discreto, ou nenhum.

**Regra de ouro:** nenhum item pago pode dar vantagem de jogo que não possa ser obtida jogando.

## 13. Retenção

- Recompensa de login diária com sequência (streak).
- Desafio diário com o mesmo seed para todos.
- Missões diárias e semanais.
- Eventos semanais com slime exclusivo.
- Conquistas e álbum de coleção.
- Notificações push moderadas, com opção de desativar.

## 14. Stack tecnológica proposta

| Área | Sugestão |
|---|---|
| Engine | Unity (C#); Godot como alternativa |
| Anúncios | Google AdMob ou AppLovin MAX |
| Analytics e backend leve | Firebase (Analytics, Remote Config, Crashlytics, Cloud Save) |
| Compras no app | Unity IAP ou RevenueCat |
| Controle de versão | Git (GitHub) |

## 15. Roadmap sugerido

| Fase | Entrega | Duração estimada |
|---|---|---|
| 0. Preparação | Engine, tema, nome e repositório | 1 semana |
| 1. Protótipo do núcleo | Tabuleiro, peças, arrastar e soltar, limpeza de linhas | 2 a 3 semanas |
| 2. Gerador de fases | Seed, parâmetros, metas, obstáculos e bot de validação | 3 a 4 semanas |
| 3. Meta-jogo | Moedas, gacha, álbum, slimes e poderes | 3 a 4 semanas |
| 4. Anúncios e analytics | Rewarded ads, Firebase, eventos | 1 a 2 semanas |
| 5. Polimento | Arte final, sons, animações, tutorial, balanceamento | 3 a 4 semanas |
| 6. Teste fechado e lançamento | Beta, correções, publicação | 2 a 3 semanas |

*Estimativas para desenvolvimento solo em meio período; podem variar bastante.*

## 16. Métricas de sucesso

- Retenção: D1 acima de 35%, D7 acima de 12%, D30 acima de 4%.
- Tempo de sessão médio de 5 a 8 minutos.
- Taxa de vitória por fase dentro da faixa alvo do bot.
- Pelo menos 30% dos jogadores ativos por dia usando anúncios opcionais.
- Nota média nas lojas acima de 4,3.

## 17. Riscos e mitigação

| Risco | Mitigação |
|---|---|
| Fases geradas repetitivas ou injustas | Bot de validação, variedade de metas e obstáculos, testes com jogadores reais |
| Mercado saturado | Diferencial na coleção de slimes e na sensação de justiça |
| Gacha percebido como predatório | Pity system, moeda gratuita, taxas transparentes |
| Escopo crescer demais | v1 enxuta; recursos sociais depois |
| Rejeição nas lojas | Seguir políticas de anúncios, privacidade (LGPD/GDPR) e transparência de probabilidades |

## 18. Decisões em aberto

- Disponibilidade do nome Slime Café (lojas, INPI, domínio, redes sociais).
- Engine final (Unity ou Godot).
- Como obter os assets (próprios, comprados ou gerados por IA) e verificar licença comercial.
- Valores da economia (moedas, custo e taxas do gacha).
- Multiplicador simbólico ou relevante para a progressão (recomendação: simbólico).
- Mercados de lançamento (Brasil primeiro ou global).

## 19. Próximo passo imediato

Definir a engine, pesquisar a disponibilidade do nome e começar o **protótipo do núcleo** (tabuleiro 8x8, peças e limpeza de linhas).
