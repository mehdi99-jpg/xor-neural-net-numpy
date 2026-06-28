# Mini Réseau de Neurones avec Python et NumPy

**Réalisé par : HYNDI ELMEHDI**

---

## Description du Projet

Ce projet consiste à concevoir, implémenter et analyser un mini réseau de neurones multicouche à partir de zéro en utilisant uniquement **NumPy** et **Matplotlib**, afin de comprendre les principes fondamentaux de l'apprentissage profond.

Le réseau implémenté est de type **2 → 3 → 1** (2 entrées, 3 neurones cachés, 1 sortie) et est entraîné pour résoudre le problème classique du **XOR** — un problème non linéairement séparable qui ne peut pas être résolu par un simple modèle linéaire.

---

---

## Objectifs Pédagogiques

À l'issue de ce TP, l'étudiant est capable de :

- **Implémenter** les fonctions d'activation (ReLU, Sigmoid, Tanh, Leaky ReLU, Softplus, ELU) et leurs dérivées.
- **Manipuler** les produits matriciels NumPy et comprendre les dimensions (shapes) des matrices.
- **Implémenter** un réseau de neurones de type 2 → 3 → 1 avec propagation avant et rétropropagation.
- **Entraîner** le modèle pour apprendre la fonction logique XOR.
- **Étudier l'influence** du taux d'apprentissage, du nombre de neurones cachés et du choix de la fonction d'activation.
- **Évaluer** le modèle avec les métriques de classification : Accuracy, Precision, Recall, F1-Score, Matrice de confusion et Courbe ROC / AUC.
- **Analyser** l'effet du bruit dans les données sur les performances du modèle.

---

## Contenu du Notebook

### Partie A — Fonctions d'Activation
- Implémentation de 6 fonctions d'activation avec leurs dérivées.
- Tracé comparatif sur une même figure.
- Grille de sous-figures 2×2 et 3×2.
- Fonction réutilisable `sub_tracer(rows, cols)`.

### Partie B — Mini Réseau de Neurones pour XOR
- Préparation et visualisation du dataset XOR.
- Initialisation des paramètres (W1, b1, W2, b2).
- Propagation avant (Forward Pass).
- Fonction de perte MSE (Mean Squared Error).
- Rétropropagation (Backpropagation) complète avec calcul des gradients.
- Boucle d'entraînement avec descente de gradient.
- Courbe de convergence de la perte.

### Partie B-bis — Étude des Hyperparamètres
- Influence du **taux d'apprentissage** (η = 0.01, 0.1, 0.5, 1.0, 2.0).
- Influence du **nombre de neurones cachés** (1, 2, 3, 5, 8).
- Influence du **choix de la fonction d'activation** (Tanh, ReLU, Leaky ReLU).

### Partie C — Évaluation sur Dataset Bruité
- Génération d'un dataset XOR bruité (bruit gaussien + inversion de labels).
- Séparation Train / Test (80% / 20%).
- Entraînement et prédiction sur l'ensemble de test.
- Matrice de confusion (TP, TN, FP, FN) avec heatmap.
- Métriques : Accuracy, Precision, Recall, F1-Score.
- Courbe ROC et calcul de l'AUC.

---

## Pré-requis

- **Python** 3.x
- **Bibliothèques** : `numpy`, `matplotlib`, `scipy`

### Installation des dépendances

```bash
pip install numpy matplotlib scipy notebook
```

## Exécution

```bash
jupyter notebook mini_neural_net.ipynb
```



## Auteur

**HYNDI ELMEHDI**

Travaux Pratiques — Implémentation d'un Mini Réseau de Neurones avec NumPy
