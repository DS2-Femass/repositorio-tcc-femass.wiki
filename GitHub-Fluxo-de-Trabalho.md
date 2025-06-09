1. Workflow GitHub Actions: docker-compose-build.yml

Este workflow automatiza o processo de build, push e release da aplicação no repositório. Ele é acionado quando um push é feito na branch main ou manualmente pelo workflow_dispatch.

1.1. Estrutura do Workflow

Checkout do Repositório

Clona o repositório para a máquina virtual do GitHub Actions.
Configuração do Docker Buildx

Permite a construção de imagens multi-plataforma.
Instalação do Docker Compose

Atualiza o apt-get e instala o Docker Compose.
Autenticação no DockerHub

Usa segredos do GitHub (DOCKERHUB_USERNAME e DOCKERHUB_PASSWORD) para login.
Esses segredos devem ser configurados no repositório do GitHub em Settings > Secrets and variables > Actions.
DOCKERHUB_USERNAME: Nome de usuário da conta no DockerHub.
DOCKERHUB_PASSWORD: Senha ou token de acesso do DockerHub.
Construção da Imagem Docker

Navega até 6 - CÓDIGO BACKEND/repositorio_tcc e executa docker build.
Inicialização da Aplicação e Banco de Dados

Usa docker-compose up -d para subir os containers.
Aguarda a Disponibilidade do Banco de Dados

Pausa a execução por 30 segundos para garantir que o banco esteja pronto.
Compilação do Projeto Java com Maven

Usa um container Maven para compilar o código sem rodar os testes.
Build e Push das Imagens Docker

Usa docker-compose build e docker-compose push para publicar as imagens.
Geração de Versão Aleatória para o Release

Gera uma versão aleatória para a release.
Cria um Release no GitHub

Se a versão ainda não existe, cria um novo release.
Faz Upload do .jar para o Release

Verifica a existência do .jar e faz o upload para o GitHub Release.