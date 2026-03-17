Esta é uma página wiki dedicada à instalação da ferramenta "rcontroll" para o modelo TROLL no âmbito do workshop sobre modelagem da dinâmica florestal em Manaus, Brasil. Para aproveitar ao máximo este workshop prático, você precisará dos seguintes elementos:

* R : uma linguagem de programação para computação estatística e geração de gráficos
* Rstudio : um ambiente de desenvolvimento integrado para R
* Inicialização do ambiente R, ou seja, todos os pacotes necessários para que o seminário utilize este projeto com R no Rstudio
* rcontroll : para utilizar o TROLL

# R

Se você ainda não o possui, será necessário instalar a linguagem de programação R. Você pode encontrá-la aqui: https://www.r-project.org/. Recomendo utilizar uma versão superior a 4.0.0.

# Rstudio

Da mesma forma, se você ainda não o possui, recomendo utilizar o R no ambiente de desenvolvimento integrado RStudio. Você pode encontrar o RStudio aqui: https://posit.co/products/open-source/rstudio/.

# Inicialização do ambiente

Você deve preparar o ambiente de trabalho no R com a instalação dos seguintes pacotes:

```
install.packages("tidyverse")
```

:warning: Esta etapa pode levar algum tempo, pois instala os pacotes R necessários para o seminário.

# rcontroll

O TROLL está disponível diretamente a partir da versão do rcontroll disponível no CRAN, que você pode instalar com o seguinte comando:

```
install.packages("rcontroll")
```

Para verificar que a instalação foi realizada com sucesso, carregue o rcontroll e verifique a versão do TROLL da seguinte forma:

```
library(rcontroll)
TROLL.version()
```

A versão deverá ser `"TROLL version 3.1.8"`.

# Conclusão

Se tudo correu bem, parabéns :clap: !

:broken_heart: Caso contrário, não hesite em entrar em contato comigo por e-mail (sylvain.m.schmitt@gmail.com).
