# Colinha-docker
Uma série de comandos essenciais pra quem que, assim como eu, busca otimizar a segmentação e desenvolvimento de projetos Full-Stack sem se perder no meio do terminal :)

FORTEMENTE inspirado no repositório colinha-commit-semântico, feito pela Adriana Saty. Recomendo darem uma olhada, pois também é extremamente útil!!!
- [Colinha - Commits semânticos](https://github.com/AdrianaSaty/colinha-commit-semantico)

## Fontes 
Foi principalmente feito como referência pessoal pra estudos (cof cof não queria ficar abrindo mil abas) mas mediante qualquer dúvida, recomendo que visitem: 

- [Docker Docs](https://docs.docker.com/reference/cli/docker/)
- [Cheatsheet CLI](https://docs.docker.com/get-started/docker_cheatsheet.pdf)
## Tabela de comandos

| Comando | Funcionalidade |
|----------|----------------|
| `docker ps -a` | Lista todos os contêineres (ativos e inativos) - caso queira listar apenas os ativos, use  `docker ps`  |
| `docker network ls` | Lista todas as networks |
| `docker volume ls` | Lista todos os volumes |
| `docker images` | Lista todas as imagens |
| `docker network create <nome>` | Cria um volume |
| `docker volume create <nome>` | Cria uma network para comunicação entre contêineres |
| `docker start <nome-ou-id>` | Inicia um contêiner parado |
| `docker stop <nome-ou-id>` | Para a execução de um contêiner |
| `docker wait <nome-ou-id>` | Aguarda até o contêiner parar |
| `docker logs <nome-ou-id>` | Exibe os logs |
| `docker build -t <nome> .` | Constrói uma imagem a partir de um Dockerfile |
| `docker compose up -d` | Sobe os serviços definidos em `docker-compose.yml` em modo detached |
| `docker system prune` | Remove todos os recursos não utilizados no docker (seja contâineres, imagens, etc) |
| `docker create <nome-da-img>` | Cria um contâiner |
| `docker run <nome-da-img>` | Cria um contâiner e o executa ao mesmo tempo|
| `docker <nome-ou-id> -e NOME_DA_VARIAVEL=<valor>` | Insere uma variável de ambiente no contâiner pré-existente|
|`docker build -f <path-dockerfile>`| Cria e executa um contâiner com base em uma DockerFile|
|`docker network connect <rede-nome> <container-nome>`| Conecta um container pré-existente a uma rede |
|`docker network disconnect <rede-nome> <container-nome>`| Conecta um container pré-existente a uma rede |



