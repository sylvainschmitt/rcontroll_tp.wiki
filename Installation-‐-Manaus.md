Il s'agit d'une page wiki consacrée à l'installation de l'outil « rcontroll » pour les version de TROLL 3 et 4 dans le cadre de l'atelier sur la modélisation de la dynamique forestière à Manaus, Brésil. Pour tirer le meilleur parti de cet atelier pratique, vous aurez besoin des éléments suivants :
* R : un langage de programmation pour le calcul statistique et les graphiques
* Rstudio : un environnement de développement intégré pour R
* RTools : chaîne d'outils pour la compilation de package R à partir du code source sous Windows
* Initialisation de l'environnement R, c'est-à-dire tous les paquets nécessaires pour que le séminaire utilise ce projet avec R dans Rstudio
* rcontroll : pour utiliser TROLL 3
* rcontroll4 : pour utiliser TROLL 4
# R
Si vous ne l'avez pas encore, vous devrez installer le langage de programmation R. Vous pouvez le trouver ici : https://www.r-project.org/. Je vous recommande d'utiliser une version supérieure à 4.0.0.
# Rstudio
De même, si vous ne l'avez pas encore, je vous recommande d'utiliser R dans l'environnement de développement intégré RStudio. Vous pouvez trouver RStudio ici : https://posit.co/products/open-source/rstudio/.
# RTools
Pour l'installation de `rcontroll4` depuis son code source vous aurez besoin de RTools - une chaîne d'outils pour la compilation de package R. Vous pouvez trouver RTools ici : https://cran.r-project.org/bin/windows/Rtools/. :warning: Utilisez la version qui correspond à votre version de R.
Pour vérifier la bonne installation de RTools, dans R vous pouvez utiliser la commande suivante qui devrait résulter en la sortie `TRUE`.
```
pkgbuild::has_build_tools()
```
# Initialisation de l'environnement
Vous devez préparer l'environnement de travail dans R avec l'installation des packages suivants:
```
install.packages("tidyverse", "devtools")
```
:warning: Cette étape peut prendre un certain temps, car elle installe les packages R nécessaires au séminaire.
# rcontroll - TROLL 3
TROLL 3 est disponible directement à partir de la version de rcontroll disponible sur CRAN que vous pouvez installer avec la commande suivante : 
```
install.packages("rcontroll")
```
Pour vérifier qu'il s'est bien installé, chargez rcontroll et vérifiez la version de TROLL ainsi : 
```
library(rcontroll)
TROLL.version()
```
La version devrait être `"TROLL version 3.1.8"`.
# rcontroll4 - TROLL 4
TROLL 4 est disponible dans rcontroll4 depuis GitHub et nécessite RTools. Vous pouvez l'installer dans R avec la commande suivante : 
```
devtools::install_github("sylvainschmitt/rcontroll", ref = "TROLLV4")
```
Pour vérifier qu'il s'est bien installé, chargez rcontroll et vérifiez la version de TROLL ainsi : 
```
library(rcontroll4)
TROLL.version()
```
La version devrait être `"TROLL version 4.0.1"`.
# Conclusion
:warning: Cette étape peut prendre un certain temps.
Si tout s'est bien passé, félicitations :clap: !
:broken_heart: Sinon, n'hésitez pas à me contacter par e-mail (sylvain.m.schmitt@gmail.com).
De même, si vous ne l'avez pas encore, je vous recommande d'utiliser R dans l'environnement de développement intégré RStudio. Vous pouvez trouver RStudio ici : https://posit.co/products/open-source/rstudio/.

# RTools

Pour l'installation de `rcontroll4` depuis son code source vous aurez besoin de RTools - un chaîne d'outils pour la compilation de package R.  Vous pouvez trouver RTools ici : https://cran.r-project.org/bin/windows/Rtools/. :warning: Utilisez la version qui correspond à votre version de R.

Pour vérifier la bonne installation de RTools, dans R vous pouvez utiliser la commande suivant qui devrait résulter en la sortie `TRUE`.

```
pkgbuild::has_build_tools()
```

# Initialisation de l'environnement

Vous devez préparer l'environnement de travail dans R avec l'installation des packages suivants:

```
install.packages("tidyverse", "devtools")
```

:warning: Cette étape peut prendre un certain temps, car elle installe les packages R nécessaires au séminaire.

# rcontroll - TROLL 3

TROLL 3 est disponible directement à partir de la version de rcontroll disponible sur CRAN que vous pouvez installer avec la commande suivante : 

```
install.packages("rcontroll")
```

Pour vérifier qu'il s'est bien installé, chargez rcontroll et vérifier la version de TROLL ainsi : 

```
library(rcontroll)
TROLL.version()
```
La version devrait être `"TROLL version 3.1.8".

# rcontroll4 - TROLL 4

TROLL 4 est disponible dans rcontroll4 depuis GitHub et nécessite RTools. Vous pouvez l'installer dans R avec la commmande suivante : 

```
[install.packages("rcontroll")](devtools::install_github("sylvainschmitt/rcontroll", ref = "TROLLV4"))
```

Pour vérifier qu'il s'est bien installé, chargez rcontroll et vérifier la version de TROLL ainsi : 

```
library(rcontroll4)
TROLL.version()
```
La version devrait être `"TROLL version 4.0.1".

# Conclusion

:warning: Cette étape peut prendre un certain temps.

Si tout s'est bien passé, félicitations :clap: !

:broken_heart: Sinon, n'hésitez pas à me contacter par e-mail (sylvain.m.schmitt@gmail.com). 
