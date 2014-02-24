No processo de carga de arquivos, é necessário realizar determinadas críticas para garantir a integridade dos dados levantados em campo. De forma sucinta, segue a descrição das validações:

* <b>Tipo da operação é inválida</b> <br/>
  O tipo de operação não está preenchido ou não é numérico
* <b>Tipo do logradouro do imóvel inválido</b> <br/>
  O tipo de logradouro não está preenchido
* <b>Tipo do logradouro do imóvel inexistente</b> <br/>
  O tipo do logradouro não está cadastrado na base de dados
* <b>Código do logradouro é inválido</b> <br/>
  O código do logradouro não está preenchido ou não é numérico
* <b>Logradouro inexistente</b> <br/>
  O código do logradouro não está cadastrado na base de dados
* <b>Código do logradouro não pode ser alterado</b> <br/>
  O código do logradouro no arquivo não é o mesmo que existe na base de dados para o imóvel
* <b>Latitude inválida</b> <br/>
  Latidude não está preenchida ou não é numérico
* <b>Longitude inválida</b> <br/>
  Longitude não está preenchida ou não é numérico
* <b>Imóvel deve possuir ao menos uma economia</b> <br/>
  Significa que nem um campo de subcategoria (residencial, comercial, pública, industrial) está preenchido
* <b>Imóvel com situação 'APROVADO'</b> <br/>
  Na tentativa de carregar um imóvel que já foi aprovado pelo analista do Gsan
* <b>Sexo de usuário inválido</b> <br/>
  O sexo do usuário não está preenchido ou possui valor diferente de 1 ou 2
* <b>Sexo de proprietário inválido</b> <br/>
  Se existir proprietário preenchido, e o sexo do proprietário não está preenchido ou possui valor diferente de 1 ou 2 
* <b>Sexo de responsável inválido</b> <br/>
  Se existir responsável preenchido, e o sexo do responsável não está preenchido ou possui valor diferente de 1 ou 2
* <b>Nome de usuário inválido</b> <br/>
  O nome do usuário possui um ou mais caracteres diferentes de letras e espaço em branco
* <b>Nome de proprietário inválido</b> <br/>
  Se existir proprietário preenchido, e o nome do proprietário possui um ou mais caracteres diferentes de letras e espaço em branco
* Nome de responsável inválido <br/>
  Se existir responsável preenchido, e o nome do responsável possui um ou mais caracteres diferentes de letras e espaço em branco
* Formato do CPF/CNPJ de usuário inválido <br/>
  O campo cpf/cnpj de usuário está preenchido, porém não possui um número válido
* Formato do CPF/CNPJ de proprietário inválido <br/>
  O campo cpf/cnpj de proprietário está preenchido, porém não possui um número válido
* Formato do CPF/CNPJ de responsável inválido <br/>
  O campo cpf/cnpj de responsável está preenchido, porém não possui um número válido
* Não é possível apagar cpf/cnpj do Usuário <br/>
  O campo cnpf/cnpj de usuário está vazio, porém o usuário deste imóvel possui cpf/cnpj preenchido na base de dados
* Não é possível apagar cpf/cnpj do Proprietário <br/>
  O campo cnpf/cnpj de proprietário está vazio, porém o proprietário deste imóvel possui cpf/cnpj preenchido na base de dados
* Não é possível apagar cpf/cnpj do Responsável <br/>
  O campo cnpf/cnpj de responsável está vazio, porém o responsável deste imóvel possui cpf/cnpj preenchido na base de dados
* CEP de proprietário inválido <br/>
  Se existir proprietário preenchido, e o seu cep está em branco ou preenchido com zeros
* CEP de responsável inválido <br/>
  Se existir responsável preenchido, e o seu cep está em branco ou preenchido com zeros
* Usuário não é pessoa física ou jurídica <br/>
  O cpf/cnpj de usuário está preenchido, porém o campo tipo de pessoa não está preenchido ou possui valor diferente de física (1) ou jurídica (2)
* Proprietário não é pessoa física ou jurídica <br/>
  O nome de proprietário está preenchido, porém o campo tipo de pessoa não está preenchido ou possui valor diferente de física (1) ou jurídica (2)
* Responsável não é pessoa física ou jurídica <br/>
  O nome de responsável está preenchido, porém o campo tipo de pessoa não está preenchido ou possui valor diferente de física (1) ou jurídica (2)
* Cpf ou Cnpj incompatível com tipo do Usuário <br/>
  O cpf/cnpj de usuário não corresponde ao tipo de pessoa assinalado
* Cpf ou Cnpj incompatível com tipo do Proprietário <br/>
  O cpf/cnpj de proprietário não corresponde ao tipo de pessoa assinalado
* Cpf ou Cnpj incompatível com tipo do Responsável <br/>
  O cpf/cnpj de responsável não corresponde ao tipo de pessoa assinalado
* Tipo de Endereço do proprietário inválido <br/>
  Tipo de endereço de proprietário não é nem comercial (1), nem residencial (2)
* Tipo de Endereço do responsável inválido <br/>
  Tipo de endereço de responsável não é nem comercial (1), nem residencial (2)
* Número do hidrômetro não está preenchido <br/>
* Tipo de caixa de proteção não está preenchida <br/>
* Tipo de caixa de proteção inexistente <br/>
  O campo tipo de caixa está preenchido, porém não existe cadastro da base de dados
* Categoria residencial não permite ramo de atividade <br/>
  Imóveis apenas residenciais não devem ter informações preenchidas para ramo de atividade
* Ramo de atividade com código inválido <br/>
  Ramo de atividade não está cadastrado na base de dados  