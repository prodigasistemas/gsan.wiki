O controle da evolução da base de dados é um dos desafios no desenvolvimento de sistemas. 

E as metodologias e ferramentas utilizadas para acompanhar a evolução do código não são eficazes para lidar com base de dados.

A fim de tornar essa tarefa simples e eficiente, optou-se pelo uso da ferramenta [MyBatis Schema Migration System](http://mybatis.github.io/migrations/), que dentre outras vantagens:
* permite que os desenvolvedores trabalhem independentemente sem que ocorram conflitos;
* trabalha com base de dados novas ou existentes.

## Preparando o ambiente

Descompacte o [arquivo](https://github.com/prodigasistemas/gsan/migrations) contido no repositório.
### Registrando as bibliotecas
Após descompactar o arquivo mybatis-migrations-3.2.0.zip, copie as bibliotecas mybatis-3.2.4.jar e mybatis-migrations-3.2.0.jar para os seguintes destinos, de acordo com o sistema operacional:
* Windows: copie para a pasta lib/ext da instalação do java
* Mac/OS: copie para a pasta /Library/Java/Extensions

### Instalando o programa
* Windows
  
  Crie uma variável de ambiente MIGRATIONS_HOME apontando para a pasta onde o arquivo mybatis-migrations-3.2.0.zip foi descompactado

  Altere a variável PATH acrescentando %MIGRATIONS_HOME%\bin
  
* Mac/OS

  Copie o arquivo migrate.sh para a pasta bin usando o usuário root

## Configuração das bases de dados

  O GSAN possui as bases de dados comercial e gerencial. No momento, cada uma das bases possuem três arquivos de configuração para os ambientes de desenvolvimento, homologação e produção.

  Na  pasta [environments](https://github.com/prodigasistemas/gsan/migrations/comercial/environments) da base comercial existem os arquivos development.exemplo.properties, stage.exemplo.properties e production.exemplo.properties.

  O desenvolvedor deve copiar estes arquivos para outros sem o nome 'exemplo', resultando em development.properties, stage.properties e production.properties. E nestes arquivos, colocar caminho do banco, usuário e senha, de acordo com os ambientes.

## Criando migrações

  Se tudo 
