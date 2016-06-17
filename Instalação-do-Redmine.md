# Redmine - Gestão de projetos
http://www.redmine.org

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