# Laboratório de Redes de Computadores - Docker

## Arquitetura Docker
- **Docker Engine**: Motor principal que executa os containers
- **Docker Hub**: Repositório público com milhares de imagens prontas
- **Docker Daemon**: Serviço em background (dockerd) que gerencia tudo
- **Dockerfile**: Receita de texto para construir sua própria imagem
- **Docker CLI**: Interface de linha de comando — você digita aqui!
- **Container**: Instância em execução de uma imagem Docker

## Comandos Úteis
### Gerenciando Imagens
```bash
docker pull ubuntu:22.04
docker images
docker rmi ubuntu:22.04
docker build -t meu-nginx .
```

### Gerenciando Containers
```bash
docker run -d -p 8080:80 nginx
docker ps
docker ps -a
docker stop meu-servidor
docker rm meu-servidor
docker exec -it meu-servidor bash
```

### Redes no Docker
```bash
docker network create --driver bridge --subnet=192.168.10.0/24 --gateway=192.168.10.1 rede-lab
docker network ls
docker network inspect bridge
```

## Docker Compose
Topologia completa com rede, IPs estáticos e múltiplos containers configurados no `docker-compose.yml`.

Comandos Docker Compose:
```bash
docker-compose up -d
docker-compose down
docker-compose ps
docker-compose logs -f
```

## Limpeza
```bash
# Limpar TUDO (containers parados, redes, imagens não usadas)
docker system prune -a
```
