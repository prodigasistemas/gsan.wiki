# Redmine - Gestão de projetos
http://www.redmine.org/projects/redmine/wiki/RedmineInstall

## Requisitos
    Ubuntu 14.04 LTS
    10 GB de espaço em Disco Rígido
    4 GB de memória RAM

## Instalar o interpretador da linguagem Ruby
[Página da wiki](https://github.com/prodigasistemas/gsan/wiki/Instala%C3%A7%C3%A3o-do-Ruby)

## Instalar o servidor web Nginx
[Página da wiki](https://github.com/prodigasistemas/gsan/wiki/Instala%C3%A7%C3%A3o-do-Ngnix)

## Instalar o pacote de desenvolvimento do Imagemagick
https://github.com/rmagick/rmagick

    sudo apt-get -y install libmagickwand-dev

## Instalar dependência da gem json

    sudo apt-get install libgmp3-dev

## Instalar o banco de dados MySQL
[Página da wiki](https://github.com/prodigasistemas/gsan/wiki/Instala%C3%A7%C3%A3o-do-MySQL)

## Configurar o usuário no banco de dados MySQL
    SENHA_USUARIO_MYSQL=redmine
    mysql -u root -p -e "CREATE DATABASE redmine CHARACTER SET utf8;"
    mysql -u root -p -e "CREATE USER 'redmine'@'localhost' IDENTIFIED BY '$SENHA_USUARIO_MYSQL';"
    mysql -u root -p -e "GRANT ALL PRIVILEGES ON redmine.* TO 'redmine'@'localhost';"

## Instalar o Redmine
    VERSAO=3.2.3

    wget http://www.redmine.org/releases/redmine-$VERSAO.tar.gz

    tar -xvzf redmine-$VERSAO.tar.gz

    sudo mv redmine-$VERSAO /opt/redmine

    cd /opt/redmine

    echo 'production:' > config/database.yml
    echo '  adapter: mysql2' >> config/database.yml
    echo '  database: redmine' >> config/database.yml
    echo '  host: localhost' >> config/database.yml
    echo '  username: redmine' >> config/database.yml
    echo '  password: "redmine"' >> config/database.yml
    echo '  encoding: utf8' >> config/database.yml

    gem install bundler

    echo "gem 'unicorn'" > Gemfile.local

    echo "gem 'holidays'" >> Gemfile.local

    bundle install --without development test --path vendor/bundle

    RAILS_ENV=production bundle exec rake db:migrate

    RAILS_ENV=production REDMINE_LANG=pt-BR bundle exec rake redmine:load_default_data

    echo "production:" > config/secrets.yml
    echo "  secret_key_base: $(bundle exec rake secret)" >> config/secrets.yml

## Instalar o Plugin Redmine Issue Reports
    cd /opt/redmine/plugins

    git clone git://github.com/prodigasistemas/redmine_issue_reports.git

    cd redmine_issue_reports

    cp config/config.example.yml config/config.yml

## Testar a instalação
    bundle exec rails server webrick -e production -b [ip-do-servidor]

**no navegador, acessar: http://[ip-do-servidor]:3000/**
    
    login: admin
    senha: admin

## Configurar o envio de e-mail
http://www.redmine.org/projects/redmine/wiki/EmailConfiguration

### Copiar o arquivo de configuração
    cd /opt/redmine

    cp config/configuration.yml.example config/configuration.yml

### Editar os parâmetros
``
vim config/configuration.yml
``

    production:
      email_delivery:
        delivery_method: :smtp
        smtp_settings:
          address: "smtp.[domino]"
          port: 25
          authentication: :login
          domain: '[dominio]'
          user_name: '[usuario]'
          password: '[senha]'

## Configurar o servidor de aplicação Unicorn
http://unicorn.bogomips.org/

### Criar o script de inicialização do unicorn
``
vim /opt/redmine/config/unicorn_init.sh
``

    #!/bin/bash
    ### BEGIN INIT INFO
    # Provides:          unicorn
    # Required-Start:    $remote_fs $syslog
    # Required-Stop:     $remote_fs $syslog
    # Default-Start:     2 3 4 5
    # Default-Stop:      0 1 6
    # Short-Description: Manage unicorn server
    # Description:       Start, stop, restart unicorn server for a specific application.
    ### END INIT INFO
    set -e

    # Feel free to change any of the following variables for your app:
    TIMEOUT=${TIMEOUT-60}
    APP_ROOT=/opt/redmine
    PID=/tmp/.unicorn.redmine.pid
    CMD="cd $APP_ROOT; bundle exec unicorn_rails -D -c $APP_ROOT/config/unicorn.rb -E production"
    AS_USER=ubuntu
    set -u

    OLD_PIN="$PID.oldbin"

    sig () {
      test -s "$PID" && kill -$1 `cat $PID`
    }

    oldsig () {
      test -s $OLD_PIN && kill -$1 `cat $OLD_PIN`
    }

    run () {
      if [ "$(id -un)" = "$AS_USER" ]; then
        eval $1
      else
        su -c "$1" - $AS_USER
      fi
    }

    case "$1" in
    start)
      sig 0 && echo >&2 "Already running" && exit 0
      run "$CMD"
      ;;
    stop)
      sig QUIT && exit 0
      echo >&2 "Not running"
      ;;
    force-stop)
      sig TERM && exit 0
      echo >&2 "Not running"
      ;;
    restart|reload)
      sig HUP && echo reloaded OK && exit 0
      echo >&2 "Couldn't reload, starting '$CMD' instead"
      run "$CMD"
      ;;
    upgrade)
      if sig USR2 && sleep 2 && sig 0 && oldsig QUIT
      then
        n=$TIMEOUT
        while test -s $OLD_PIN && test $n -ge 0
        do
          printf '.' && sleep 1 && n=$(( $n - 1 ))
        done
        echo

        if test $n -lt 0 && test -s $OLD_PIN
        then
          echo >&2 "$OLD_PIN still exists after $TIMEOUT seconds"
          exit 1
        fi
        exit 0
      fi
      echo >&2 "Couldn't upgrade, starting '$CMD' instead"
      run "$CMD"
      ;;
    reopen-logs)
      sig USR1
      ;;
    *)
      echo >&2 "Usage: $0 <start|stop|restart|upgrade|force-stop|reopen-logs>"
      exit 1
      ;;
    esac

