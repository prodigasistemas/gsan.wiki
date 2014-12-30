A função "Cobrança" no GSAN consiste em um conjunto de atividades e procedimentos que visam o recebimento dos débitos dos clientes da empresa de água e saneamento.

Este módulo foi concebido para que as ações de cobrança sejam planejadas e acompanhadas durante todo o seu ciclo.

O início das atividades da cobrança ocorre quando o documento faturado, seja uma conta mensal ou uma guia de pagamento, for entregue e ultrapassado o prazo do vencimento adicionado da tolerância definida no parâmetro da cobrança "Número de Dias entre o Vencimento e o Início da Cobrança"

A responsabilidade pelo débito pode ser atribuída ao inquilino, proprietário ou outro responsável, como também é permitido transferências de débitos e parcelamentos através de cartões de créditos, notas promissórias, boleto bancário e etc.

## Atividades previstas
Compreende as atividades de responsabilidade da área de cobrança de uma empresa de saneamento de água e esgoto:
* Controle dos documentos que não foram entregues aos clientes no prazo
* Controle os imóveis cujo responsável pelos pagamentos das contas mensais é um cliente responsável, ao invés do proprietário ou até mesmo do usuário do ambiente físico
* Monitoramento das ações de cobranças que podem ser efetuadas, como extrato de débito, avisa de corte, corte administrativo, corte físico, supressão, tamponamento, cobrança administrativa, cobrança judicial, fiscalização, entre outras
* Estabelecimento do ciclo de cobrança por grupos de clientes e a definição dos critérios de cobrança, por exemplo: regiões, valor do débito, quantidade de documentos em atraso
* O parcelamento de débito é uma operação efetuada no intuito de possibilitar a quitação do débito por parte do cliente. Este efetuará um pagamento no valor da entrada do acordo, o valor do saldo a ser pago deverá ser atualizado de acordo com os índices monetários, e também serão cobrados juros. Assim, o valor será parcelado facilitando o pagamento completo do débito
* Transferência de débitos entre os imóveis, desde que seja autorizado por um usuário responsável pela operação
* Controle dos pagamentos antecipados referentes a financiamentos e parcelamentos

## O que compõe a cobrança

### Critérios de Cobrança

Orienta a tomada de decisão para que que seja executada a ação de cobrança, atingindo um grupo específico de imóveis.

São as normas que podem ser utilizadas pela empresa para efetuar a cobrança dos débitos dos clientes associados aos imóveis.

### Ação de Cobrança
Define as situações de cobrança para um imóvel, visando flexibilizar as condições firmadas entre a empresa e os consumidores.

Entre outras características, uma ação de cobrança deve possuir um critério, validade em dias e tipo de documento a ser gerado. Também pode compor cronograma.

Exemplos: emissão do aviso de débito, emissão do aviso de corte, emissão do aviso de tamponamento, corte administrativo, corte físico, supressão parcial, supressão total, tamponamento do esgoto, registro no SPC, registro no SERASA e cartas de comunicação de cobrança bancária.

### Atividade de cobrança
Define como será executada a ação de cobrança.

Entre outras características, a atividade deve fazer parte de um processo, pode compor cronograma e possuir uma predecessora.

### Cronograma de Cobrança
Um cronograma de cobrança é direcionado a um grupo em referência específica.

Além disso, são estabelecidas as ações e as atividades com as datas prováveis para realização.

### Comando de Ação de Cobrança

Forma que a empresa direciona o cliente a efetuar o pagamento dos débitos.

Permite comandar a execução da ação de cobrança e suas respectivas atividades, previamente cadastradas.

Os comandos se dividem em dois tipos:

* Cronograma: As ações que são periodicamente efetuadas poderão ser previamente agendadas em um cronograma das atividades de cobrança. 

* Eventual: Existem  atividades que podem ocorrer esporadicamente, sem a possibilidade de um planejamento. Exemplo: Emissão de comunicados.

## Comandando uma cobrança por cronograma

Para criar o comando de cobrança baseado em um cronograma, primeiramente, é necessário definir o grupo e a referência desta cobrança.

Estas duas informações são recuperadas no cadastro de [Cronogramas de Cobrança](https://github.com/prodigasistemas/gsan/wiki/Cobrança#cronograma-de-cobrança)

Após definir qual o tipo do comando, deve-se definir a ação e para qual grupo de cobrança.

Recupera cobranca.cobranca_acao. Ex: Aviso de corte

E com referencia de cobranca_grupo_crg_mes recupera o cobranca_acao_cronograma

Para resgatar as atividades de cobrança
Deve existir
1. registro de CobrancaAcaoAtividadeCronograma para a atividada
2. todos os registros de CobrancaAcaoAtividadeCronograma devem ter data de realizacao nula
3. Atividade não possuir predecessora
   ou se possuir, que a predecessora tenha registro em CobrancaAcaoAtividadeCronograma, mas que data de realizacao NÃO seja nula

