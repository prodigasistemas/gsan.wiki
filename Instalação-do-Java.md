## Instalação das JDKs

### OpenJDK-6
    sudo apt-get install openjdk-6-jdk

### JDK-6 da Oracle
http://www.oracle.com/technetwork/java/javase/downloads/java-archive-downloads-javase6-419409.html#jdk-6u45-oth-JPR

**Faça o download no computador local**

    scp jdk-6u45-linux-x64.bin <usuario@ip-do-servidor>:~

    ssh <usuario@ip-do-servidor>

    bash jdk-6u45-linux-x64.bin

    sudo mv jdk1.6.0_45/ /usr/lib/jvm

    sudo chown -R root:root /usr/lib/jvm/jdk1.6.0_45/

    sudo ln -s /usr/lib/jvm/jdk1.6.0_45/ /usr/lib/jvm/java-6

### OpenJDK-7
    sudo apt-get install openjdk-7-jdk

### JDK-7 da Oracle
http://www.oracle.com/technetwork/pt/java/javase/downloads/jdk7-downloads-1880260.html

    ssh <usuario@ip-do-servidor>

    VERSAO_JAVA=7u80

    PASTA_JAVA=jdk1.7.0_80

    wget --no-cookies --no-check-certificate --header "Cookie:oraclelicense=accept-securebackup-cookie&gpw_e24=http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html" "http://download.oracle.com/otn-pub/java/jdk/$VERSAO_JAVA-b15/jdk-$VERSAO_JAVA-linux-x64.tar.gz"

    tar -xvzf jdk-$VERSAO_JAVA-linux-x64.tar.gz

    sudo mv $PASTA_JAVA /usr/lib/jvm

    sudo chown -R root:root /usr/lib/jvm/$PASTA_JAVA

    sudo ln -s /usr/lib/jvm/$PASTA_JAVA /usr/lib/jvm/java-7

### JDK-8 da Oracle
http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html

    ssh <usuario@ip-do-servidor>

    VERSAO_JAVA=8u73

    PASTA_JAVA=jdk1.8.0_73

    wget --no-cookies --no-check-certificate --header "Cookie:oraclelicense=accept-securebackup-cookie&gpw_e24=http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html" "http://download.oracle.com/otn-pub/java/jdk/$VERSAO_JAVA-b02/jdk-$VERSAO_JAVA-linux-x64.tar.gz"

    tar -xvzf jdk-$VERSAO_JAVA-linux-x64.tar.gz

    sudo mv $PASTA_JAVA /usr/lib/jvm

    sudo chown -R root:root /usr/lib/jvm/$PASTA_JAVA

    sudo ln -s /usr/lib/jvm/$PASTA_JAVA /usr/lib/jvm/java-8
