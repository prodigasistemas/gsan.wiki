## Instalar o SonarQube

### Referências
http://docs.sonarqube.org/display/SONAR/Installing+the+Server

http://docs.sonarqube.org/display/SONAR/Requirements

### Pré-requisitos

#### Instalar o Oracle JDK-8
[Página da wiki](https://github.com/prodigasistemas/gsan/wiki/Instala%C3%A7%C3%A3o-do-Java#jdk-8-da-oracle)

#### Instalar o banco de dados MySQL (no mesmo ou em outro servidor)
[Página da wiki](https://github.com/prodigasistemas/gsan/wiki/Instala%C3%A7%C3%A3o-do-MySQL)

#### Instalar o servidor web NGINX (no mesmo ou em outro servidor)
[Página da wiki](https://github.com/prodigasistemas/gsan/wiki/Instala%C3%A7%C3%A3o-do-Ngnix)

#### Instalar o pacote _curl_

##### No Debian ou Ubuntu

    sudo apt-get -y install curl

##### No CentOS

    sudo yum -y install curl

### O comando abaixo instala o Sonar nas distribuições Linux: Debian, Ubuntu e CentOS

    curl -sS http://prodigasistemas.github.io/scripts/install/sonar/linux.sh | sudo bash

### Configurações de pós instalação

#### Testando a aplicação
**no navegador, acesse: http://[ip-do-servidor]:9000/**

    user: admin
    password: admin

#### Trocar a senha do usuário admin
**no navegador, acesse: http://[ip-do-servidor]:9000/account/index**

    senha alterada para: [nova-senha]

#### Se perder a senha do usuário admin, entre no banco e a resete

    mysql -h [endereco-do-servidor-mysql] -u root -p

    UPDATE users SET crypted_password = '88c991e39bb88b94178123a849606905ebf440f5', salt='6522f3c5007ae910ad690bb1bdbf264a34884c6d' WHERE login = 'admin';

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

#### Para instalar plugins no Sonar
**no navegador, acesse: http://sonar.[dominio]/updatecenter**