## Servidor de Banco de Dados

### Distribuições Linux suportadas
![distribuições Linux suportadas](http://prodigasistemas.github.io/ti/images/linux_support.png)

### Referências
http://www.postgresql.org/

### OBS.: É preciso ter instalado o pacote _curl_
#### No Debian ou Ubuntu

    sudo apt-get -y install curl

#### No CentOS

    sudo yum -y install curl

### O comando abaixo instala e configura o PostgreSQL

    curl -sS https://prodigasistemas.github.io/ti/scripts/install/postgresql/linux.sh | sudo bash