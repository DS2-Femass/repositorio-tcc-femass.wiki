Tutorial Projeto SpringBoot

Necessário

Para rodar, é necessário ter a versão 21 do [jdk](https://www.oracle.com/br/java/technologies/downloads/#java21) (java) instalada em sua máquina. Faça as configurações no IDE de sua preferência, para conseguir executar o java.

Além disso, é necessário que o SGBD Postgres funcione em sua máquina, pois é o banco de dados utilizado pela aplicação.

Variáveis ​​ambientais

A aplicação exige algumas variações ajustadas para funcionar do jeito que deve. Para isso, as variáveis ​​devem ser criadas no deu sistema operacional.

As variáveis ​​utilizadas podem ser encontradas no arquivo application.yaml, sendo as seguintes:

DB_URL-> Caminho do banco de dados postgres criado na sua máquina, criado seguindo o modelo: jdbc:postgresql://ipDaMaquina:portaDoBanco/nomeDoBanco;

OBS: para apontar para sua máquina insira 'localhost' no lugar do IP e a porta padrão é '5432'

DB_USERNAME-> Nome do usuário no postgres que fará a conexão;

DB_PASSWORD-> Senha do usuário no postgres que fará a conexão;

OBS: Por padrão, esses dois valores são criados como 'postgres' na instalação do banco de dados.

EMAIL_SECRET-> Endereço de e-mail que será utilizado nos serviços de envio de e-mail do sistema;

PASSWORD_SECRET-> Senha do e-mail que será utilizado nos serviços de envio de e-mail do sistema;

FRONTEND_URL-> Opcional . Endereço do servidor frontend, por padrão a aplicação define como ' http://localhost:3000/ ';

JWT_SECRET-> Opcional . Modelo de geração do Token JWT, não é necessário modificá-lo.

Adicionando variáveis ​​no Windows:

Pesquisar por " Editar as variáveis ​​de ambiente do sistema "
Ir em Variáveis ​​de Ambiente  
Na janela exibida clique em " Novo " e adicione as variáveis ​​com o nome informado abaixo e o valor referente à sua máquina.

Iniciando

Para iniciar o aplicativo SpringBoot, execute o arquivo RepositorioDeTccApplication.  
As dependências devidas serão baixadas e instaladas automaticamente.

Extra

Estamos utilizando Migration, então fique atento às modificações feitas diretamente no banco de dados sem a criação dos arquivos devidos dentro da aplicação SpringBoot. Caso ocorra algum erro que envolva flyway, pode ser necessário recriar o banco de dados.
