Il s'agit d'une page wiki consacrée à l'installation de l'outil « rcontroll » pour le modèle TROLL dans le cadre de l'atelier sur la modélisation de la dynamique forestière à Manaus, Brésil. Pour tirer le meilleur parti de cet atelier pratique, vous aurez besoin des éléments suivants :

* R : un langage de programmation pour le calcul statistique et les graphiques
* Rstudio : un environnement de développement intégré pour R
* Initialisation de l'environnement R, c'est-à-dire tous les paquets nécessaires pour que le séminaire utilise ce projet avec R dans Rstudio
* rcontroll : pour utiliser TROLL

# R

Si vous ne l'avez pas encore, vous devrez installer le langage de programmation R. Vous pouvez le trouver ici : https://www.r-project.org/. Je vous recommande d'utiliser une version supérieure à 4.0.0.

# Rstudio

De même, si vous ne l'avez pas encore, je vous recommande d'utiliser R dans l'environnement de développement intégré RStudio. Vous pouvez trouver RStudio ici : https://posit.co/products/open-source/rstudio/.

# Initialisation de l'environnement

Vous devez préparer l'environnement de travail dans R avec l'installation des packages suivants:

```
install.packages("tidyverse")
```

:warning: Cette étape peut prendre un certain temps, car elle installe les packages R nécessaires au séminaire.

# rcontroll

TROLL est disponible directement à partir de la version de rcontroll disponible sur CRAN que vous pouvez installer avec la commande suivante : 

```
install.packages("rcontroll")
```

Pour vérifier qu'il s'est bien installé, chargez rcontroll et vérifiez la version de TROLL ainsi : 

```
library(rcontroll)
TROLL.version()
```

La version devrait être `"TROLL version 3.1.8"`.

# Conclusion

Si tout s'est bien passé, félicitations :clap: !

:broken_heart: Sinon, n'hésitez pas à me contacter par e-mail (sylvain.m.schmitt@gmail.com).
