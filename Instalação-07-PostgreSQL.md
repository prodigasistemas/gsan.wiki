## Instalar o PostgreSQL 9.3
http://www.postgresql.org/

    sudo apt-get update

    sudo apt-get -y install postgresql-9.3 postgresql-contrib-9.3

## Configurar o locale para LATIN1
    sudo su -

    echo "pt_BR ISO-8859-1" >> /var/lib/locales/supported.d/local
    echo 'LANG="pt_BR"' >> /etc/environment
    echo 'LANGUAGE="pt_BR:pt:en"' >> /etc/environment

    echo 'LANG="pt_BR"' > /etc/default/locale
    echo 'LANGUAGE="pt_BR:pt:en"' >> /etc/default/locale

    echo "pt_BR           pt_BR.ISO-8859-1" >> /etc/locale.alias

    locale-gen

    dpkg-reconfigure locales

    reboot

## Recriar o cluster com locale LATIN1
http://makandracards.com/makandra/18643-how-the-change-the-locale-of-a-postgresql-cluster

    sudo pg_dropcluster --stop 9.3 main

    sudo pg_createcluster --locale pt_BR.ISO-8859-1 --start 9.3 main

## Configurações do GSAN
    sudo su - postgres

    mkdir /var/lib/postgresql/9.3/indices

    chmod 700 /var/lib/postgresql/9.3/indices

    createdb --encoding=LATIN1 --tablespace=pg_default -e gsan_comercial

    createdb --encoding=LATIN1 --tablespace=pg_default -e gsan_gerencial

    psql -c "ALTER USER Postgres WITH PASSWORD '[SENHA-PARA-O-USUARIO-POSTGRES]';"

    psql -c "CREATE TABLESPACE indices LOCATION '/var/lib/postgresql/9.3/indices';"

    exit