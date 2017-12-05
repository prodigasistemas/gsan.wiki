## Gerenciador de Repositórios Java

### Distribuições Linux suportadas
![distribuições Linux suportadas](http://prodigasistemas.github.io/ti/images/linux_support.png)

### Referências
http://archiva.apache.org/

### OBS.: É preciso ter instalado o pacote _curl_
#### No Debian ou Ubuntu

    sudo apt-get -y install curl

#### No CentOS

    sudo yum -y install curl

### O comando abaixo instala o Apache Archiva

    curl -sS https://prodigasistemas.github.io/ti/scripts/install/archiva/linux.sh | sudo bash

### Depois, você deve criar o usuário admin
http://archiva.[dominio]/#open-admin-create-box

### Para desativar o link de cadastro de usuários
Clique no link no link **UI Configuration** e marque a opção **Disable registration Link**, depois clique no botão **Save**

### Para desativar a expiração de senhas
Clique no link **Users Runtime Configuration**, depois na aba **Properties** e vá paginando até chegar no campo **security.policy.password.expiration.enabled**, mude-o para **false** e clique no botão **Save**