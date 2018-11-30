## Gestão de projetos

### Distribuições Linux suportadas
![distribuições Linux suportadas](http://prodigasistemas.github.io/ti/images/linux_support.png)

### Referências
http://www.redmine.org

### OBS.: É preciso ter instalado o pacote _curl_
#### No Debian ou Ubuntu

    sudo apt-get -y install curl

#### No CentOS

    sudo yum -y install curl

### Preparação

#### Baixe a receita de instalação

    curl -sS https://prodigasistemas.github.io/ti/scripts/recipes/redmine/recipe.ti > recipe.ti

#### Edite o arquivo recipe.ti

- Mude as configurações de e-mail nas linhas: **redmine.email**
- Mude as configurações do endereço da URL na linha: **redmine.nginx.domain**

#### Execute a instalação

    curl -sS https://prodigasistemas.github.io/ti/scripts/menu/linux.sh | sudo bash

### Testar a instalação

- No navegador, acessar: http://[endereço-indicado-na-instalação]
- Informe o login: **admin** e senha: **admin**