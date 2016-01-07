# Jenkins - Servidor de Integração Contínua
http://www.desenvolvimentoagil.com.br/xp/praticas/integracao

https://wiki.jenkins-ci.org/display/JENKINS/Installing+Jenkins+on+Ubuntu

## Instalar as JDKs
### OpenJDK 7
    sudo apt-get install openjdk-7-jdk

### JDK6 da Oracle
http://www.oracle.com/technetwork/java/javase/downloads/java-archive-downloads-javase6-419409.html#jdk-6u45-oth-JPR

Download no computador local

    scp jdk-6u45-linux-x64.bin <usuario@ip-do-servidor>:~

    ssh <usuario@ip-do-servidor>

    bash jdk-6u45-linux-x64.bin

    sudo mv jdk1.6.0_45/ /usr/lib/jvm

    sudo chown -R root:root /usr/lib/jvm/jdk1.6.0_45/

    sudo ln -s /usr/lib/jvm/jdk1.6.0_45/ /usr/lib/jvm/java-6

### JDK8 da Oracle
http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html

Download no computador local

    scp jdk-8u60-linux-x64.tar.gz <usuario@ip-do-servidor>:~

    ssh <usuario@ip-do-servidor>

    tar -xvzf jdk-8u60-linux-x64.tar.gz

    sudo mv jdk1.8.0_60/ /usr/lib/jvm

    sudo chown -R root:root /usr/lib/jvm/jdk1.8.0_60/

    sudo ln -s /usr/lib/jvm/jdk1.8.0_60/ /usr/lib/jvm/java-8

## Instalar o Jenkins
    ssh [usuario@ip-do-servidor]

    wget -q -O - http://pkg.jenkins-ci.org/debian/jenkins-ci.org.key | sudo apt-key add -

    sudo su

    echo "" >> /etc/apt/sources.list
    echo "##jenkins" >> /etc/apt/sources.list
    echo "deb http://pkg.jenkins-ci.org/debian binary/" >> /etc/apt/sources.list

    exit

    sudo apt-get update

    sudo apt-get install jenkins

    sudo vim /etc/default/jenkins
      HTTP_PORT=8085

    sudo service jenkins start

## Plugins: atualizar todos e instalar os listados abaixo, quando necessário:
**no navegador, acessar: http://[ip-do-servidor]:8085/pluginManager/**

### Necessários
    https://wiki.jenkins-ci.org/display/JENKINS/GitLab+Plugin
    https://wiki.jenkins-ci.org/display/JENKINS/Gitlab+Hook+Plugin
    https://wiki.jenkins-ci.org/display/JENKINS/SonarQube+plugin
    https://wiki.jenkins-ci.org/display/JENKINS/Email-ext+plugin

### Para build de aplicações desenvolvidas em Ruby on Rails
    https://wiki.jenkins-ci.org/display/JENKINS/Brakeman+Plugin
    https://wiki.jenkins-ci.org/display/JENKINS/DocLinks+Plugin
    https://wiki.jenkins-ci.org/display/JENKINS/RubyMetrics+plugin
    https://wiki.jenkins-ci.org/display/JENKINS/Xvfb+Plugin

## Adicionar a chave pública nos servidores de homologação e produção
### No servidor do Jenkins 
    sudo su - jenkins

    ssh-keygen

    cat /var/lib/jenkins/.ssh/id_rsa.pub
### Nos servidores de homologação e produção

    sudo adduser jenkins

    sudo su - jenkins

    echo "[CHAVE SSH PUBLICA DO USUARIO JENKINS]" >> .ssh/authorized_keys

## Habilitar segurança
**no navegador, acessar: http://[ip-do-servidor]:8085/configureSecurity/**

    Marcar: Habilitar segurança

    Marcar: Base de dados interna do Jenkins

    Desmarcar: Permitir que os usuários se inscrevam

    Marcar: Segurança baseada em matriz

    Adicionar o usuário jenkins e marcar todas as permissões para ele

**Obs.: Ao salvar ele pedirá para cadastrar o novo usuário jenkins, informe uma senha**

## Configurações globais do Jenkins
**no navegador, acessar: http://[ip-do-servidor]:8085/configure**

### Jenkins Location
    URL do Jenkins: http://jenkins.[dominio]/

    Endereço de e-mail do administrador do sistema: [email-do-admin]

### JDKs para adicionar
    Nome: jdk8
    JAVA_HOME: /usr/lib/jvm/java-8

    Nome: jdk6
    JAVA_HOME: /usr/lib/jvm/java-6

### Notificação de E-mail
    Servidor SMTP: mail.[dominio]

    Clicar no ‘botão Avançado’

    Marcar o checkbox ‘Usar autenticação SMTP’

    Nome do Usuário: [usuario]

    Senha: [senha]

    Porta SMTP: 25

### Gitlab
    Gitlab host URL: https://gitlab.[dominio]/

    API Token: ‘token do usuario jenkins criado no gitlab’

    Marcar o checkbox ‘Ignore SSL Certificate Errors’

### No console
    sudo service jenkins restart

