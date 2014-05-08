O processo Faturar Grupo, é executado pelo método faturarGrupoFaturamento, que se encontra na classe ControladorFaturamentoFINAL. Esse processo é executado por Grupo, porém a unidade de processamento dele é por Rota.

Para cada rota a ser processada, são executados alguns métodos para preparar o ambiente para faturar o grupo. Esses passos são os seguintes:

* Apagar os dados das contas da referência atual (NORMAL e PRE FATURADA)
* Apagar os dados de Simulação de Faturamento para referência atual
* Se for faturamento antecipado, apaga contas e dados de simulação do faturamento, para o mês corrente e o próximo.

Então, começará o processo de faturamento. É feita uma pesquisa para obter os imóveis pertencentes a rota, e para cada imóvel, é verificado se possui conta para a referência. Caso não exista conta ou a conta esteja na situação PRE FATURADA, o imóvel está apto a ser faturado. Caso contrário, o imóvel não está apto a ser faturado. 

Outra condição também é verificada nesse momento, para definir se o imóvel será ou não faturado, que é a Situação Especial de Faturamento. Caso o imóvel possua situação especial de faturamento, e seja para não faturar, o imóvel não será faturado. Após verificar essas condições, o sistema irá iniciar o cálculo da conta e consumo de água/esgoto do imóvel.
Ao verificar se existe conta, o sistema também verificar se ele


