# 🧠 Détection de la Langue des Signes (ASL) – Deep Learning

##  Description du projet
Ce projet présente un **modèle de Deep Learning** permettant de **reconnaître les signes de la langue des signes américaine (ASL)** à partir d’images.  
L’objectif est de contribuer à l’**inclusion des personnes sourdes et malentendantes** en automatisant la traduction des signes en texte.

Le projet repose sur un seul **notebook Jupyter (`.ipynb`)** qui contient :
- la préparation du jeu de données,
- la conception des modèles,
- l’entraînement,
- et l’évaluation des performances.


##  Objectifs
- Construire un modèle capable de **reconnaître les lettres A–Z et chiffres 0–9** de la langue des signes.  
- Comparer les performances entre :
  - un **réseau de neurones convolutionnel (CNN)** personnalisé,  
  - et un **modèle pré-entraîné ResNet50** (transfer learning).  
- Obtenir une précision élevée tout en maintenant une exécution rapide et optimisée.


## Ouvrir le notebook

### Lancer sur Google Colab
Clique ici pour exécuter le projet directement dans Colab :  
[![Ouvrir dans Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/noura-aharran/SignLanguage_Detection_DL/blob/main/SignLanguage_Model.ipynb)


##  Jeu de données
- **Source :** [Kaggle – American Sign Language Dataset](https://www.kaggle.com/datasets/ayuraj/asl-dataset)  
- Contient des images représentant :
  - les **26 lettres (A–Z)**  
  - les **10 chiffres (0–9)**  
- Les données sont divisées en :
  - 80 % pour l’entraînement  
  - 10 % pour la validation  
  - 10 % pour le test  
