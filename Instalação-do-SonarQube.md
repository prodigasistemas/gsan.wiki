## Sonar WebApp 5.6
http://docs.sonarqube.org/display/SONAR/Installing+the+Server

## Requisitos
    Ubuntu 14.04 LTS ou Superior
    10 GB de espaço em Disco Rígido
    4 GB de memória RAM
    Java 8

## Instalar o Java JDK-8
[Página da wiki](https://github.com/prodigasistemas/gsan/wiki/Instala%C3%A7%C3%A3o-do-Java#jdk-8-da-oracle)

## Instalação
http://sonar-pkg.sourceforge.net/

    echo "deb http://downloads.sourceforge.net/project/sonar-pkg/deb binary/" | sudo tee /etc/apt/sources.list.d/sonar.list

    sudo apt-get update

    sudo apt-get install sonar # instala em /opt/sonar

## Instalar o banco de dados MySQL
[Página da wiki](https://github.com/prodigasistemas/gsan/wiki/Instala%C3%A7%C3%A3o-do-MySQL)

## Configurar o usuário no MySQL

    mysql -u [usuario] -p # informar a senha do usuario

      CREATE USER 'sonar'@'localhost' IDENTIFIED BY 'sonar';

      GRANT ALL PRIVILEGES ON sonar.* TO 'sonar'@'localhost' WITH GRANT OPTION;

      exit

    mysql -u sonar -p # senha do usuário sonar

      create database sonar;

      exit

## Configurar o acesso ao banco de dados
### No terminal
    sudo vim /opt/sonar/conf/sonar.properties
      sonar.jdbc.username=sonar
      sonar.jdbc.password=[senha do usuário sonar]

      sonar.jdbc.url=jdbc:mysql://localhost:3306/sonar?useUnicode=true&characterEncoding=utf8&rewriteBatchedStatements=true&useConfigs=maxPerformance

    sudo update-rc.d sonar defaults

    sudo service sonar restart

**no navegador, acesse: http://[ip-do-servidor]:9000/**

    user: admin
    password: admin

**no navegador, acesse: http://[ip-do-servidor]:9000/account/index**

    senha alterada para: [nova-senha]

## Configurar o uso de memória

    sudo vim /opt/sonar/conf/wrapper.conf
      wrapper.java.maxmemory=32
      wrapper.java.command=/usr/lib/jvm/java-oracle-8/bin/java

## Instalar o Nginx
[Página da wiki](https://github.com/prodigasistemas/gsan/wiki/Instala%C3%A7%C3%A3o-do-Ngnix)

## Configurar no Nginx
``
sudo vim /etc/nginx/conf.d/sonar.conf
``

    server {
        listen 80;
        server_name sonar.[dominio];
        access_log  /var/log/nginx/sonar.access.log;
        error_log   /var/log/nginx/sonar.error.log;

        location / {
            proxy_set_header    Host $host;
            proxy_set_header    X-Real-IP $remote_addr;
            proxy_set_header    X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header    X-Forwarded-Proto $scheme;
            proxy_pass          http://localhost:9000;
            proxy_read_timeout  90;
            proxy_redirect      http://localhost:9000 http://sonar.[dominio];
        }
    }

``
sudo service nginx restart
``

### Se perder a senha de admin, entre no banco e a resete

    update users set crypted_password = '88c991e39bb88b94178123a849606905ebf440f5', salt='6522f3c5007ae910ad690bb1bdbf264a34884c6d' where login = 'admin'

## Sonar Runner
http://docs.sonarqube.org/display/SONAR/Installing+and+Configuring+SonarQube+Runner
### Instalação
    ssh [usuario@ip-do-servidor] 

    wget http://repo1.maven.org/maven2/org/codehaus/sonar/runner/sonar-runner-dist/2.4/sonar-runner-dist-2.4.zip

    unzip sonar-runner-dist-2.4.zip

    sudo mv sonar-runner-2.4 /opt/sonar-runner

    vim /opt/sonar-runner/conf/sonar-runner.properties
      sonar.host.url=http://localhost:9000
      sonar.login=[Chave gerada pelo usuário no sonar]

### Configurações
http://docs.sonarqube.org/display/SONAR/Analyzing+with+SonarQube+Runner

#### Gerais
**no navegador, acesse: http://sonar.[dominio]/settings?category=general&subcategory=general**

    Server base URL: http://sonar.[dominio]

**Clicar no botão ‘Save General Settings’**

#### Envio de e-mail
**no navegador, acesse: http://sonar.[dominio]/settings?category=general&subcategory=email**

    SMTP host: smtp.[dominio]
    SMTP port: 25
    SMTP username: [usuario]
    SMTP password: ‘[senha do usuário fornecida]’
    From address: noreply@[dominio]

**Clicar no botão ‘Save Email Settings’**

#### Se desejar que usuários se cadastrem
**no navegador, acesse: http://sonar.[dominio]/settings?category=security**

    Allow users to sign up online: true

#### Para cadastrar usuários
**no navegador, acesse: http://sonar.[dominio]/users**

#### Para instalar plugins no sonar
**no navegador, acesse: http://sonar.[dominio]/updatecenter**