# Emre POO — Entraînement au C++

Bienvenue dans **Emre POO** ! Ce projet sert à apprendre et pratiquer le C++ progressivement.

## Organisation

- `src/main.cpp` : programme principal.
- `exercices/` : exercices indépendants à compléter.
- `CMakeLists.txt` : configuration pour compiler avec CMake.

## Parcours conseillé

1. Variables, types et affichage
2. Conditions (`if`, `else`) et boucles (`for`, `while`)
3. Fonctions
4. Tableaux et `std::vector`
5. `struct` et classes
6. Constructeurs, encapsulation et méthodes
7. Héritage et polymorphisme
8. Petits projets pratiques

## Compiler

Avec un compilateur C++ récent :

```bash
g++ -std=c++17 -Wall -Wextra -pedantic src/main.cpp -o emre-poo
./emre-poo
```

Ou avec CMake :

```bash
cmake -S . -B build
cmake --build build
```

## Notre méthode de travail

Pour chaque séance :
1. Lire la notion avec un exemple simple.
2. Faire l'exercice sans regarder la correction.
3. Compiler et tester le programme.
4. Corriger les erreurs et expliquer ce que fait le code.

**Règle importante :** on avance étape par étape. Le but est de comprendre le code, pas seulement de le recopier.
