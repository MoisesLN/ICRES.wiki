# Documentação do projeto: ICRES

## 1. Visão geral
**Tecnologia utilizada:** C# + Unity Engine.
**Descrição:** Jogo de puzzle de cores em 3D usando Unity para renderização e lógica do jogo.
**Objetivo:** Criar um jogo de quebra cabeças em que o jogador precisa utilizar das mecânicas de cores para passar das fases. As mecânicas envolvem trocar de cor, botões e etc.

## 2. Descrição detalhada
### O que é ICRES?
Implementação de Cores Realizados por Estímulos Sensíveis; O jogo se passa em um experimento de uma empresa que testa em suas "cobaias" o poder de trocar de cores. Através desses experimentos, acontecem as fases do jogo.

### 2.1 Funcionalidades Principais

- **Motor do Jogo:**
  - Fases predefinidas para uma melhor progressão.
  - Movimentação em três dimensões (esquerda, cima, direita, frente, baixo, atrás).
  - Detecção de colisões e gravidade.
  - Aumento de dificuldade por nível e escolhas do jogador no desenvolvimento da história.

- **Interface Gráfica:**
  - Renderização 3D por Unity.
  - Display mostrando o nível atual.
  - Telas de menu, pausa, créditos, configurações e tela final.

- **Extras:**
  - Efeitos sonoros (dublagem dos personagens, SFX para interações, músicas).
  - Tempo em fases (para speedrunners).
  - Comandos de voz.

### 2.2 Arquitetura do Código

```Assets/
├── Scripts/                         # Scripts principais do jogo
│   ├── Core/                        # Núcleo do jogo
│   │   ├── GameManager.cs           # Controle geral do jogo (estados, fases, pausa, etc.)
│   │   ├── LevelManager.cs          # Controle de níveis e transições de fase
│   │   ├── ColorManager.cs          # Lógica de troca, checagem e efeito de cores
│   │   └── InputHandler.cs          # Gerenciamento de entrada do jogador (teclado, voz)
│
│   ├── Player/                      # Scripts relacionados ao jogador
│   │   ├── PlayerController.cs      # Movimento e colisões em 3D
│   │   ├── PlayerColor.cs           # Controle da cor atual do jogador
│   │   └── Interaction.cs           # Interações com botões, portas, objetos
│
│   ├── Environment/                 # Objetos e lógicas de cenário
│   │   ├── ButtonTrigger.cs         # Botões acionáveis por cor
│   │   ├── PlatformBehavior.cs      # Plataformas que reagem à cor ou peso
│   │   └── DoorController.cs        # Portas que abrem com lógica de cor/estímulo
│
│   ├── UI/                          # Interface gráfica
│   │   ├── UIManager.cs             # Gerencia o HUD, menus e transições
│   │   ├── LevelDisplay.cs          # Mostra o nível/fase atual
│   │   └── DialogueBox.cs           # Caixa de texto para falas/narrativa
│
│   ├── Audio/                       # Sons e vozes
│   │   ├── AudioManager.cs          # Música e efeitos sonoros
│   │   └── VoiceController.cs       # Integração com comandos de voz (extra)
│
│   └── Utils/                       # Scripts utilitários
│       ├── Constants.cs             # Definições fixas (tags, layers, cores)
│       └── Extensions.cs            # Funções auxiliares e genéricas
│
├── Scenes/                          # Cenas do jogo
│   ├── MainMenu.unity               # Menu principal
│   ├── Level_01.unity               # Fase 1
│   ├── Level_02.unity               # Fase 2 ...
│   └── Ending.unity                 # Tela final / créditos
│
├── Prefabs/                         # Objetos reutilizáveis (botões, plataformas, player)
├── Materials/                       # Materiais e shaders para cor e efeitos visuais
├── Audio/                           # Arquivos de música, voz e efeitos
├── Fonts/                           # Tipografias usadas na UI
└── Resources/                       # Assets carregados dinamicamente (opcional)
```

## 3. Metas de entrega
### Etapa 1. Protótipo básico