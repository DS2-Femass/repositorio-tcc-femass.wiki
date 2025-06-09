<html>
<body>
<!--StartFragment--><h2>Sobre o projeto</h2><p>Nesse projeto estabeleceremos uma maneira dos professores de TCC terem o controle sobre os alunos que estão elaborando seu trabalho de conclusão de curso. Aqui será possível ter um controle sobre o andamento dos projetos, desde a listagem até a descrição detalhada dos mesmos. Será possível também que a comunicação entre professores e alunos sobre informações específicas ocorra.</p><h3>Construído com</h3><figure class="image"><img src="https://camo.githubusercontent.com/3467eb8e0dc6bdaa8fa6e979185d371ab39c105ec7bd6a01048806b74378d24c/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f52656163742d3230323332413f7374796c653d666f722d7468652d6261646765266c6f676f3d7265616374266c6f676f436f6c6f723d363144414642" alt="React"></figure><figure class="image"><img src="https://camo.githubusercontent.com/4520a7028dfc78ec3ba2e270799b3727038981fe3e0a9bf7d701b1ad70bceef7/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f426f6f7473747261702d3536334437433f7374796c653d666f722d7468652d6261646765266c6f676f3d626f6f747374726170266c6f676f436f6c6f723d7768697465" alt="Bootstrap"></figure><figure class="image"><img src="https://camo.githubusercontent.com/ebb154219ee52170f8ab9a878379def2f76365ebfd937f7e4ebe89e1eaf17ba2/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f537072696e67426f6f742d3644423333463f7374796c653d666c61742d737175617265266c6f676f3d537072696e67266c6f676f436f6c6f723d7768697465" alt="Spring-Boot"></figure><h2>Contribuindo</h2><p>Para fazer alguma contribuição (commit) seguir os seguintes passos:</p><ol><li>Criar uma nova branch para a demanda</li><li>Commitar nelas as mudanças</li><li>Fazer o push da branch para o repositório github</li><li>Abrir uma Pull Request com a 'main' como 'base' e a sua como 'compare'</li><li>Após as revisões, sua branch será mesclada com a main.</li></ol><h2>1. Passo a Passo - Instalação</h2><p><strong>Requisitos</strong></p><p>Instalar Java JDK 22 ou mais recente (<a target="_blank" href="https://www.oracle.com/br/java/technologies/downloads/#jdk23-windows">Java Downloads</a>)</p><p>Instalar o <a target="_blank" href="https://nodejs.org/pt/download">NPM</a> (Node Package Manager)</p><p>Instalar o <a target="_blank" href="https://www.jetbrains.com/pt-br/idea/download/?section=windows">IntelliJ</a></p><p>Instalar o <a target="_blank" href="https://www.postgresql.org/download/">PostgreSQL</a></p><p>Instalar o Postman ou utilizar o Swagger <a target="_blank" href="http://localhost:8080/swagger-ui/index.html">http://localhost:8080/swagger-ui/index.html</a></p><p><strong>Links úteis</strong></p><p>Link do repositório no github: <a target="_blank" href="https://github.com/DS2-Femass">https://github.com/DS2-Femass</a></p><p>Link do Taiga (gestão): <a target="_blank" href="https://tree.taiga.io/project/eversonmartinez-ds2-femass">https://tree.taiga.io/project/eversonmartinez-ds2-femass</a></p><p><strong>Início</strong></p><p>Clone o repositório do github numa pasta em seu computador:</p><p>git clone <a target="_blank" href="https://github.com/DS2-Femass/repositorio-tcc-femass.git">https://github.com/DS2-Femass/repositorio-tcc-femass.git</a></p><figure class="image"><img src="https://media-protected.taiga.io/attachments/e/0/5/f/3cce0f3cc2532783e2d14a6735c3febdeae63a6d0fa6a21fef4466e44504/image-2.png?token=aEcUhg%3AjVnVi0ZYoPPKR8SIbMgFksN8QjbttH9V7cdN55dhGmvxrgJGP6tEiDFPim_0KxBlUeCdmvrE-ueNqCQSsBMJVA#_taiga-refresh=wikipage:3947670" alt=""></figure><p><strong>Backend</strong></p><p>Criar as variáveis de sistema:</p><figure class="table">
Variável | Valor
-- | --
DB_URL | jdbc:postgresql://localhost:5432/repositorio_tcc
DB_USERNAME | postgres
DB_PASSWORD | postgres
EMAIL_SECRET | femasstcc@gmail.com
PASSWORD_SECRET | shnk yglz uvea vycw

