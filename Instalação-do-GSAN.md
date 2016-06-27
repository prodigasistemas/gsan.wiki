## Gestão de Serviços de Saneamento

### Distribuições Linux suportadas
![distribuições Linux suportadas](http://prodigasistemas.github.io/images/linux_support.png)

### Pré-requisitos
* [Java JDK 6](https://github.com/prodigasistemas/gsan/wiki/Instala%C3%A7%C3%A3o-do-Java#openjdk-6)
* [PostgreSQL 9](https://github.com/prodigasistemas/gsan/wiki/Instala%C3%A7%C3%A3o-do-PostgreSQL)
* Migração de Dados
  * [Instalar](https://github.com/prodigasistemas/gsan/wiki/Criando-Migra%C3%A7%C3%B5es-na-Base-de-Dados#instalar-pelo-console-do-linux)
  * [Executar](https://github.com/prodigasistemas/gsan-migracoes)
* [JBoss 4](https://github.com/prodigasistemas/gsan/wiki/Instala%C3%A7%C3%A3o-do-JBoss)

### OBS.: É preciso ter instalado o pacote _curl_
#### No Debian ou Ubuntu

    sudo apt-get -y install curl

#### No CentOS

    sudo yum -y install curl

### Os comandos abaixo baixam a receita e instalam o GSAN com todas as dependências

    curl -sS prodigasistemas.github.io/scripts/recipes/gsan/recipe.ti > recipe.ti

    curl -sS http://prodigasistemas.github.io/scripts/install/gsan/linux.sh | sudo bash