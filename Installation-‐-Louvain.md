Il s'agit d'une page wiki consacrée à l'installation pour le séminaire « rcontroll ». Pour tirer le meilleur parti de cet atelier pratique, vous aurez besoin des éléments suivants :

* R : un langage de programmation pour le calcul statistique et les graphiques
* Rstudio : un environnement de développement intégré pour R
* Git : un système de contrôle de version distribué qui suit les modifications apportées à n'importe quel ensemble de fichiers informatiques
* Clone du projet : une copie du contenu de ce séminaire
* Initialisation de l'environnement R, c'est-à-dire tous les paquets nécessaires pour que le séminaire utilise ce projet avec R dans Rstudio
* Test : pour confirmer que l'installation a été effectuée correctement

# R

Si vous ne l'avez pas encore, vous devrez installer le langage de programmation R. Vous pouvez le trouver ici : https://www.r-project.org/. Je vous recommande d'utiliser une version supérieure à 4.0.0.

# Rstudio

De même, si vous ne l'avez pas encore, je vous recommande d'utiliser R dans l'environnement de développement intégré RStudio. Vous pouvez trouver RStudio ici : https://posit.co/products/open-source/rstudio/.

# Git 

Vous aurez besoin d'une installation locale de Git sur votre ordinateur. Vous pouvez télécharger et installer Git sur https://git-scm.com/downloads/win.

# Clone du projet

Commencez par ouvrir Rstudio :

![image](https://github.com/user-attachments/assets/36be17cc-9d7f-4b25-834e-a7ea35f1d682)

Ensuite, allez dans « File » et « New Project... » :

![image](https://github.com/user-attachments/assets/76d5560d-6cd2-448f-a2f8-7cdfceab8240)
Sélectionnez « Git » :

![image](https://github.com/user-attachments/assets/699165fe-163b-4504-936f-afb0a188f5a0)

Saisissez l'adresse suivante pour le projet « https://github.com/sylvainschmitt/rcontroll_tp » et choisissez le dossier de destination :

![image](https://github.com/user-attachments/assets/afa06911-cf0a-4ec9-9b99-9e03a0911e15)

Créez ensuite le projet. Félicitations :clap:, vous avez presque terminé !

# Initialisation de l'environnement

Vous devez préparer l'environnement de travail dans R :

```
install.packages("dplyr", "tidyr", "ggplot2", "rcontroll")
```

:warning: Cette étape peut prendre un certain temps, car elle installe les packages R nécessaires au séminaire.

# Test

Pour vérifier que tout est prêt, vous pouvez compiler la présentation. Pour ce faire, ouvrez le fichier `tp.qmd` dans Rstudio :

![image](https://github.com/user-attachments/assets/5dc93dd3-c9da-4c03-99f3-7565c4c530dd)

Cliquez ensuite sur le bouton « render » ou utilisez le raccourci clavier CTRL + SHIFT + K :

![image](https://github.com/user-attachments/assets/25e39164-6717-40bd-b5bb-4bb82ed17226)

:warning: Cette étape peut prendre un certain temps.

Si tout s'est bien passé, félicitations :clap: !

:broken_heart: Sinon, n'hésitez pas à me contacter par e-mail. 
