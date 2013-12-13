### Sequencia de etapas
1. Geração de rotas
2. Leitura das rotas
3. Processamento do arquivo de retorno
4. Processo de faturamento do grupo

### 1. Geração de rotas
Nesta etapa, efetua-se a consulta de imóveis para geração do arquivo de rotas. Este arquivo será lido pelo IS (Impressão Simultânea).

Serão incluídos no arquivo imóveis com as seguintes situações:
* Ligados
* Não ligados, mas que possuem débitos
* [Imóveis informativos](https://github.com/prodigasistemas/gsan/wiki/Glossário#imóveis-informativos)

Para imóveis ligados ou que possuam débitos, é criada uma conta na situação PF (Pré-Faturada).

Os imóveis informativos, aqueles onde não serão criados registros de contas PF e, portanto, não podem ser cobrados.

***
Exemplos de imóveis informativos
* Cortados
* Em situação especial de faturamento: Quando, por algum motivo, um grupo de imóveis está impedido de receber água. Neste caso existe um período com datas inicial e final estabelecidas, e ao fim deste período, os imóveis voltam a ser passíveis de geração de contas com o status de pré-faturada.
* suprimidos

### 2. Leitura de rotas
Durante a leitura são consideradas as seguintes situações:
* Processamento normal<BR>
  Registro indica imóvel faturado e há impressão pelo próprio IS.<BR>
  Conta altera status de PF para NORMAL.
* Imóveis retidos <BR>
  Onde ocorre anormalidade, ou seja, o imóvel não foi faturado. E consequentemente não há impressão.<BR>
  Conta continua com status PF.
* Com endereço alternativo<BR>
  Aquele que foi faturado, mas não houve impressão.<BR>
  Conta altera status de PF para NORMAL.

### 3. Processamento do arquivo de retorno do IS
Para todos os imóveis registra informações da leitura, sincronizando os status armazenados no arquivo com os da base de dados:
* para contas no status PF, não precisa fazer alteração;
* altera apenas as contas que foram para status NORMAL.

### 4. Faturamento de grupo
Concilia as contas pré-faturadas com as informações do arquivo de leitura de campo. Após isso, fatura as contas e altera o status de PF para NORMAL.

Consulta todas as contas não impressas (incluindo aquelas com endereço alternativo), e gera um arquivo para impressão.




