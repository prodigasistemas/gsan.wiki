### Sequencia de etapas
1. Geração de rotas
2. Leitura das rotas
3. Processamento do arquivo de retorno
4. Processo de faturamento do grupo

### Geração de rotas
Nesta etapa, efetua-se a leitura de imóveis para o IS (Impressão Simultânea).

Para cada imóvel, é criada uma conta na situação PF (**Pré-Faturada**).

No arquivo de rotas, também são incluídos **imóveis informativos**, aqueles onde não serão criados registros de contas PF e, portanto, não podem ser cobrados.

***
Exemplos de imóveis informativos
* Cortados
* Em situação especial de faturamento: Quando, por algum motivo, um grupo de imóveis está impedido de receber água. Neste caso existe um período com datas inicial e final estabelecidas, e ao fim deste período, os imóveis voltam a ser passíveis de geração de contas com o status de pré-faturada.
* suprimidos

### Leitura de rotas
Trata-se da leitura do arquivo de retorno do IS. São consideradas as seguintes situações:
* Registro indica imóvel faturado e há impressão pelo próprio IS.<BR>
  Conta altera status de PF para NORMAL.
* Imóveis retidos <BR>
  Ocorre anormalidade, indicando imóvel não faturado. Consequentemente não há impressão.<BR>
  Conta continua com status NORMAL.
* Imóvel com endereço alternativo, que foi faturado, mas não houve impressão.<BR>
  Conta altera status de PF para NORMAL.

