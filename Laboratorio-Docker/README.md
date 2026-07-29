# Relatório: Laboratório de Docker

## Objetivo

Este laboratório teve como finalidade principal o estudo e a aplicação prática da
conteinerização utilizando o ecossistema Docker, abrangendo desde a criação de imagens
customizadas através de Dockerfiles até a orquestração de múltiplos serviços com
Docker Compose.

## Exploração de Imagens e Containers

Iniciei as atividades manipulando diretamente a Docker CLI. Fiz o pull de imagens base
do repositório remoto (`ubuntu:22.04`) e interagi com elas. Na sequência, construí
minha própria imagem gerando um `Dockerfile` para provisionar um servidor web baseado
em NGINX (ver `Dockerfile`, `nginx.conf`, `index.html`).

## Orquestração com Docker Compose (Atividade 5.1)

Configurei uma rede interna segregada chamada `rede-interna` (sub-rede
`192.168.10.0/24`), definida em `docker-compose.yml`, subindo de uma vez só o servidor
web (NGINX) e uma máquina cliente, com IPs estáticos.

Evidência de execução (`docker compose ps`):

```
NAME      IMAGE          COMMAND                  SERVICE        STATUS         PORTS
cliente   ubuntu:22.04   "sleep infinity"         cliente        Up 8 seconds
web       nginx:latest   "/docker-entrypoint.…"   servidor-web   Up 8 seconds   0.0.0.0:8080->80/tcp, [::]:8080->80/tcp
```

De dentro do container `cliente`:

```
$ ping -c 3 servidor-web
PING servidor-web (192.168.10.10) 56(84) bytes of data.
64 bytes from web.laboratorio-docker_rede-interna (192.168.10.10): icmp_seq=1 ttl=64 time=0.335 ms
3 packets transmitted, 3 received, 0% packet loss

$ curl -s -I http://servidor-web
HTTP/1.1 200 OK
Server: nginx/1.31.3
```

Do host, confirmando o mapeamento de porta `8080:80`:

```
$ curl -s -I http://localhost:8080
HTTP/1.1 200 OK
Server: nginx/1.31.3
```

## Desafio Final (Seção 6 do roteiro)

O desafio pede uma topologia com **3 hosts** (`servidor-web`, `servidor-arquivos` e
`cliente`) na rede `192.168.20.0/24`, com a porta do servidor web mapeada em `9090`.
Está em `Desafio-Final/`, com evidência de execução própria — ver
`Desafio-Final/README.md`.

## Topologia do Ambiente

Desenho feito no Excalidraw durante a Atividade 4.3 (criação manual da rede via
`docker network create`), com a mesma topologia reaproveitada no `docker-compose.yml`
da Atividade 5.1 — só o nome do container do servidor mudou (`Servidor` → `web`):

![Topologia Docker](topologia.png)

## Comandos usados

```bash
docker compose up -d
docker compose ps
docker compose exec cliente bash
docker compose down
```
