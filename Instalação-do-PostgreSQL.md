## Instalar o PostgreSQL

### Referências
http://www.postgresql.org/

### OBS.: É preciso ter instalado o pacote _curl_
#### No Debian ou Ubuntu

    sudo apt-get -y install curl

#### No CentOS

    sudo yum -y install curl

### O comando abaixo instala e configura o PostgreSQL nas distribuições Linux: Debian, Ubuntu e CentOS

    curl -sS http://prodigasistemas.github.io/scripts/install/postgresql/linux.sh | sudo bash