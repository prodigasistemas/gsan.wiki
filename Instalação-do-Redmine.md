# Redmine - Gestão de projetos
http://www.redmine.org

## Instalar o interpretador da linguagem Ruby
[Página da wiki](https://github.com/prodigasistemas/gsan/wiki/Instala%C3%A7%C3%A3o-do-Ruby)

## Instalar o servidor web Nginx
[Página da wiki](https://github.com/prodigasistemas/gsan/wiki/Instala%C3%A7%C3%A3o-do-Ngnix)

## Instalar o banco de dados MySQL
[Página da wiki](https://github.com/prodigasistemas/gsan/wiki/Instala%C3%A7%C3%A3o-do-MySQL)

### OBS.: É preciso ter instalado o pacote _curl_
#### No Debian ou Ubuntu

    sudo apt-get -y install curl

#### No CentOS

    sudo yum -y install curl

### O comando abaixo instala o Redmine nas distribuições Linux: Debian, Ubuntu e CentOS

    curl -sS http://prodigasistemas.github.io/scripts/install/redmine/linux.sh | sudo bash

## Testar a instalação

    cd /opt/redmine

    bundle exec rails server -e production -b [ip-do-servidor]

**no navegador, acessar: http://[ip-do-servidor]:3000/**
    
    login: admin
    senha: admin