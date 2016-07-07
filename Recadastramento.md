# Processo do Recadastramento

## 1. Geração das Tabelas Temporárias e Arquivo de Rota
* O primeiro passo do Recadastramento é executar a funcionalidade **Gerar Arquivo Atualizacao Cadastral** no menu `Gsan -> Cadastro -> Atualizacao Cadastral -> Gerar Arquivo Atualizacao Cadastral`;
* Essa funcionalidade irá iniciar um processo Batch (código 177) responsável por gerar tabelas temporárias contendo a cópia dos dados dos imóveis e clientes que serão recadastrados e ao final do processo irá gerar o arquivo de rota contendo essas informações;
* As tabelas temporárias e arquivo de rota se encontram no esquema de `cadastro`:
  - Dados dos Cliente: `cadastro.cliente_atlz_cadastral`
  - Dados de Telefone do Cliente: `cadastro.cliente_fone_atlz_cad`
  - Dados do Imóvel: `cadastro.imovel_atlz_cadastral`
  - Dados de Ramo de Atividade do Imóvel: `cadastro.imovel_ramo_ativ_atlz_cad`
  - Dados de Subcategoria do Imóvel: `cadastro.imovel_subcatg_atlz_cad`
  - Arquivo de Rota: `cadastro.arquivo_texto_atlz_cad`
  

2. Baixar o arquivo de rota na funcionalidade Consultar Arquivo Atualizacao Cadastral;

3. Carregar esse arquivo de rota no celular e ir pra campo coletar os dados. Em seguida, gerar o arquivo de retorno contendo os dados coletados;

4. Carregar esse arquivo de retorno (gerado pelo celular) na funcionalidade Carregar Arquivo Retorno;

5. Aprovar os imóveis transmitidos;

6. Rodar o processo de atualização cadastral (processo = 507).

## Layouts

* Envio: https://github.com/prodigasistemas/gsan-negocio/blob/master/recadastramento/layout/Layout_Envio.xlsx
* Retorno: https://github.com/prodigasistemas/gsan-negocio/blob/master/recadastramento/layout/Layout_Retorno.xlsx

## Scripts de Banco de Dados

* https://github.com/prodigasistemas/gsan-negocio/tree/master/recadastramento/scripts