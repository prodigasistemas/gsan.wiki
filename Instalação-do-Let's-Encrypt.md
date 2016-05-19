## Requisitos
    Ubuntu 14.04 LTS 
    Nginx 

## Instalar o Nginx
[Página da wiki](https://github.com/prodigasistemas/gsan/wiki/Instala%C3%A7%C3%A3o-do-Ngnix)

**Download do cliente Let's Encrypt**

    sudo git clone https://github.com/letsencrypt/letsencrypt /opt/letsencrypt
    cd /opt/letsencrypt
    sudo ./letsencrypt-auto
    sudo service nginx reload

## Configurar arquivos 

**Caso nao exista a pasta /var/www:**

    	mkdir /var/www/letsencrypt

**Obs.: Onde o são guardados os arquivos temporários e ajusta as permissões requeridas.**

## Configurar Arquivos do Nginx

**Criar arquivo e adicionar as configurações para o domínio:**

`` 
sudo vim /etc/letsencrypt/configs/meu-dominio.conf 
``

    domains = www.meu-domínio                                                                

    rsa-key-size = 2048 # ou 4096                                                        

    server = https://acme-v01.api.letsencrypt.org/directory                             

    email = meu-email                                                                   

    text = True                                                                         
                                                                                                                                            
    authenticator = webroot  

    webroot-path = /var/www/letsencrypt/ 

**Permitir Let's Encrypt acesse arquivos temporários**

`` 
sudo vim /etc/nginx/conf.d/meu-dominio.conf
`` 

    server {
    listen 80 default_server;
    server_name meu-dominio;

    location ~ /.well-known {
                allow all;
        }
    ...
    }

**verificar sintaxe e restart no nginx**
    
    sudo nginx -t && sudo nginx -s reload

**Requisitar os certificados**
  
    cd /opt/letsencrypt
    ./letsencrypt-auto --config /etc/letsencrypt/configs/meu-dominio.conf certonly

**Verifique se as chaves foram criadas em:**

    /etc/letsencrypt/live/my-domain

## Adicionar certificado ao nginx

    sudo vim /etc/nginx/conf.d/meu-dominio.conf
   
    server {
    listen 443 ssl default_server;
    server_name       meu-dominio;
    root     /var/www/letsencrypt;

    ssl_certificate /etc/letsencrypt/live/my-domain/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/my-domain/privkey.pem;
    ...
    }

## Forçar o SSL:

    server {
    listen 80;
    server_name meu-dominio.com www.meu-dominio.com;
    return 301 https://$host$request_uri;
    }

**verificar sintaxe e restart no nginx**

    sudo nginx -t && sudo nginx -s reload