### Configurar o script como serviço inicializável pelo sistema
    chmod +x /opt/redmine/config/unicorn_init.sh

    cd /etc/init.d

    sudo ln -s /opt/redmine/config/unicorn_init.sh unicorn_redmine

    sudo update-rc.d unicorn_redmine defaults

    /etc/init.d/unicorn_redmine start

### Criar o arquivo de configuração do Unicorn
``
vim /opt/redmine/config/unicorn.rb
``

    worker_processes 4

    APP_PATH="/opt/redmine"
    working_directory APP_PATH

    listen "/tmp/.unicorn.redmine.sock", :backlog => 64

    timeout 30

    pid "/tmp/.unicorn.redmine.pid"

    stderr_path APP_PATH + "/log/unicorn.stderr.log"
    stdout_path APP_PATH + "/log/unicorn.stdout.log"

    preload_app true
    GC.respond_to?(:copy_on_write_friendly=) and
      GC.copy_on_write_friendly = true

    check_client_connection false

    before_exec do |_|
      ENV["BUNDLE_GEMFILE"] = "#{APP_PATH}/Gemfile"
    end

    before_fork do |server, worker|
      defined?(ActiveRecord::Base) and
        ActiveRecord::Base.connection.disconnect!
    end

    after_fork do |server, worker|
      defined?(ActiveRecord::Base) and
        ActiveRecord::Base.establish_connection
    end

## Configurar o host no servidor web Ngnix
``
sudo vim /etc/nginx/conf.d/redmine.conf
``

    upstream redmine {
        server unix:/tmp/.unicorn.redmine.sock fail_timeout=0;
    }

    server {
        listen       80;
        server_name  redmine.[dominio];
        access_log   /var/log/nginx/redmine.access.log;
        error_log    /var/log/nginx/redmine.error.log;
        root         /opt/redmine/public;

        location ^~ /assets/ {
            expires max;
            add_header Cache-Control public;
        }

        try_files $uri/index.html $uri.html $uri @redmine;

        keepalive_timeout 10;

        location @redmine {
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header Host $http_host;
            proxy_redirect off;
            proxy_pass http://redmine;
        }
    }

## Configurar propriedades da pasta do redmine
    sudo chown nginx:nginx -R /opt/redmine/

    sudo usermod -a -G nginx ubuntu

    sudo service nginx restart

## Campos customizados
[Código em Javascript para cálculo do campo grau de severidade](https://gist.github.com/luizsanches/66347f67764ec1a6731b)

## Integrar com repositórios do GitLab, se estiverem no mesmo servidor ou via compartilhamento NFS
    sudo chmod o+rx em cada diretório da hierarquia até chegar no diretório do repositório

    /etc/init.d/unicorn_redmine restart

Ir na página para atualizar o nome dos colaboradores http://redmine.[dominio]/repositories/2/committers