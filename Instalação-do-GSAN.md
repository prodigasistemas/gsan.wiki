# Instalação do GSAN

## Instalar o Java JDK 6
    sudo apt-get install openjdk-6-jdk

## Instalar o PostgreSQL
[Página da wiki](https://github.com/prodigasistemas/gsan/wiki/Instala%C3%A7%C3%A3o-07-PostgreSQL)

## Instalar a Migração de Dados
[Página da wiki](https://github.com/prodigasistemas/gsan/wiki/Criando-Migra%C3%A7%C3%B5es-na-Base-de-Dados#instalar-pelo-console-do-linux)

## Executar a Migração de Dados
[Página da wiki](https://github.com/prodigasistemas/gsan-migracoes)

## Instalar o JBoss
[Página da wiki](https://github.com/prodigasistemas/gsan/wiki/Instala%C3%A7%C3%A3o-05-JBoss)

## Instalar o GSAN
    sudo apt-get install ant

    wget https://github.com/prodigasistemas/gsan/archive/master.zip
    
    unzip master.zip
    
    cd gsan-master
    
    export JBOSS_GSAN=/opt/jboss
    
    export GSAN_PATH=$(pwd)
    
    cp build.properties.exemplo build.properties
    
    vim build.properties
      jboss.home=$JBOSS_GSAN
      jboss.deploy=$JBOSS_GSAN/server/default/deploy
      CaminhoReports=$(pwd)/reports
      build.manifest=$(pwd)/MANIFEST.MF
      gsan.tipo=Online
      gsan.versao=1.0.0  
    
    source scripts/build/build_gcom.sh