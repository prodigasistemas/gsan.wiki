## Servidor de Automação

### Distribuições Linux suportadas
![distribuições Linux suportadas](http://prodigasistemas.github.io/ti/images/linux_support.png)

### Referências
https://jenkins.io/

### Requisitos
* 10 GB de espaço em Disco Rígido
* 4 GB de memória RAM
* Java JDK 8

### OBS.: É preciso ter instalado o pacote _curl_
#### No Debian ou Ubuntu

    sudo apt-get -y install curl

#### No CentOS

    sudo yum -y install curl

### O comando abaixo instala o Jenkins

    curl -sS https://prodigasistemas.github.io/ti/scripts/install/jenkins/linux.sh | sudo bash

## Configurações

### Plugins: atualizar todos e instalar os listados abaixo, quando necessário:
**no navegador, acessar: http://[ip-do-servidor]:8085/pluginManager/**

### Necessários
    https://plugins.jenkins.io/gitlab-plugin
    https://plugins.jenkins.io/gitlab-hook
    https://plugins.jenkins.io/sonar
    https://plugins.jenkins.io/email-ext
    https://plugins.jenkins.io/emailext-template
    https://plugins.jenkins.io/cobertura
    https://plugins.jenkins.io/build-name-setter
    https://plugins.jenkins.io/slack
    https://plugins.jenkins.io/ansicolor
    https://plugins.jenkins.io/checkstyle
    https://plugins.jenkins.io/htmlpublisher

### Para build de aplicações desenvolvidas em Ruby on Rails
    https://plugins.jenkins.io/brakeman
    https://plugins.jenkins.io/xvfb
    https://plugins.jenkins.io/rubyMetrics

## Adicionar a chave pública nos servidores de homologação e produção
### No servidor do Jenkins 
    sudo su - jenkins

    ssh-keygen

    cat /var/lib/jenkins/.ssh/id_rsa.pub

### Nos servidores de homologação e produção

    sudo adduser jenkins

    sudo su - jenkins

    mkdir ~/.ssh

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
    JAVA_HOME: /usr/lib/jvm/java-oracle-8

    Nome: jdk6
    JAVA_HOME: /usr/lib/jvm/java-oracle-6

### Notificação de E-mail
    Servidor SMTP: mail.[dominio]

    Clicar no ‘botão Avançado’

    Marcar o checkbox ‘Usar autenticação SMTP’

    Nome do Usuário: [usuario]

    Senha: [senha]

    Porta SMTP: 25

### Gitlab

#### Obter o token privado do GitLab
    Ir para http://gitlab.[dominio]/profile/personal_access_tokens

    Preencha o campo 'Name' e clique no botão 'Create personal access token'

    Copie e guarde o token gerado

#### Adicionar o token em uma credencial no Jenkins
    Ir para http://jenkins.[dominio]/credentials/store/system/domain/_/

    Na tela que se abre 'Add Credencials', no campo 'Kind' selecione a opção 'Secret text'

    E cole no campo 'Secret' o API Token do usuário jenkins criado no gitlab

    No campo 'Description', informe: Private Token Jenkins user in GitLab

    Clique no botão 'OK'

#### Selecionar a credencial do GitLab no Jenkins
    Ir para http://jenkins.[dominio]/configure

    No campo 'Description', informe: gitlab.[dominio]

    No campo 'Gitlab host URL', informe: https://gitlab.[dominio]

    No campo 'Credentials', selecione: Private Token Jenkins user in GitLab

    Clique no botão 'Test Connection'

    Se houver sucesso, Clique no botão 'Save'

#### Adicionar a chave pública ssh do usuário jenkins na conta do GitLab
    Ir para http://gitlab.[dominio]/profile/keys

    Colar a chave pública ssh gerada na conta do usuário jenkins no servidor na área 'Key'

    Clicar no botão 'Add key'

#### A primeira conexão do servidor Jenkins com o repositório do GitLab
    Acesse, via ssh, o servidor que está instalado o jenkins

    Mude para o usuário jenkins com o comando: sudo su - jenkins

    Realize uma conexão com o GitLab: git ls-remote git@gitlab.[dominio]:grupo/projeto.git HEAD

    Digite 'yes' para confirmar a conexão permanente

### No console
    sudo service jenkins restart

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
        Clicar no botão ‘Advanced...’
        SonarQube account login: [chave do usuario gerada no sonar]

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

## No servidor do Jenkins
    sudo apt-get install zip ant maven2

    sudo su - jenkins

    ssh -p [porta-ssh] jenkins@<ip-do-servidor> 'mkdir .ssh'

    scp -P [porta-ssh] .ssh/id_rsa.pub jenkins@[ip-do-servidor]:~/.ssh/authorized_keys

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

    sudo su - jenkins

### Instalar o Ruby
[Página da wiki](https://github.com/prodigasistemas/gsan/wiki/Instala%C3%A7%C3%A3o-do-Ruby)

### Instalar o Node.js
    sudo apt-get install nodejs

### Instalar o Libqtdev, para executar os testes de aceitação em Ruby on Rails
    sudo apt-get install qt5-default libqt5webkit5-dev
    sudo apt-get install xvfb

### Instalar o banco de dados PostgreSQL
[Página da wiki](https://github.com/prodigasistemas/gsan/wiki/Instala%C3%A7%C3%A3o-do-PostgreSQL)

### Importar o banco de dados de testes do GSAN no PostgreSQL instalado no servidor do Jenkins
    scp gsan_test.backup [usuario@ip-do-servidor]:~
    ssh [usuario@ip-do-servidor]
    sudo su - postgres
    executar o pg_restore
    exit

### OBS.: Nos jobs em Ruby on Rails:
    #!/bin/bash --login
    bundle config build.pg --with-pg-config=/usr/bin/pg_config