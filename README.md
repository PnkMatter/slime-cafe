# Slime Café

Puzzle de blocos para iOS e Android, com fases geradas automaticamente, dificuldade progressiva e uma coleção de slimes obtidos em uma máquina de bolinhas. Anúncios são sempre opcionais e dão recompensas. Não há pay-to-win.

**Conceito:** uma cafeteria aconchegante e lo-fi onde slimes pastel são, ao mesmo tempo, os blocos do puzzle, os mascotes e os colecionáveis.

## Status

Fase 0 (preparação): ideação, direção de arte e documentação concluídas. Próximo passo: escolher a engine e prototipar o núcleo (tabuleiro 8x8, peças e limpeza de linhas).

## Resumo do jogo

- Tabuleiro 8x8; a cada rodada o jogador recebe 3 peças e limpa linhas e colunas.
- Fases geradas por seed e parâmetros de dificuldade, validadas por um bot que simula partidas.
- Slimes colecionáveis (4 raridades) obtidos em uma máquina de bolinhas com moedeiro.
- Cópias repetidas sobem a aura do slime.
- O slime equipado substitui a skin dos blocos e dá um multiplicador pequeno de pontos.
- Anúncios com recompensa, sempre opcionais.

## Stack proposta

Unity (C#), Firebase (analytics, remote config, crashlytics, cloud save), AdMob ou AppLovin MAX, Unity IAP ou RevenueCat.

## Documentação

- [Documento de início do projeto](docs/projeto.md)
- [Registro de decisões](docs/decisoes.md)
- [Guia de prompts de arte](docs/arte-prompts.md)
