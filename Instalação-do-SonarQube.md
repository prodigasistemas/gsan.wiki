## Qualidade de código

### Distribuições Linux suportadas
![distribuições Linux suportadas](http://prodigasistemas.github.io/ti/images/linux_support.png)

### Referências
http://www.sonarqube.org/

### Pré-requisitos
* [Oracle JDK 8](https://github.com/prodigasistemas/gsan/wiki/Instala%C3%A7%C3%A3o-do-Java#jdk-8-da-oracle)
* [MySQL Server](https://github.com/prodigasistemas/gsan/wiki/Instala%C3%A7%C3%A3o-do-MySQL)
* [NGINX Web Server](https://github.com/prodigasistemas/gsan/wiki/Instala%C3%A7%C3%A3o-do-Nginx)

#### Instalar o pacote _curl_

##### No Debian ou Ubuntu

    sudo apt-get -y install curl

##### No CentOS

    sudo yum -y install curl

### Preparação

#### Baixe a receita de instalação

    curl -sS https://prodigasistemas.github.io/ti/scripts/recipes/sonar/recipe.ti > recipe.ti

#### Edite o arquivo recipe.ti

- Mude as configurações do endereço da URL na linha: **redmine.nginx**

#### Execute a instalação

    curl -sS https://prodigasistemas.github.io/ti/scripts/menu/linux.sh | sudo bash

### Configurações de pós instalação

#### Testando a aplicação
**no navegador, acesse: http://[ip-do-servidor]:9000/**

    user: admin
    password: admin

#### Trocar a senha do usuário admin
**no navegador, acesse: http://[ip-do-servidor]:9000/account/index**

    senha alterada para: [nova-senha]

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

#### Pós-atualização
**no navegador, acesse: http://sonar.[dominio]/setup** e siga a orientação para atualizar a base de dados.