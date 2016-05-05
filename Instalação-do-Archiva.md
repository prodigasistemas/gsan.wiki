# Apache Archiva - Gerenciado de Repositórios Java
http://archiva.apache.org/docs/2.2.0/adminguide/standalone.html

## Instalar o Java JDK-7
[Página da wiki](https://github.com/prodigasistemas/gsan/wiki/Instala%C3%A7%C3%A3o-do-Java#openjdk-7)

## Instalar o Archiva
    wget http://mirror.nbtelecom.com.br/apache/archiva/2.2.0/binaries/apache-archiva-2.2.0-bin.zip

    unzip apache-archiva-2.2.0-bin.zip

    sudo mv apache-archiva-2.2.0 /opt/apache-archiva

    vim /opt/apache-archiva/conf/jetty.xml
      <Set name="port"><SystemProperty name="jetty.port" default="8070"/></Set>

    cd /etc/init.d

    sudo ln -s /opt/apache-archiva/bin/archiva

    sudo update-rc.d archiva defaults 80

    sudo service archiva start

## Instalar o Nginx
[Página da wiki](https://github.com/prodigasistemas/gsan/wiki/Instala%C3%A7%C3%A3o-do-Ngnix)

## Configurar o host no servidor web Ngnix
``
    vim /etc/nginx/conf.d/archiva.conf
``

    server {
        listen 80;
        server_name archiva.dominio;
        access_log        	/var/log/nginx/archiva.access.log;
        error_log         	/var/log/nginx/archiva.error.log;

        location / {
            proxy_set_header    	Host $host;
            proxy_set_header    	X-Real-IP $remote_addr;
            proxy_set_header    	X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header    	X-Forwarded-Proto $scheme;

            proxy_pass      	http://localhost:8070;
            proxy_read_timeout  90;
            proxy_redirect  	http://localhost:8070 http://archiva.[dominio];
        }
    }

``
sudo service nginx restart
``

## Criação do usuário admin
http://archiva.[dominio]/#open-admin-create-box
