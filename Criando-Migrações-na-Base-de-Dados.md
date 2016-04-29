O controle da evolução da base de dados é um dos desafios no desenvolvimento de sistemas. 

E as metodologias e ferramentas utilizadas para acompanhar a evolução do código não são eficazes para lidar com base de dados.

A fim de tornar essa tarefa simples e eficiente, optou-se pelo uso da ferramenta [MyBatis Schema Migration System](http://mybatis.github.io/migrations/), que dentre outras vantagens:
* permite que os desenvolvedores trabalhem independentemente sem que ocorram conflitos;
* trabalha com base de dados novas ou existentes.

## Preparando o ambiente

Descompacte o arquivo [mybatis-migrations-3.2.0.zip](https://github.com/mybatis/migrations/releases/download/mybatis-migrations-3.2.0/mybatis-migrations-3.2.0.zip) contido no repositório.
### Registrando as bibliotecas
Após descompactar o arquivo mybatis-migrations-3.2.0.zip, adicione o caminho dos arquivos .jar no seu CLASSPATH, ou copie as bibliotecas mybatis-3.2.4.jar e mybatis-migrations-3.2.0.jar para os seguintes destinos, de acordo com o sistema operacional:
* Windows: copie para a pasta jre/lib/ext da instalação do java
* Mac/OS: copie para a pasta /Library/Java/Extensions
* Linux: copie para a pasta <instalacao_java>/jre/lib/ext. Normalmente, a pasta fica em /usr/lib/
  
  Dica: java -version mostra qual a versão em uso

### Instalando o programa

Adicione o caminho da basta bin do mybatis na variável de ambiente PATH do seu sistema operacional, ou siga as instruções abaixo:

* Windows
  
  Crie uma variável de ambiente MIGRATIONS_HOME apontando para a pasta onde o arquivo mybatis-migrations-3.2.0.zip foi descompactado

  Altere a variável PATH acrescentando %MIGRATIONS_HOME%\bin
  
* Mac/OS e Linux

  Copie o arquivo migrate.sh para a pasta bin ou usr/local/bin usando o usuário root

### Teste da instalação
  
  Para saber se a instalação foi bem sucedida, abra uma tela do terminal e execute o commando **migrate**. O resultado deve ser um guia de uso do programa.

Observação: Caso apareça a mensagem `Unrecognized VM option '-UseGCOverheadLimit' Could not create the Java virtual machine.`, edite o arquivo do programa contendo o script, retirando este parâmetro.

## Instalar pelo console do Linux 
http://www.mybatis.org/migrations/

    wget https://github.com/mybatis/migrations/releases/download/mybatis-migrations-3.2.0/mybatis-migrations-3.2.0.zip

    sudo apt-get -y install unzip

    unzip mybatis-migrations-3.2.0.zip

    sudo mv mybatis-migrations-3.2.0 /opt/mybatis-migrations

    rm mybatis-migrations-3.2.0.zip

    cd $JAVA_HOME/jre/lib/ext

    sudo ln -s /opt/mybatis-migrations/lib/mybatis-3.2.4.jar

    sudo ln -s /opt/mybatis-migrations/lib/mybatis-migrations-3.2.0.jar

    cd /usr/bin

    sudo ln -s /opt/mybatis-migrations/bin/migrate

    cd ~

    migrate info

## Configuração das bases de dados

  O GSAN possui as bases de dados comercial e gerencial. No momento, cada uma das bases possuem três arquivos de configuração para os ambientes de desenvolvimento, homologação e produção.

  Na  pasta [environments](https://github.com/prodigasistemas/gsan-migracoes/tree/master/comercial/environments) da base comercial existem os arquivos development.exemplo.properties, stage.exemplo.properties e production.exemplo.properties.

  O desenvolvedor deve copiar estes arquivos para outros sem o nome 'exemplo', resultando em development.properties, stage.properties e production.properties. E nestes arquivos, colocar caminho do banco, usuário e senha, de acordo com os ambientes.

  É necessário fazer o mesmo com a base [gerencial](https://github.com/prodigasistemas/gsan-migracoes/tree/master/gerencial).

  Agora, em uma janela do terminal, acesse a pasta de migrações do comercial e digite o comando **migrate status**. Este comando exibe quais migrações já foram executadas ou estão pendentes.

OBS: Mybatis adota o ambiente de desenvolvimento como padrão.

  Caso queira definir o ambiente de homologação, por exemplo, use o parâmetro --env=stage.

## Inicialização do ambiente
  
  Como estamos trabalhando com uma base de dados existente, precisamos definir um ponto de partida para nossa API. O arquivo **bootstrap.sql** possui o script com a estrutura inicial das bases. Portanto, antes de executar qualquer migração, execute o comando **migrate bootstrap**.

## Migrações

* Criando migrações (**migrate new**)

  O comando **migrate new 'nome da migração'** cria um novo arquivo para escrever os scripts de alteração do banco de dados. Importante ressaltar a necessidade de escrever o script de desfazimento (UNDO) da alteração.

 Observe que no nome do arquivo, é inserido um timestamp para controle da ordem das migrações.
 
* Executando migrações (**migrate up** e **migrate down**)

  Para executar todas as migrações pendentes, digite o comando **migrate up**.

  Para desfazer uma migração, use o comando **migrate down**.