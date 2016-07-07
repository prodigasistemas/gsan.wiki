## Resumo do Processo de Recadastramento

### 1. Geração das Tabelas Temporárias e Arquivo de Rota
* O primeiro passo do Recadastramento é executar a funcionalidade **Gerar Arquivo Atualizacao Cadastral** no menu `Gsan -> Cadastro -> Atualizacao Cadastral -> Gerar Arquivo Atualizacao Cadastral`;
* Essa funcionalidade irá iniciar o processo Batch `Executar Comando de Negativação` (código 177) responsável por gerar tabelas temporárias contendo a cópia dos dados dos imóveis e clientes que serão recadastrados e ao final do processo irá gerar o arquivo de rota contendo essas informações;
* As tabelas temporárias e arquivo de rota se encontram no esquema de `cadastro`:
  - Dados dos Cliente: `cadastro.cliente_atlz_cadastral`
  - Dados de Telefone do Cliente: `cadastro.cliente_fone_atlz_cad`
  - Dados do Imóvel: `cadastro.imovel_atlz_cadastral`
  - Dados de Ramo de Atividade do Imóvel: `cadastro.imovel_ramo_ativ_atlz_cad`
  - Dados de Subcategoria do Imóvel: `cadastro.imovel_subcatg_atlz_cad`
  - Arquivo de Rota: `cadastro.arquivo_texto_atlz_cad`
  

### 2. Arquivo de Rota
* Após a conclusão do processo 177, o arquivo de rota deve ser baixado na funcionalidade **Consultar Arquivo Atualizacao Cadastral** no menu `Gsan -> Cadastro -> Atualizacao Cadastral -> Consultar Arquivo Atualizacao Cadastral`, e em seguida deve ser carregado no aplicativo de [Recadastramento](https://github.com/prodigasistemas/recadastramento-android);

### 3. Carregar Arquivo de Retorno
* Ao finalizar uma rota através do aplicativo de Recadastramento, deverá ser gerado um Arquivo de Retorno para ser carregado na funcionalidade **Carregar Arquivo Retorno** no menu `Gsan -> Cadastro -> Atualizacao Cadastral -> Carregar Arquivo Retorno`;

### 4. Consultar Movimento
* Após o carregamento do arquivo de retorno, os dados estarão disponível para serem consultados e aprovados na tela **Consultar Movimento** no menu `Gsan -> Cadastro -> Atualizacao Cadastral -> Consultar Movimento`;
* Essa funcionalidade permite ao usuário visualizar a informação Anterior e Atual do Imóvel e Clientes relacionados e decidir se aprovará o recadastramento do Imóvel.

### 5. Processo de Atualização Cadastral
* Para executar o último passo do Recadastramento deverá ser iniciado o processo **Atualização Cadastral** (código 507), que será responsável por atualizar com as novas informações todos os imóveis aprovados.

## Layouts

* Envio: https://github.com/prodigasistemas/gsan-negocio/blob/master/recadastramento/layout/Layout_Envio.xlsx
* Retorno: https://github.com/prodigasistemas/gsan-negocio/blob/master/recadastramento/layout/Layout_Retorno.xlsx

## Scripts de Banco de Dados

* https://github.com/prodigasistemas/gsan-negocio/tree/master/recadastramento/scripts