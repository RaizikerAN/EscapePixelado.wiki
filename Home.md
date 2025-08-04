# **Documentação do Projeto: Pixel Escape em Python com Pygame**
## 1. Visão Geral
**Tecnologia Utilizada:** Python + Pygame
**Descrição:** O projeto visa consolidar os aprendizados de classes, objetos, herança, encapsulamento e polimorfismo, além de integrar bibliotecas externas como Pygame para interface gráfica e outras.
**Objetivo:** Desenvolver um jogo 2D utilizando Python, aplicando os conceitos de Programação Orientada a Objetos (POO).
***
## 2. Descrição Detalhada do Projeto

### O que é Pixel Escape?
O jogo consiste em controlar um personagem em um mapa labiríntico, fugindo de inimigos e superando obstáculos até encontrar a saída. O jogo possui menu principal, sons, HUD, movimentação fluida, colisões e pelo menos um comando de voz (ex.: "sair" para encerrar o jogo).

### 2.1 Funcionalidades Principais

* **Moto do Jogo:**

  * Sistema de movimentação (esquerda, direita, cima e baixo) com colisões.
  * IA simples para os inimigos.

* **Interface Gráfica**

  * Menu principal com as opções: PLay, Quit.
  * Interface visual completa (HUD com barra de vida).

* **Extras:**

  * Sons de fundo e efeitos sonoros.
  * Implementação de comando de voz simples.

### 2.2 Arquitetura do Código (03/08/25)
`EscapePixelado/                                                                                                     ├── assets/                                                                                                                                                                                                               
├── classes/                                                                                                          
|   ├── player.py                                                                                                     
|   ├── fase1.py                                                                                                       
|   ├── menu.py                                                                                                                                                                                                            
├── main.py                                                                                                                                                                                                                                                                                                                      
└── requeriments.txt`

## 3. Etapas de Entrega (Cronograma Detalhado)
### *Tempo não fixo
### Etapa 1: Protótipo básico (concluído)
* Configuração do ambiente (Python 3.12+, Pygame 2.5+).
* Estrutura inicial do projeto (módulos principais).
* Janela do jogo (resolução, título, fundo).
* Loop principal funcionando (jogo abre e fecha corretamente).
* Sistema de cenas (Menu, Jogo).

### Etapa 2: Sistema de Jogador (concluído)
* Classe Player (movimentação, sprites, colisão básica).
* Representação do personagem na tela.
* Mapear controles (setas ou WASD).
* Primeiros testes.

### Etapa 3: Cenário e Colisão (concluído)
* Sistema de mapa.
* Sistema de colisão eficiente com o cenário.
* Testar colisões e mapas.

### Etapa 4: Inimigos e IA simples
* Classe Enemy.
* Movimento simples (seguir o jogador, patrulhar ou aleatório).
* Sistema de vida ou condição de derrota se encostar no inimigo.
* Equilíbrio: o inimigo não pode ser impossível, nem inútil.

### Etapa 5: Sprites e Animações
* Sprites de cenário, menu e afins.
* Sprite do jogador e dos inimigos.
* Animações de movimento e ataque (jogador/inimigo).

### Etapa 6: HUD, Interface, Sons e Música
* Barra de vida.
* Ícones (se houver itens ou power-ups).
* Tela de Game Over e Tela de Vitória.
* Música de fundo no menu e no jogo.
* Efeitos sonoros (andar, colisão, vitória, derrota, clique de botões).

### Etapa 7: Comando de Voz
* Sistema para escutar o microfone
* Comando básico como: "Sair": Fecha o jogo ; ou "menu": Volta para o menu.
* Verificar funcionamento em diferentes ambientes (testar com ruído, voz baixa, etc.).

### Etapa 8: Testes Finais e polimento
* Bugs (travamentos, colisões quebradas, IA maluca).
* Ajustar dificuldades, velocidade, som, volume.
* Melhorar sprites (depende).
* Verificar comandos de voz e menus.

## 4 Requisitos técnicos
### 4.1 Exemplo de dependências(requeriments.txt)
* pygame==2.5.2
