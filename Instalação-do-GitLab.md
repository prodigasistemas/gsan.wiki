https://about.gitlab.com/downloads/#ubuntu1404

http://docs.gitlab.com/ce/install/requirements.html

### OBS.: Liberar portas 80 e 443 no firewall do servidor

    ssh [usuario@ip-do-servidor]

    sudo apt-get install curl openssh-server ca-certificates sendmail

    curl https://packages.gitlab.com/install/repositories/gitlab/gitlab-ce/script.deb.sh | sudo bash

    sudo apt-get install gitlab-ce # se não conseguir baixar, então...

https://packages.gitlab.com/gitlab/gitlab-ce

    VERSAO=8.7.5

    wget https://packages.gitlab.com/gitlab/gitlab-ce/ubuntu/pool/trusty/main/g/gitlab-ce/gitlab-ce_$VERSAO-ce.0_amd64.deb

    sudo dpkg -i gitlab-ce_$VERSAO-ce.0_amd64.deb

## Criar certificado SSL para o gitlab
https://www.digitalocean.com/community/tutorials/how-to-create-an-ssl-certificate-on-nginx-for-ubuntu-14-04

https://futurestud.io/blog/how-to-run-gitlab-with-self-signed-ssl-certificate/

http://doc.gitlab.com/omnibus/settings/nginx.html

    sudo mkdir /etc/nginx/ssl

    sudo chown www-data.www-data /etc/nginx/ssl

    sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/nginx/ssl/gitlab.key -out /etc/nginx/ssl/gitlab.crt

Country Name (2 letter code) [AU]: BR

State or Province Name (full name) [Some-State]: [estado]

Locality Name (eg, city) []: [cidade]

Organization Name (eg, company) [Internet Widgits Pty Ltd]: [nome da companhia]

Organizational Unit Name (eg, section) []:

Common Name (e.g. server FQDN or YOUR name) []: gitlab.[domínio]

Email Address []: [e-mail]

    sudo chmod 700 /etc/nginx/ssl

## Adicionar o usuário git
    sudo vim /etc/ssh/sshd_config
      AllowUsers suporte git

    sudo service ssh restart

### Nos computadores de desenvolvimento, teremos que adicionar a linha em nosso bash_profile ou bashrc:

    export GIT_SSL_NO_VERIFY=1

## Mudar as configurações padrões
https://gitlab.com/gitlab-org/omnibus-gitlab/blob/master/doc/settings/nginx.md#using-an-existing-passengernginx-installation

``
sudo vim /etc/gitlab/gitlab.rb
``

      gitlab_rails['internal_api_url'] = 'http://127.0.0.1:8080' # url do unicorn
      gitlab_rails['gitlab_host'] = 'gitlab.[domínio]'
      gitlab_rails['gitlab_https'] = true
      gitlab_rails['gitlab_port'] = 443
      gitlab_rails['gitlab_email_enabled'] = true
      gitlab_rails['gitlab_email_from'] = 'gitlab@[domínio]'
      gitlab_rails['gitlab_email_display_name'] = 'gitlab'
      gitlab_rails['gitlab_shell_ssh_port'] = [número da porta ssh utilizada]

      unicorn['socket'] = '/sockets/gitlab.socket'
      nginx['enable'] = false # Desativa o nginx embarcado para usar do servidor
      web_server['external_users'] = ['www-data']
      postgresql['shared_buffers'] = "2GB"

      # Configura o envio de e-mail via SMTP - https://gitlab.com/gitlab-org/omnibus-gitlab/blob/master/doc/settings/smtp.md
      gitlab_rails['smtp_enable'] = true
      gitlab_rails['smtp_address'] = "smtp.[domínio]"
      gitlab_rails['smtp_port'] = 25
      gitlab_rails['smtp_user_name'] = "[usuário]"
      gitlab_rails['smtp_password'] = "[senha]"
      gitlab_rails['smtp_domain'] = "[domínio]"
      gitlab_rails['smtp_authentication'] = "login"

## Configuração do Nginx
https://gitlab.com/gitlab-org/gitlab-recipes/tree/master/misc/ssl-certificate-implemented

``
sudo vim /etc/nginx/sites-available/gitlab
``

    upstream gitlab {
        server unix:/sockets/gitlab.socket fail_timeout=0;
    }

    server {
        listen       80;
        server_name  gitlab.[domínio];
        server_tokens off;
        return 301 https://$host$request_uri;
    }

    server {
        listen       443 ssl;
        server_name  gitlab.[domínio];
        root         /opt/gitlab/embedded/service/gitlab-rails/public;
        add_header   Strict-Transport-Security "max-age=31536000; includeSubDomains";
        access_log   /var/log/nginx/gitlab.access.log;
        error_log    /var/log/nginx/gitlab.error.log;

        location ^~ /assets/ {
            expires max;
            add_header Cache-Control public;
        }

        try_files $uri/index.html $uri.html $uri @gitlab;
        keepalive_timeout 10;

        ssl on;
        ssl_certificate /etc/nginx/ssl/gitlab.crt;
        ssl_certificate_key /etc/nginx/ssl/gitlab.key;
        ssl_prefer_server_ciphers on;
        ssl_protocols         SSLv3 TLSv1;
        ssl_ciphers           ALL:!aNULL:!ADH:!eNULL:!LOW:!EXP:RC4+RSA:+HIGH:+MEDIUM;

        location @gitlab {
            proxy_read_timeout 300;
            proxy_connect_timeout 300;
            proxy_redirect off;
            proxy_set_header X-Forwarded-Proto $scheme;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header Host $http_host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_pass http://gitlab;
       }
    }

## Aplicar as mudanças
    sudo ln -s /etc/nginx/sites-available/gitlab /etc/nginx/sites-enabled/gitlab
    sudo mkdir /sockets 
    sudo chmod 1777 /tmp
    sudo chown root.root /tmp
    sudo gitlab-ctl reconfigure
    sudo service nginx restart

https://gitlab.[domínio]

Username: root

Password: 5iveL!fe # é a senha que vem padrão. Altere a senha no primeiro login

## Configurar sidekiq (serviço de filas)
    sudo vim /etc/sysctl.conf
      vm.overcommit_memory = 1

    sudo vim /etc/rc.local
      echo never > /sys/kernel/mm/transparent_hugepage/enabled

    sudo reboot

## Administração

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