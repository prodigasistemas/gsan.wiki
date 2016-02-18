## Instalar o interpretador da linguagem Ruby
https://rvm.io/rvm/install

    sudo apt-get -y install curl

    sudo gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3

    curl -sSL https://get.rvm.io | sudo bash -s stable

    source /etc/profile.d/rvm.sh

    sudo usermod -a -G rvm $USER

    rvmsudo rvm install 2.2.4

    rvmsudo rvm alias create default 2.2.4

    echo "gem: --no-rdoc --no-ri" | sudo tee /etc/gemrc

    exit # sair e entrar novamente na sessão