# Ultimate Tic-Tac-Toe Pokémon

Jeu de stratégie au tour par tour combiné à des combats Pokémon (decks de 60 Pokémon par défaut, gestion des types, vitesse et attaques), avec un agent **Monte Carlo Tree Search (`MCTS.py`)** et un mode de simulation **IA MCTS vs IA aléatoire (`modelisation.py`)** à 300 itérations.

## Modes de jeu

* **Joueur vs Joueur** : affrontement local sur grille avec résolution des combats.
* **Joueur vs IA** : partie contre une IA basée sur Monte Carlo Tree Search (`MCTS.py`).
* **IA vs aléatoire** : simulation de parties (10 par défaut) opposant l'IA MCTS (300 itérations) à un joueur aléatoire pour évaluer son efficacité empirique.

## Installation et lancement

```bash
git clone [https://github.com/bordaelorien/projet-pokemon.git](https://github.com/bordaelorien/projet-pokemon.git)
cd projet-pokemon
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python3 main.py

