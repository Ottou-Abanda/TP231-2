# Gestion de Listes Doublement Chaînées Circulaires

## 📋 Description
Ce programme en langage C implémente une **liste doublement chaînée circulaire** avec des opérations d'insertion en tête et en queue. La structure permet un parcours bidirectionnel infini grâce à sa nature circulaire.

## 🏗️ Structure de Données

```c
typedef struct cellule{
    int val;
    struct cellule* next;
    struct cellule* pre;
} cellule;
```

**Caractéristiques de la structure :**
- `val` : Valeur entière stockée dans la cellule
- `next` : Pointeur vers la cellule suivante
- `pre` : Pointeur vers la cellule précédente

## 🔧 Fonctions Disponibles

### 1. **Insertion en Tête** - `insert_tete(cellule** liste, int v)`
```c
void insert_tete(cellule** liste, int v);
```
**Description :** Insère un nouvel élément au début de la liste.

**Comportement :**
- Crée une nouvelle cellule avec la valeur `v`
- Si liste vide : la cellule pointe vers elle-même
- Si liste non vide : insère avant la tête actuelle
- Met à jour la tête de liste

**Complexité :** O(1)

### 2. **Insertion en Queue** - `insert_queue(cellule** liste, int v)`
```c
void insert_queue(cellule** liste, int v);
```
**Description :** Insère un nouvel élément à la fin de la liste.

**Comportement :**
- Crée une nouvelle cellule avec la valeur `v`
- Si liste vide : la cellule pointe vers elle-même
- Si liste non vide : insère après le dernier élément
- Ne modifie pas la tête de liste

**Complexité :** O(1)

### 3. **Affichage** - `afficher_liste(cellule* liste)`
```c
void afficher_liste(cellule* liste);
```
**Description :** Affiche tous les éléments de la liste dans l'ordre.

**Comportement :**
- Affiche "Liste vide" si la liste est vide
- Parcourt la liste depuis la tête jusqu'au retour à la tête
- Format : `Liste : valeur1 valeur2 valeur3 ...`

### 4. **Nettoyage Mémoire** - `liberer_liste(cellule** liste)`
```c
void liberer_liste(cellule** liste);
```
**Description :** Libère toute la mémoire allouée pour la liste.

**Comportement :**
- Parcourt toute la liste et libère chaque cellule
- Réinitialise le pointeur de liste à `NULL`
- Évite les fuites de mémoire

## 🔄 Comportement Circulaire

**Dans une liste doublement chaînée circulaire :**
- Le `next` du dernier élément pointe vers le premier
- Le `pre` du premier élément pointe vers le dernier
- Aucun pointeur n'est jamais `NULL` (sauf la liste elle-même quand vide)

**Exemple visuel :**
```
[Tête] ←→ [Élément2] ←→ [Élément3] ←→ [Queue]
   ↑                                      ↓
   └──────────────────────────────────────┘
```

## 💡 Avantages de cette Implémentation

1. **Accès rapide** aux deux extrémités (tête et queue)
2. **Parcours bidirectionnel** possible
3. **Insertions efficaces** en O(1) aux deux extrémités
4. **Pas de conditions spéciales** pour les bords
5. **Parcours infini** possible sans erreur de segmentation

## 🚀 Utilisation Typique

```c
#include "liste_circulaire.h"

int main() {
    cellule* ma_liste = NULL;
    
    // Insertions
    insert_tete(&ma_liste, 10);  // Liste : 10
    insert_queue(&ma_liste, 20); // Liste : 10 20
    insert_tete(&ma_liste, 5);   // Liste : 5 10 20
    
    // Affichage
    afficher_liste(ma_liste);    // Affiche: Liste : 5 10 20
    
    // Nettoyage
    liberer_liste(&ma_liste);
    
    return 0;
}
```

## 📝 Notes d'Implémentation

- **Gestion mémoire** : Toujours appeler `liberer_liste()` après utilisation
- **Liste vide** : Le pointeur de liste est `NULL` quand vide
- **Circularité** : Maintien automatique par les fonctions d'insertion
- **Robustesse** : Gestion des cas limites (liste vide, un seul élément)

## 🔍 Complexités

| Opération | Complexité | Description |
|-----------|------------|-------------|
| Insertion tête | O(1) | Constant |
| Insertion queue | O(1) | Constant |
| Affichage | O(n) | Linéaire |
| Libération | O(n) | Linéaire |

Ce code fournit une implémentation robuste et efficace des listes doublement chaînées circulaires, idéale pour les applications nécessitant un accès fréquent aux deux extrémités de la liste.
