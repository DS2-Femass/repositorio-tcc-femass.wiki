1. Workflow GitHub Actions: docker-compose-build.yml

Este workflow automatiza o processo de build, push e release da aplicação no repositório. Ele é acionado quando um push é feito na branch main ou manualmente pelo workflow_dispatch.

1.1. Estrutura do Workflow

1. Checkout do Repositório
   Clona o repositório para a máquina virtual do GitHub Actions.

2. Configuração do Docker Buildx
   Permite a construção de imagens multi-plataforma.

3. Instalação do Docker Compose
   Atualiza o apt-get e instala o Docker Compose.

4. Autenticação no DockerHub
   Usa segredos do GitHub (DOCKERHUB_USERNAME e DOCKERHUB_PASSWORD) para login.
   Esses segredos devem ser configurados no repositório do GitHub em Settings > Secrets and variables > Actions.
   DOCKERHUB_USERNAME: Nome de usuário da conta no DockerHub.
   DOCKERHUB_PASSWORD: Senha ou token de acesso do DockerHub.

5. Construção da Imagem Docker
   Navega até 6 - CÓDIGO BACKEND/repositorio_tcc e executa docker build.

6. Inicialização da Aplicação e Banco de Dados
   Usa docker-compose up -d para subir os containers.

7. Aguarda a Disponibilidade do Banco de Dados
   Pausa a execução por 30 segundos para garantir que o banco esteja pronto.

8. Compilação do Projeto Java com Maven
   Usa um container Maven para compilar o código sem rodar os testes.

9. Build e Push das Imagens Docker
   Usa docker-compose build e docker-compose push para publicar as imagens.

10. Geração de Versão Aleatória para o Release
    Gera uma versão aleatória para a release.

11. Cria um Release no GitHub
    Se a versão ainda não existe, cria um novo release.

12. Faz Upload do .jar para o Release
    Verifica a existência do .jar e faz o upload para o GitHub Release.