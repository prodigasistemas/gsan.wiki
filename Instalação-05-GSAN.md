## Requisitos
    Ubuntu 14.04 LTS ou Superior
    10 GB de espaço em Disco Rígido
    4 GB de memória RAM

## Instalação do JBOSS
http://sourceforge.net/projects/jboss/files/JBoss/JBoss-4.0.1SP1/

**Arquivo :** jboss-4.0.1sp1

**Descrição:** Community driven projects featuring the latest innovations for cutting edge apps. Our flagship project JBoss AS is the leading Open Source, standards-compliant, Java EE based application server implemented in 100% Pure Java.

**Descompacte o arquivo jboss-4.0.1sp1.zip**

## Configurações do Jboss

**Dados de Conexão**

O primeiro passo é adicionar as configurações do datasource para a conexão com o banco de dados.

Para configurar o datasource, crie o arquivo postgres-ds.xml na pasta ../jboss-4.0.1sp1/server/default/deploy:


    <?xml version="1.0" encoding="UTF-8"?>

    <datasources>
		<local-tx-datasource>
		    <jndi-name>PostgresDS</jndi-name>
		    <connection-url>jdbc:postgresql://****0.0.0.0****/gsan_comercial</connection-url>
		        <driver-class>org.postgresql.Driver</driver-class>
		    <user-name>**login**</user-name>
		    <password>**senha**</password>
		    <min-pool-size>5</min-pool-size>
		    <max-pool-size>200</max-pool-size>
		    <idle-timeout-minutes>2</idle-timeout-minutes>
		    <prepared-statement-cache-size>40</prepared-statement-cache-size>
		</local-tx-datasource>

		<local-tx-datasource>
		    <jndi-name>PostgresGerencialDS</jndi-name>
		    <connection-url>jdbc:postgresql://**0.0.0.0**/gsan_gerencial</connection-url>
		        <driver-class>org.postgresql.Driver</driver-class>
		    <user-name>**login**</user-name>
		    <password>**senha**</password>
		</local-tx-datasource>
    </datasources>


**Substitua os dados de conexão do banco de dados, como ip, porta, login e senha**
