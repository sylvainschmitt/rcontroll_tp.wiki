Voici la version traduite en portugais brésilien :

---

Esta é uma página wiki dedicada à instalação da ferramenta « rcontroll » para as versões TROLL 3 e 4 no âmbito do workshop sobre modelagem da dinâmica florestal em Manaus, Brasil. Para aproveitar ao máximo este workshop prático, você precisará dos seguintes elementos:
* R : uma linguagem de programação para computação estatística e gráficos
* Rstudio : um ambiente de desenvolvimento integrado para R
* RTools : conjunto de ferramentas para compilação de pacotes R a partir do código fonte no Windows
* Inicialização do ambiente R, ou seja, todos os pacotes necessários para que o seminário utilize este projeto com R no Rstudio
* rcontroll : para usar o TROLL 3
* rcontroll4 : para usar o TROLL 4
# R
Se você ainda não tiver, precisará instalar a linguagem de programação R. Você pode encontrá-la aqui : https://www.r-project.org/. Recomendo usar uma versão superior a 4.0.0.
# Rstudio
Da mesma forma, se você ainda não tiver, recomendo usar o R no ambiente de desenvolvimento integrado RStudio. Você pode encontrar o RStudio aqui : https://posit.co/products/open-source/rstudio/.
# RTools
Para a instalação do `rcontroll4` a partir do seu código fonte, você precisará do RTools - um conjunto de ferramentas para compilação de pacotes R. Você pode encontrar o RTools aqui : https://cran.r-project.org/bin/windows/Rtools/. :warning: Use a versão que corresponde à sua versão do R.
Para verificar a correta instalação do RTools, no R você pode usar o seguinte comando, que deverá retornar `TRUE`.
```
pkgbuild::has_build_tools()
```
# Inicialização do ambiente
Você deve preparar o ambiente de trabalho no R com a instalação dos seguintes pacotes:
```
install.packages("tidyverse", "devtools")
```
:warning: Esta etapa pode levar algum tempo, pois instala os pacotes R necessários para o seminário.
# rcontroll - TROLL 3
O TROLL 3 está disponível diretamente a partir da versão do rcontroll disponível no CRAN, que você pode instalar com o seguinte comando :
```
install.packages("rcontroll")
```
Para verificar se foi instalado corretamente, carregue o rcontroll e verifique a versão do TROLL assim :
```
library(rcontroll)
TROLL.version()
```
A versão deve ser `"TROLL version 3.1.8"`.
# rcontroll4 - TROLL 4
O TROLL 4 está disponível no rcontroll4 a partir do GitHub e requer o RTools. Você pode instalá-lo no R com o seguinte comando :
```
devtools::install_github("sylvainschmitt/rcontroll", ref = "TROLLV4")
```
Para verificar se foi instalado corretamente, carregue o rcontroll e verifique a versão do TROLL assim :
```
library(rcontroll4)
TROLL.version()
```
A versão deve ser `"TROLL version 4.0.1"`.
# Conclusão
:warning: Esta etapa pode levar algum tempo.
Se tudo correu bem, parabéns :clap: !
:broken_heart: Caso contrário, não hesite em me contatar por e-mail (sylvain.m.schmitt@gmail.com).