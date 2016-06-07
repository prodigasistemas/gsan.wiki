## Instalar o servidor web Nginx
http://nginx.org/en/linux_packages.html

    curl -L http://nginx.org/keys/nginx_signing.key 2> /dev/null | sudo apt-key add - &>/dev/null

    echo "deb http://nginx.org/packages/ubuntu/ $(lsb_release -cs) nginx" | sudo tee /etc/apt/sources.list.d/nginx.list

    sudo apt-get update

    sudo apt-get -y install nginx