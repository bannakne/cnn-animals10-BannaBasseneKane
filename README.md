# Classification d'images Animals-10 avec les CNN et ResNet-18

## 1. Présentation du projet

Ce projet consiste à développer et comparer deux approches
d'apprentissage profond pour la classification d'images animales
à partir du jeu de données Animals-10.

Deux architectures sont étudiées :
- Un CNN personnalisé entraîné from scratch.
- ResNet-18 préentraîné sur ImageNet et adapté à dix classes.

## 2. Jeu de données

Le dataset Animals-10 contient dix catégories animales :

- Cane
- Cavallo
- Elefante
- Farfalla
- Gallina
- Gatto
- Mucca
- Pecora
- Ragno
- Scoiattolo

Le jeu de données comprend 26 179 images accessibles.

La répartition utilisée est :
- Entraînement : 70 %
- Validation : 15 %
- Test : 15 %

La graine aléatoire utilisée est 42.

## 3. Architectures

### CNN personnalisé

Le CNN comprend quatre blocs convolutifs avec :
- Convolutions
- Batch Normalization
- ReLU
- Max Pooling

Une couche de Dropout et une couche linéaire assurent
la classification finale.

Nombre de paramètres entraînables : 391 946.

### ResNet-18

ResNet-18 utilise des poids préentraînés sur ImageNet.
Sa couche finale est remplacée par une couche adaptée
à la classification des dix classes Animals-10.

Nombre de paramètres entraînables : 11 181 642.

## 4. Expériences

Quatre configurations ont été comparées :

| Modèle | Optimiseur | Learning rate |
|---|---|---:|
| CNN | SGD (momentum 0.9) | 0.01 |
| CNN | Adam | 0.001 |
| ResNet-18 | SGD (momentum 0.9) | 0.001 |
| ResNet-18 | Adam | 0.0001 |

Chaque expérience a été entraînée pendant 15 époques au maximum.

## 5. Résultats

Les deux modèles retenus selon le F1-score macro de validation
sont CNN + Adam et ResNet-18 + SGD.

Résultats actuels sur le jeu de test :

| Métrique | CNN + Adam | ResNet-18 + SGD |
|---|---:|---:|
| Accuracy | 69.90 % | 99.11 % |
| Précision macro | 71.34 % | 99.09 % |
| Rappel macro | 66.33 % | 98.99 % |
| F1 macro | 66.67 % | 99.04 % |

ResNet-18 + SGD obtient les meilleures performances.

## 6. Analyse des erreurs

Les matrices de confusion et les rapports par classe
permettent d'étudier les erreurs de classification.

Le CNN personnalisé présente davantage de difficultés
sur certaines classes, notamment les chats.

ResNet-18 obtient des performances plus homogènes
sur les dix catégories.

## 7. Environnement technique

- Python
- PyTorch
- Torchvision
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Google Colab

Les entraînements ont été réalisés sur GPU Tesla T4.
Les durées rapportées sont d'environ 20 minutes par expérience.

## 8. Limites

Les expériences ont été réalisées avec une seule graine
et une seule partition du jeu de données.

Les historiques détaillés par époque n'ont pas été conservés
après la réinitialisation de l'environnement Colab.
Les courbes d'apprentissage ne sont donc pas présentées.

Une vérification complémentaire de la reproductibilité
des résultats de test reste nécessaire.

## 9. Structure du projet

```text
Projet_Animals10_Banna/
├── artifacts/
│   ├── class_to_idx.json
│   └── split.csv
├── checkpoints/
├── results/
├── README.md
├── requirements.txt
└── .gitignore
```

Les données et les checkpoints ne sont pas destinés
à être publiés directement sur GitHub.

## 10. Reproductibilité

Le notebook principal contient les étapes de préparation
des données, de construction des architectures,
d'entraînement et d'évaluation.

Les dépendances sont indiquées dans requirements.txt.

## 11. Licence

À définir selon les conditions de redistribution du dataset
et des composants utilisés.