No processo de carga de arquivos, é necessário realizar determinadas críticas para garantir a integridade dos dados levantados em campo. De forma sucinta, segue a descrição das validações:

* Tipo da operação é inválida <br/>
  O tipo de operação não está preenchido ou não é numérico
* Tipo do logradouro do imóvel inválido <br/>
  O tipo de logradouro não está preenchido
* Tipo do logradouro do imóvel inexistente <br/>
  O tipo do logradouro não está cadastrado na base de dados
* Código do logradouro é inválido <br/>
  O código do logradouro não está preenchido ou não é numérico
* Logradouro inexistente <br/>
  O código do logradouro não está cadastrado na base de dados
* Código do logradouro não pode ser alterado <br/>
  O código do logradouro no arquivo não é o mesmo que existe na base de dados para o imóvel
* Latitude inválida <br/>
  Latidude não está preenchida ou não é numérico
* Longitude inválida <br/>
  Longitude não está preenchida ou não é numérico
* Imóvel deve possuir ao menos uma economia <br/>
  Significa que nem um campo de subcategoria (residencial, comercial, pública, industrial) está preenchido
* Imóvel com situação 'APROVADO' <br/>
  Na tentativa de carregar um imóvel que já foi aprovado pelo analista do Gsan
* Sexo de usuário inválido <br/>
  O sexo do usuário não está preenchido ou possui valor diferente de 1 ou 2
* Sexo de proprietário inválido <br/>
  Se existir proprietário preenchido, e o sexo do proprietário não está preenchido ou possui valor diferente de 1 ou 2 
* Sexo de responsável inválido <br/>
  Se existir responsável preenchido, e o sexo do responsável não está preenchido ou possui valor diferente de 1 ou 2
* Nome de usuário inválido <br/>
  O nome do usuário possui um ou mais caracteres diferentes de letras e espaço em branco
* Nome de proprietário inválido <br/>
  Se existir proprietário preenchido, e o nome do proprietário possui um ou mais caracteres diferentes de letras e espaço em branco
* Nome de responsável inválido <br/>
  Se existir responsável preenchido, e o nome do responsável possui um ou mais caracteres diferentes de letras e espaço em branco