## Instalar o Java JDK-6
[Página da wiki](https://github.com/prodigasistemas/gsan/wiki/Instala%C3%A7%C3%A3o-do-Java#openjdk-6)

## Instalar o PostgreSQL
[Página da wiki](https://github.com/prodigasistemas/gsan/wiki/Instala%C3%A7%C3%A3o-do-PostgreSQL)

## Instalar a Migração de Dados
[Página da wiki](https://github.com/prodigasistemas/gsan/wiki/Criando-Migra%C3%A7%C3%B5es-na-Base-de-Dados#instalar-pelo-console-do-linux)

## Executar a Migração de Dados
[Página da wiki](https://github.com/prodigasistemas/gsan-migracoes)

## Instalar o JBoss
[Página da wiki](https://github.com/prodigasistemas/gsan/wiki/Instala%C3%A7%C3%A3o-do-JBoss)

## Instalar o GSAN
    sudo apt-get install ant

    sudo su - jenkins # para que o usuário jenkins controle os arquivos do jboss

    wget https://github.com/prodigasistemas/gsan/archive/master.zip
    
    unzip master.zip

    rm master.zip
    
    cd gsan-master
    
    export JBOSS_GSAN=/opt/jboss
    
    export GSAN_PATH=$(pwd)
    
    cp build.properties.exemplo build.properties
    
    vim build.properties
      jboss.home=/opt/jboss
      jboss.deploy=/opt/jboss/server/default/deploy
      CaminhoReports=./reports
      build.manifest=./MANIFEST.MF
      gsan.tipo=Online
      gsan.versao=1.0.0

    /etc/init.d/jboss stop
    
    source scripts/build/build_gcom.sh

    /etc/init.d/jboss start