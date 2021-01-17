## Procedimentos realizados no Ubuntu 14.04 LTS

## Referências
* https://certbot.eff.org/lets-encrypt/ubuntubionic-nginx

## Instalar o Nginx
[Página da wiki](https://github.com/prodigasistemas/gsan/wiki/Instala%C3%A7%C3%A3o-do-Ngnix)

## Instalar o Let's Encrypt
    sudo apt-get update
    sudo apt-get install software-properties-common
    sudo add-apt-repository universe
    sudo add-apt-repository ppa:certbot/certbot
    sudo apt-get update
    sudo apt-get install python-certbot-nginx

## Configurar os certificados. Siga as instruções com atenção.
    sudo certbot --nginx

## Verificar mais uma vez a sintaxe e reiniciar o Nginx
    sudo nginx -t && sudo nginx -s reload

## Programar renovação automática dos certificados
    sudo crontab -e

    30 2 * * 1 certbot renew >> /var/log/letsencrypt/renew.log

    35 2 * * 1 /etc/init.d/nginx reload

## Verificar se o site está seguro
* https://www.ssllabs.com/ssltest
* https://securityheaders.com
* https://ssldecoder.org