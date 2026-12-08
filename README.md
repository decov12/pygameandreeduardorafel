# Dog Cross 🐶🚗

Jogo em Python e Pygame inspirado em Crossy Road: o jogador controla um cachorro que atravessa ruas, trilhos e gramados desviando de carros e trens.

Projeto em equipe: André Tostes, Eduardo Alba e Rafael Penhas.

**Vídeo explicativo:** https://youtu.be/cnGQBI-Jevw

## Funcionalidades

- Geração contínua e aleatória de terrenos, com regras para limitar sequências perigosas
- Colisões com áreas de contato (hitboxes) para carros e trens
- Pontuação por avanço e fim de jogo por inatividade (6 segundos)
- Telas de início e de fim de jogo, música e efeitos sonoros

## Organização

| Arquivo | Responsabilidade |
| --- | --- |
| `main.py` | Inicialização e fluxo entre as telas |
| `funcoes.py` | Lógica da partida |
| `classes.py` | Sprites: jogador, carro, trem e cenário |
| `config.py` | Constantes |
| `assets.py` | Carregamento de imagens e sons |
| `init_screen.py`, `final_screen.py` | Telas de início e fim |

## Como executar

Requer Python 3.8+.

```bash
pip install pygame
python main.py
```

## Controles

| Tecla | Ação |
| --- | --- |
| Setas | Mover o cachorro |
| Espaço | Iniciar |
| R | Reiniciar após o fim de jogo |
| Esc | Sair |

## Créditos

- Música: *Bit Quest*, de Kevin MacLeod
- Imagens isométricas geradas com IA (DALL·E) e editadas manualmente
- Demais recursos: [OpenGameArt](https://opengameart.org) e [Kenney](https://kenney.nl/assets)