## Configurar o host no servidor web Ngnix
``
    vim /etc/nginx/conf.d/jenkins.conf
``

    server {
        listen 80;
        server_name jenkins.dominio;
        access_log        	/var/log/nginx/jenkins.access.log;
        error_log         	/var/log/nginx/jenkins.error.log;

        location / {
            proxy_set_header    	Host $host;
            proxy_set_header    	X-Real-IP $remote_addr;
            proxy_set_header    	X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header    	X-Forwarded-Proto $scheme;

            proxy_pass      	http://localhost:8085;
            proxy_read_timeout  90;
            proxy_redirect  	http://localhost:8085 http://jenkins.[dominio];
        }
    }

``
sudo service nginx restart
``

## Integração com o SonarQube
http://docs.sonarqube.org/display/PLUG/Jenkins+Plugin

http://docs.sonarqube.org/display/PLUG/Configuring+Jenkins+SonarQube+Plugin

**no navegador, acessar: http://jenkins.[dominio]/configure**

    SonarQube Runner
        SonarQube Runner
            Name: SonarQube Runner 2.4
            SONAR_RUNNER_HOME: /opt/sonar-runner
            Desmarcar o checkbox ‘Install automatically’

    SonarQube
        Name: SonarQube
        Deixar desmarcado o checkbox ‘Disable’
        **Clicar no botão ‘Advanced...’**
        SonarQube account login: admin
        SonarQube account password: <senha>
        Database URL: jdbc:mysql://localhost:3306/sonar?useUnicode=true&characterEncoding=utf8&rewriteBatchedStatements=true&useConfigs=maxPerformance
        Database login: sonar
        Database password: sonar

## Integração com o GitLab
http://doc.gitlab.com/ee/integration/jenkins.html

http://juristr.com/blog/2014/01/git-flow-jenkins-gitlab/

## Adicionar credenciais do usuário jenkins
**no navegador, acessar: http://jenkins.[dominio]/credential-store/domain/_/newCredentials**

    Kind: SSH Username with private key

    Scope: Global (Jenkins, nodes, items, all child items, etc)

    Username: jenkins

    Private Key: From the Jenkins master ~/.ssh

## Build e Deploy de aplicações Java
### No servidor de aplicação
    sudo adduser jenkins
    sudo passwd jenkins # troque a senha
    sudo usermod -a -G acesso jenkins
    sudo usermod -a -G jboss jenkins
    sudo usermod -a -G jenkins jboss
    sudo service sshd restart

### Para o Jboss4 - [ gsan(online e batch) ]
    chmod 775 ~
    chmod 775 ~/server
    chmod 775 ~/server/default
    chmod 774 ~/server/default/deploy.sh
    chmod 775 ~/server/default/deploy
    chmod 775 ~/server/default/versions
    chmod 775 ~/server/default/tmp
    chmod 775 ~/server/default/work

