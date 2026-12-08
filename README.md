# Tours de Hanoï

Résolution animée du problème des tours de Hanoï, avec Pygame, pour **n'importe quel nombre de disques et de tiges**.

- **3 tiges** : algorithme récursif classique, en 2ⁿ − 1 déplacements.
- **4 tiges ou plus** : algorithme de **Frame-Stewart**, qui cherche le meilleur découpage des disques entre les tiges intermédiaires pour réduire le nombre de déplacements.
- **Interface** : un menu pour choisir le nombre de tiges et de disques, puis la solution jouée déplacement par déplacement, avec musique et son à chaque coup.

## Lancer

```bash
pip install pygame
python main.py
```

## Organisation

| Fichier | Rôle |
|---|---|
| `solve.py` | Calcul de la suite de déplacements (récursif et Frame-Stewart) |
| `display/menu_graphics.py` | Menu de choix des tiges et des disques |
| `display/graphics.py` | Animation de la résolution |
| `main.py` | Point d'entrée |

Projet d'école réalisé à La Plateforme_ (Marseille).
