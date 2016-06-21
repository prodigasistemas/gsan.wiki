## Instalar o GitLab

### Referências
https://about.gitlab.com/downloads/

### OBS.: É preciso ter instalado o pacote _curl_
#### No Debian ou Ubuntu

    sudo apt-get -y install curl

#### No CentOS

    sudo yum -y install curl

### O comando abaixo instala o GitLab nas distribuições Linux: Debian, Ubuntu e CentOS

    curl -sS http://prodigasistemas.github.io/scripts/install/gitlab/linux.sh | sudo bash

### Administração

#### Acessar a aplicação
https://gitlab.[domínio]

Username: root

Password: 5iveL!fe # é a senha que vem padrão. Altere a senha no primeiro login

#### Criação do grupo da empresa
http://gitlab.[domínio]/admin/groups/[grupo-da-empresa]

### É recomendável que cada usuário se cadastre com seu e-mail usado no github/gravatar
http://gitlab.[domínio]/users/sign_in

## Integração com Jenkins CI

1. Criar o usuário jenkins
    Name: Jenkins CI
    Username: jenkins
    Email: jenkins@[domínio]

2. Adicionar o usuário jenkins ao grupo [grupo-da-empresa], como master

3. Logar com o usuário jenkins e adicionar a chave ssh do servidor que está instalado o Jenkins CI:

    cat /var/lib/jenkins/.ssh/id_rsa.pub

## Criar web hook para cada projeto stage e production
https://gitlab.[domínio]/[grupo-da-empresa]/gsan-relatorios/hooks

URL: http://jenkins.[dominio]/project/stage-gsan-relatorios

Deixar marcado o checkbox ‘Push events’

Desmarcar o checkbox ‘Enable SSL verification’

##Importar um repositório muito grande pelo console
https://gitlab.com/gitlab-org/gitlab-ce/blob/master/doc/raketasks/import.md

    git clone --bare git@github.com:prodigasistemas/gsan.git

    sudo mv gsan.git/ /var/opt/gitlab/git-data/repositories/<grupo-da-empresa>/

    sudo chown -R git:git /var/opt/gitlab/git-data/repositories/<grupo-da-empresa>/gsan.git/

    sudo gitlab-rake gitlab:import:repos

Pela interface, editar o projeto e alterá-lo para público e adicionar descrição. Analisar como atualizar o tamanho do mesmo. Obs.: Depois que criei uma tag atualizou o tamanho ou ele deixou a tarefa em segundo plano e como o repositório é grande, demorou a tarefa a ser realizada.

## Integração com Github
http://doc.gitlab.com/ce/integration/github.html

http://doc.gitlab.com/ce/integration/omniauth.html#initial-omniauth-configuration

http://doc.gitlab.com/ce/workflow/importing/import_projects_from_github.html

### No github
https://github.com/settings/applications/new

Application name: Gitlab

Homepage URL: https://gitlab.[domínio]/

Application description: Gitlab da [EMPRESA]

Authorization callback URL: https://gitlab.[domínio]/

### No servidor do gitlab
    ssh [usuario@ip-do-servidor]
    sudo vim /etc/gitlab/gitlab.rb
      gitlab_rails['omniauth_enabled'] = true
      gitlab_rails['omniauth_allow_single_sign_on'] = false
      gitlab_rails['omniauth_block_auto_created_users'] = true
      gitlab_rails['omniauth_providers'] = [
        {
           "name" => "github",
           "app_id" => "[app_id]",
           "app_secret" => "[app_secret]",
           "args" => { "scope" => "user:email" }
        }
      ]

    sudo gitlab-ctl reconfigure

## Permissões de acesso do jenkins

### Adicionar as chaves ssh do usuário jenkins do servidor de Integração Contínua e dos servidores de aplicação Ruby on Rails