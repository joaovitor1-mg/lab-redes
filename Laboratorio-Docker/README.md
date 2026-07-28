# Relatório: Laboratório de Docker

## Objetivo
Este laboratório teve como finalidade principal o estudo e a aplicação prática da conteinerização utilizando o ecossistema Docker, abrangendo desde a criação de imagens customizadas através de Dockerfiles até a orquestração de múltiplos serviços utilizando o Docker Compose.

## Exploração de Imagens e Containers
Iniciei as atividades manipulando diretamente a Docker CLI. Fiz o pull de imagens base do repositório remoto (ex: `ubuntu:22.04`) e interagi com elas. Na sequência, construí minha própria imagem gerando um `Dockerfile` exato para provisionar um servidor web baseado em NGINX. 

Executei comandos cruciais de gerenciamento como `docker run`, `docker stop`, `docker rm` e `docker exec` para explorar o interior dos containers em execução.

## Orquestração com Docker Compose
Para simular um ambiente mais realista, configurei uma rede interna segregada chamada `rede-lab` (sub-rede `192.168.10.0/24`). Elaborei um arquivo `docker-compose.yml` que sobe de uma vez só o servidor web (NGINX) e uma máquina cliente, fixando IPs estáticos que facilitem os testes de conectividade.

## Diagrama do Ambiente
Abaixo, disponibilizo o modelo da estrutura dos containers provisionados neste laboratório:

![Topologia Docker](topologia.jpg)

Todo o ambiente de testes pode ser iniciado através do comando `docker-compose up -d`. Ao final das baterias, as ferramentas responderam como esperado e o servidor NGINX expôs as portas corretamente para o host.
