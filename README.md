# Tours de Hanoï · Tower of Hanoi

🇫🇷 [Français](#français) · 🇬🇧 [English](#english)

## Français

Résolution animée du problème des tours de Hanoï, avec Pygame, pour **n'importe quel nombre de disques et de tiges**.

- **3 tiges** : algorithme récursif classique, en 2ⁿ − 1 déplacements.
- **4 tiges ou plus** : algorithme de **Frame-Stewart**, qui cherche le meilleur découpage des disques entre les tiges intermédiaires pour réduire le nombre de déplacements.
- **Interface** : un menu pour choisir le nombre de tiges et de disques, puis la solution jouée déplacement par déplacement, avec musique et son à chaque coup.

### Lancer

```bash
pip install pygame
python main.py
```

### Organisation

| Fichier | Rôle |
|---|---|
| `solve.py` | Calcul de la suite de déplacements (récursif et Frame-Stewart) |
| `display/menu_graphics.py` | Menu de choix des tiges et des disques |
| `display/graphics.py` | Animation de la résolution |
| `main.py` | Point d'entrée |

Projet d'école réalisé à La Plateforme_ (Marseille).

## English

Animated solver for the Tower of Hanoi puzzle, built with Pygame, for **any number of disks and pegs**.

- **3 pegs**: the classic recursive algorithm, in 2ⁿ − 1 moves.
- **4 pegs or more**: the **Frame-Stewart** algorithm, which looks for the best way to split the disks across the intermediate pegs to reduce the number of moves.
- **Interface**: a menu to choose the number of pegs and disks, then the solution played move by move, with music and a sound on each move.

### Run

```bash
pip install pygame
python main.py
```

### Structure

| File | Role |
|---|---|
| `solve.py` | Computes the sequence of moves (recursive and Frame-Stewart) |
| `display/menu_graphics.py` | Menu to choose pegs and disks |
| `display/graphics.py` | Animation of the solution |
| `main.py` | Entry point |

School project at La Plateforme_ (Marseille).
