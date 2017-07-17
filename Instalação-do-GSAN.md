## Gestão de Serviços de Saneamento

### Distribuições Linux suportadas
![distribuições Linux suportadas](http://prodigasistemas.github.io/images/linux_support.png)

### Pré-requisitos
* 4GB de memória RAM
* 10GB de espaço em disco rígido 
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

##### Caso queira realizar a instalação automática, o comando abaixo baixa a receita do GSAN com todas suas dependências

    curl -sS https://prodigasistemas.github.io/ti/scripts/recipes/gsan/recipe.ti > recipe.ti

##### O comando abaixo instala o GSAN. Se o arquivo recipe.ti não for encontrado, será realizada a instalação manual

    curl -sS https://prodigasistemas.github.io/ti/scripts/menu/linux.sh | sudo bash

##### Depois de instalado e configurado, no navegador web, acesse o endereço abaixo (Informando o Login: admin e Senha: gcom ):

    http://[IP-DO-SERVIDOR]:8080/gsan