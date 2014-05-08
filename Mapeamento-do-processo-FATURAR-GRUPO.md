O processo Faturar Grupo, é executado pelo método faturarGrupoFaturamento, que se encontra na classe ControladorFaturamentoFINAL. 

Esse método, recebe como parâmetro, a lista de rotas a serem processadas (Rotas vinculadas ao processo, através da classe FaturamentoAtivCronRota, para a atividade Faturar Grupo - id 5 - para a referência e grupo a faturar), o grupo de faturamento a ser processado, e outros parâmetros.

Para cada rota a ser processada, são executados alguns métodos para preparar o ambiente para faturar o grupo. Esses passos são os seguintes:

* Apagar os dados das contas nas situações NORMAL e PRE FATURADA
* Apagar os dados de Simulação de Faturamento para referência atual
* Se for faturamento antecipado, apaga contas e dados de simulação do faturamento, para o mês corrente e o próximo.

Então, começará o processo de faturamento. É feita uma pesquisa para obter os imóveis pertencentes a rota, e para cada imóvel, é verificado se possui conta para a referência. Caso não exista conta ou a conta esteja na situação PRE FATURADA, o imóvel será faturado. Caso contrário, o imóvel não será faturado.


