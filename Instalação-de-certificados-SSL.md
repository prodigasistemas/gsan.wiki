## Procedimentos realizados no Ubuntu 14.04 LTS

## Referências
* https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-14-04  
* https://www.nginx.com/blog/free-certificates-lets-encrypt-and-nginx/
* https://letsecure.me/secure-web-deployment-with-lets-encrypt-and-nginx/

## Instalar o Nginx
[Página da wiki](https://github.com/prodigasistemas/gsan/wiki/Instala%C3%A7%C3%A3o-do-Ngnix)

## Download do cliente Let's Encrypt

    sudo apt-get install git
    sudo git clone https://github.com/letsencrypt/letsencrypt /opt/letsencrypt
    cd /opt/letsencrypt
    sudo ./letsencrypt-auto
    sudo service nginx reload

## Configurar arquivos do Nginx

``
sudo mkdir -p /etc/letsencrypt/configs
``

`` 
sudo vim /etc/letsencrypt/configs/[meu-dominio].conf
``

    domains = [meu-domínio]

    rsa-key-size = 4096

    server = https://acme-v01.api.letsencrypt.org/directory

    email = [INSIRA-AQUI-SEU-EMAIL]

    text = True

    authenticator = webroot

    webroot-path = /var/www/[PROJETO]/public

## Permitir Let's Encrypt acessar arquivos temporários

`` 
sudo vim /etc/nginx/conf.d/[meu-dominio].conf
`` 

    server {
        listen       80;
        server_name  [meu-dominio];
        root         /var/www/[PROJETO]/public;

        location ~ /.well-known/acme-challenge {
            allow all;
        }

        ...
    }

## Verificar sintaxe e reiniciar o Nginx
    
    sudo nginx -t && sudo nginx -s reload

## Requisitar o certificado

    sudo /opt/letsencrypt/letsencrypt-auto --config /etc/letsencrypt/configs/[meu-dominio].conf certonly

### Você receberá a mensagem abaixo. Digite 'A' para confirmar

    -------------------------------------------------------------------------------

    Please read the Terms of Service at

    https://letsencrypt.org/documents/LE-SA-v1.1.1-August-1-2016.pdf. You must agree

    in order to register with the ACME server at

    https://acme-v01.api.letsencrypt.org/directory

    -------------------------------------------------------------------------------

    (A)gree/(C)ancel: A

    IMPORTANT NOTES:

     - Congratulations! Your certificate and chain have been saved at

     /etc/letsencrypt/live/[meu-dominio]/fullchain.pem. ...

## Verificar se as chaves do certificado foram criadas

    ls /etc/letsencrypt/live/[meu-dominio]

## Adicionar certificado ao Nginx

    sudo vim /etc/nginx/conf.d/[meu-dominio].conf
   
    server {
        listen       80;
        listen       443 ssl http2;
        server_name  [meu-dominio];
        root         /var/www/[PROJETO]/public;

        ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
        ssl_ciphers EECDH+AES128:RSA+AES128:EECDH+AES256:RSA+AES256:EECDH+3DES:RSA+3DES:!MD5;
        ssl_prefer_server_ciphers on;

        ssl_certificate /etc/letsencrypt/live/[meu-dominio]/fullchain.pem;
        ssl_certificate_key /etc/letsencrypt/live/[meu-dominio]/privkey.pem;
        ssl_trusted_certificate /etc/letsencrypt/live/[meu-dominio]/chain.pem;

        add_header Strict-Transport-Security "max-age=31557600; includeSubDomains";
        add_header X-Content-Type-Options "nosniff" always;
        add_header X-Frame-Options "SAMEORIGIN" always;
        add_header X-Xss-Protection "1";
        add_header Public-Key-Pins 'pin-sha256="YLh1dUR9y6Kja30RrAn7JKnbQG/uEtLMkBgFF2Fuihg="; pin-sha256="sRHdihwgkaib1P1gxX8HFszlD+7/gTfNvuAybgLPNis="; max-age=5184000; includeSubDomains';

        ssl_stapling on;
        ssl_stapling_verify on;

        location / {
            proxy_set_header Host $host;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
            proxy_set_header X-Forwarded-Ssl on; # Optional
            proxy_set_header X-Forwarded-Port $server_port;
            proxy_set_header X-Forwarded-Host $host;

            if ($scheme = http) {
                return 301 https://$server_name$request_uri;
            }
        }

        ...
    }

## Verificar mais uma vez a sintaxe e reiniciar o Nginx
    sudo nginx -t && sudo nginx -s reload

## Programar renovação automática dos certificados
    sudo crontab -e

    30 2 * * 1 /opt/letsencrypt/letsencrypt-auto renew >> /var/log/le-renew.log

    35 2 * * 1 /etc/init.d/nginx reload

## Verificar se o site está seguro
* https://www.ssllabs.com/ssltest
* https://securityheaders.io
* https://ssldecoder.org