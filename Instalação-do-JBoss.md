## Servidor de Aplicações Java

### Distribuições Linux suportadas
![distribuições Linux suportadas](http://prodigasistemas.github.io/ti/images/linux_support.png)

### Referências 
https://www.jboss.org/

http://wildfly.org/

### Requisitos
* 10 GB de espaço em Disco Rígido
* 4 GB de memória RAM
* Java JDK 6 para JBoss 4
* Java JDK 8 para Wildfly 8

### OBS.: É preciso ter instalado o pacote _curl_
#### No Debian ou Ubuntu

    sudo apt-get -y install curl

#### No CentOS

    sudo yum -y install curl

### O comando abaixo instala o JBoss ou Wildfly

    curl -sS https://prodigasistemas.github.io/ti/scripts/install/jboss/linux.sh | sudo bash

### Testar o JBoss
**no navegador, acesse: [ip-do-servidor]:8080**