</figure><p>Abra a pasta 6 - CÓDIGO BACKEND no IntelliJ e clique em “Run”:</p><figure class="image"><img src="https://media-protected.taiga.io/attachments/a/2/8/e/b666c77bd14680a27be2d9c21ea7886073ea0e361f5cdeb27dd6c493c516/image-3.png?token=aEcUhg%3AvHp69nWLOSBZhyQeZXz4Htt6A29E1QQWkZzTABD2yVol3iQzLuz2wcDvnfT2dvTMVwJviib1wBZy1wTw1Jb4NA#_taiga-refresh=wikipage:3947671" alt=""></figure><p><strong>Frontend</strong></p><p>Abra o cmd na pasta 7 - CÓDIGO FRONTEND.</p><p>Execute o comando:</p><p>npm start</p><figure class="image"><img src="https://media-protected.taiga.io/attachments/d/7/6/0/f18cf4f4442c051e9dd1589403dd6e9941a5f8197b489fcc51b2d0dbd1ff/image-4.png?token=aEcUhg%3Acr42OC3Ilxgv-y-LTvGKvGfKvpsvDzj9jEpuhHpDeL22oCBgiOXxWinRu8OeX3Bfn5sujo7QAmjt0Qg0vE7cBQ#_taiga-refresh=wikipage:3947672" alt=""></figure><p>O navegador deve ser aberto na tela de login:</p><figure class="image"><img src="https://media-protected.taiga.io/attachments/c/e/9/c/7eaf77ee115181726eb35aa8f030987cb139f4f0abd5535411feb51e6a62/image-5.png?token=aEcUhg%3AietVQNSHlNA0LCmDUtrskFLdKzV4IeKThVKlyNJtTY6qvezx9qhXg3Z5t8VxgET_uH_gihii2GRdxcMhVvAfKg#_taiga-refresh=wikipage:3947673" alt=""></figure><p><strong>Possíveis erros</strong></p><p>Caso a IDE reporte erro na porta 8080, é necessário derrubar algum outro serviço que esteja ocupando esta porta. Para exibir os serviços desta porta, use o comando:</p><p>netstat -ano | findstr :8080</p><p>Os identificadores dos processos serão exibidos à direita. Para derrubar o serviço utilize:</p><p>taskkill /PID /F</p><p>(no lugar de informe o identificador do processo)</p><p><strong>Leitura adicional</strong></p><p>Sugestão de tutorial para Spring no VS Code: <a target="_blank" href="https://medium.com/@alexandre.therrien3/java-spring-tutorial-the-only-tutorial-you-will-need-to-get-started-vs-code-13413e661db5">https://medium.com/@alexandre.therrien3/java-spring-tutorial-the-only-tutorial-you-will-need-to-get-started-vs-code-13413e661db5</a></p><!--EndFragment-->
</body>
</html>Sobre o projeto

Nesse projeto estabeleceremos uma maneira dos professores de TCC terem o controle sobre os alunos que estão elaborando seu trabalho de conclusão de curso. Aqui será possível ter um controle sobre o andamento dos projetos, desde a listagem até a descrição detalhada dos mesmos. Será possível também que a comunicação entre professores e alunos sobre informações específicas ocorra.

Construído com

React

Bootstrap

Spring-Boot

Contribuindo

Para fazer alguma contribuição (commit) seguir os seguintes passos:

Criar uma nova branch para a demanda
Commitar nelas as mudanças
Fazer o push da branch para o repositório github
Abrir uma Pull Request com a 'main' como 'base' e a sua como 'compare'
Após as revisões, sua branch será mesclada com a main.

1. Passo a Passo - Instalação

Requisitos

Instalar Java JDK 22 ou mais recente ([Java Downloads](https://www.oracle.com/br/java/technologies/downloads/#jdk23-windows))

Instalar o [NPM](https://nodejs.org/pt/download) (Node Package Manager)

Instalar o [IntelliJ](https://www.jetbrains.com/pt-br/idea/download/?section=windows)

Instalar o [PostgreSQL](https://www.postgresql.org/download/)

Instalar o Postman ou utilizar o Swagger http://localhost:8080/swagger-ui/index.html

Links úteis

Link do repositório no github: https://github.com/DS2-Femass

Link do Taiga (gestão): https://tree.taiga.io/project/eversonmartinez-ds2-femass

Início

Clone o repositório do github numa pasta em seu computador:

git clone https://github.com/DS2-Femass/repositorio-tcc-femass.git



Backend

Criar as variáveis de sistema:

Variável

Valor

DB_URL

jdbc:postgresql://localhost:5432/repositorio_tcc

DB_USERNAME

postgres

DB_PASSWORD

postgres

EMAIL_SECRET

femasstcc@gmail.com

PASSWORD_SECRET

shnk yglz uvea vycw

Abra a pasta 6 - CÓDIGO BACKEND no IntelliJ e clique em “Run”:



Frontend

Abra o cmd na pasta 7 - CÓDIGO FRONTEND.

Execute o comando:

npm start



O navegador deve ser aberto na tela de login:



Possíveis erros

Caso a IDE reporte erro na porta 8080, é necessário derrubar algum outro serviço que esteja ocupando esta porta. Para exibir os serviços desta porta, use o comando:

netstat -ano | findstr :8080

Os identificadores dos processos serão exibidos à direita. Para derrubar o serviço utilize:

taskkill /PID /F

(no lugar de informe o identificador do processo)

Leitura adicional

Sugestão de tutorial para Spring no VS Code: https://medium.com/@alexandre.therrien3/java-spring-tutorial-the-only-tutorial-you-will-need-to-get-started-vs-code-13413e661db5