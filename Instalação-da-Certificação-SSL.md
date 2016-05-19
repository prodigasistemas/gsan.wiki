## Procedimentos realizados no Ubuntu 14.04 LTS 

## Referências
    https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-14-04
   
    https://www.nginx.com/blog/free-certificates-lets-encrypt-and-nginx/
  
    https://letsecure.me/secure-web-deployment-with-lets-encrypt-and-nginx/

## Instalar o Nginx
[Página da wiki](https://github.com/prodigasistemas/gsan/wiki/Instala%C3%A7%C3%A3o-do-Ngnix)

**Download do cliente Let's Encrypt**

    sudo git clone https://github.com/letsencrypt/letsencrypt /opt/letsencrypt
    cd /opt/letsencrypt
    sudo ./letsencrypt-auto
    sudo service nginx reload

## Configurar arquivos 

**Caso não exista a pasta /var/www:**

    sudo mkdir /var/www/letsencrypt

**Obs.: Onde o são guardados os arquivos temporários e setado as permissões requeridas.**

## Configurar Arquivos do Nginx

**Criar arquivo e adicionar as configurações para o domínio:**

`` 
sudo vim /etc/letsencrypt/configs/[meu-dominio].conf 
``

    domains = www.[meu-domínio]                                                                

    rsa-key-size = 2048 # ou 4096                                                        

    server = https://acme-v01.api.letsencrypt.org/directory                             

    email = [INSIRA-AQUI-SEU-EMAIL]                                                                   

    text = True                                                                         
                                                                                                                                            
    authenticator = webroot  

    webroot-path = /var/www/letsencrypt/ 

**Permitir Let's Encrypt acesse arquivos temporários**

`` 
sudo vim /etc/nginx/conf.d/[meu-dominio].conf
`` 

    server {
        listen 80 default_server;
        server_name [meu-dominio];

        location ~ /.well-known {
            allow all;
        }

         ...
    }

**verificar sintaxe e restart no Nginx**
    
    sudo nginx -t && sudo nginx -s reload

**Requisitar a autenticação**
  
    cd /opt/letsencrypt
    sudo ./letsencrypt-auto --config /etc/letsencrypt/configs/[meu-dominio].conf certonly

**Verifique se as chaves foram criadas em:**

    /etc/letsencrypt/live/[meu-dominio]

## Adicionar certificado ao nginx

    sudo vim /etc/nginx/conf.d/[meu-dominio].conf
   
    server {
        listen 443 ssl default_server;
        server_name       [meu-dominio];
        root     /var/www/letsencrypt;

        ssl_certificate /etc/letsencrypt/live/[meu-dominio]/fullchain.pem;
        ssl_certificate_key /etc/letsencrypt/live/[meu-dominio]/privkey.pem;
        ...
    }

## Forçar o redirecionamento para HTTPS:

    server {
        listen 80;
        server_name [meu-dominio].com www.[meu-dominio].com;
        return 301 https://$host$request_uri;
    }

**verificar sintaxe e restart no nginx**

    sudo nginx -t && sudo nginx -s reload