## Para o wildfly - [ gsan-operacional, gsan-processos e gsan-batch(novo) ]
    su
    /etc/init.d/wildfly stop

    vim /etc/default/wildfly{.conf}
      JBOSS_USER=jenkins

    vim /etc/init.d/wildfly
      # chown $JBOSS_USER $(dirname $JBOSS_PIDFILE) || true
      $JBOSS_SCRIPT -c $JBOSS_CONFIG >> $JBOSS_CONSOLE_LOG 2>&1 &

      ## Em produção - comentar as linhas abaixo
      Check privileges
      if [ `id -u` -ne 0 ]; then
          echo "You need root privileges to run this script"
          exit 1
      fi

    sudo chown jboss:jboss -R /var/log/wildfly/
    chmod 775 /var/log/wildfly/
    chmod 664 /var/log/wildfly/*
    sudo chown jenkins:jboss -R /var/run/wildfly/
    sudo chmod 775 /var/run/wildfly/
    sudo chmod 664 /var/run/wildfly/*
    sudo chown jboss:jboss -R /opt/wildfly
    sudo chown jenkins /opt/wildfly
    chmod 775 /opt/wildfly
    cd /opt/wildfly

    find . -type d -exec chmod 775 {} \;
    find . -type f -exec chmod 664 {} \;
    find . -name *.sh -exec chmod +x {} \;

    rm -rf standalone/tmp/*

    sudo su - jenkins

    /etc/init.d/wildfly start

### Analisar um momento para dar stop no jboss com o usuário que o iniciou
    ps aux | grep org.jboss.Main
    su
    rm -rf ~/server/default/tmp/*
    rm -rf ~/server/default/work/*

**Depois dar o start com o usuário jenkins**

### Atualizar o script deploy.sh e torná-lo executável
    cd ~/server/default/

    cp deploy.sh old_deploy.sh

``
    vim deploy.sh
``

    #!/bin/bash

    ARQUIVO_ZIP=$1

    if [ -z "$ARQUIVO_ZIP" ]; then
        echo "Precisa especificar qual arquivo ZIP sera implantado, exemplo: => sh deploy_gcom.sh gsan-1.0.0.ear.zip"
        exit 1
    else
        if [ ! -e "$ARQUIVO_ZIP" ]; then
            echo "O arquivo $ARQUIVO_ZIP nao foi encontrado"
            exit 1
        else
            echo "> Descompactando o build $ARQUIVO_ZIP"
            unzip $ARQUIVO_ZIP

            mv $ARQUIVO_ZIP versions/
 
            echo "> Parando o servidor Jboss para iniciar um novo deploy"
            /etc/init.d/jboss stop

            echo "> Apagando as pastas temporarias e o build atual"
            rm -rf tmp/*
            rm -rf work/*
            rm -rf deploy/gcom*.ear
            rm -rf deploy/gsan*.ear 

            echo "> Copiando o build especificado para deploy"
            mv gsan*.ear deploy/

            echo "> Inicializando o servidor Jboss para o novo deploy"
            /etc/init.d/jboss start

            exit 0
        fi
    fi

## Atualizar o script de inicialização do Jboss
``
    sudo vim /etc/init.d/jboss
``

    #!/bin/bash
    # chkconfig: 345 96 10
    # description: jBoss EJB container
    # processname: jbossrun
    # pidfile: /var/run/jboss4.pid

    JBOSS_HOME=/opt/jboss

    # Source function library.
    . /etc/rc.d/init.d/functions

    case "$1" in
        start)
            echo "INICIANDO JBOSS - Gsan ..."
            cd /opt/jboss/bin
            nohup $JBOSS_HOME/bin/run.sh > /dev/null &
            ;;

        stop)
            echo "PARANDO JBOSS - Gsan ..."
            JBOSSPID=`ps aux | grep "org.jboss.Main" | grep -v grep | awk '{print $2}'`
   	 
            if [ ! -z $JBOSSPID ]; then
                kill -9 $JBOSSPID
            else
                echo "Servidor Jboss nao esta iniciado"
            fi
            ;;

        restart)
            $0 stop
            $0 start
            ;;
    	*)

        echo "usage: $0 (start|stop|restart)"
        exit 1
    esac

    exit 0

## No servidor do Jenkins
    sudo apt-get install zip ant maven2

    sudo su - jenkins

    ssh -p [porta-ssh] jenkins@<ip-do-servidor> 'mkdir .ssh'

    scp -P [porta-ss] .ssh/id_rsa.pub jenkins@[ip-do-servidor]:~/.ssh/authorized_keys

    ssh -p [porta-ssh] jenkins@[ip-do-servidor] 'chmod 700 .ssh'

    ssh -p [porta-ssh] jenkins@[ip-do-servidor] 'chmod 600 .ssh/*'

    ssh -p [porta-ssh] jenkins@[ip-do-servidor] 'ls -a' # para testar o acesso sem senha

## Criar diretório de libs do jboss no servidor do Jenkins
    mkdir -p /var/lib/jenkins/jboss-4.0.1sp1/client

    scp -P <porta-ssh> jboss@<ip-do-servidor>:/usr/local/jboss/client/* .

## Criar diretório de dtd do jboss no servidor do Jenkins (target ejb do buil.xml do gsan)
    cd /var/lib/jenkins/jboss-4.0.1sp1/

    mkdir -p docs/dtd

    cd docs/dtd

    wget http://java.sun.com/dtd/ejb-jar_2_0.dtd

    wget http://www.jboss.org/j2ee/dtd/jboss_4_0.dtd

    wget http://www.jboss.org/j2ee/dtd/service-ref_4_0.dtd

## Configurar ferramentas para build de aplicações desenvolvidas em Ruby on Rails
### Instalar o Ruby através do https://rvm.io
    sudo apt-get install curl git

    sudo gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3

    curl -sSL https://get.rvm.io | sudo bash -s stable

    source /etc/profile.d/rvm.sh

    sudo usermod -a -G rvm jenkins

    rvmsudo rvm install 2.2.4

    rvm alias create default 2.2.4

    sudo vim /etc/gemrc
      gem: --no-rdoc --no-ri

### Instalar o Node.js
    sudo apt-get install nodejs

### Instalar o Libqtdev, para executar os testes de aceitação em Ruby on Rails
    sudo apt-get install qt5-default libqt5webkit5-dev
    sudo apt-get install xvfb

### Instalar o banco de dados PostgreSQL
    sudo apt-get install postgresql postgresql-contrib postgresql-server-dev-9.3
    sudo -u postgres psql
      alter user postgres with encrypted password '[senha]';
      \q
    sudo vim /etc/postgresql/9.3/main/pg_hba.conf
      s/peer/md5/g
    sudo service postgresql restart

### Importar o banco de dados de testes do GSAN no PostgreSQL instalado no servidor do Jenkins
    scp gsan_test.backup [usuario@ip-do-servidor]:~
    ssh [usuario@ip-do-servidor]
    sudo su - postgres
    executar o pg_restore
    exit

### Configuração dos builds no servidor do Jenkins
    

### OBS.: Nos jobs em Ruby on Rails:
    #!/bin/bash --login
    bundle config build.pg --with-pg-config=/usr/bin/pg_config