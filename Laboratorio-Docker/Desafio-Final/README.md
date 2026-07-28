# Desafio Final — Topologia com 3 Hosts

Seção 6 do roteiro de laboratório de Docker: subir uma topologia com três hosts na
rede `192.168.20.0/24`, com o cliente pingando ambos os servidores pelo nome e pelo
IP, acessando o servidor web via `curl`, e a porta do servidor web mapeada em `9090`.

## Topologia

| Serviço | Imagem | IP | Papel |
|---|---|---|---|
| `servidor-web` | `nginx:latest` | `192.168.20.10` | Servidor HTTP, porta `9090:80` |
| `servidor-arquivos` | `ubuntu:22.04` | `192.168.20.20` | Host auxiliar (`sleep infinity`) |
| `cliente` | `ubuntu:22.04` | `192.168.20.30` | Host de teste (`sleep infinity`) |

Rede `rede-desafio`, bridge, sub-rede `192.168.20.0/24`.

## Subindo o ambiente

```bash
docker compose up -d
```

## Evidência de execução

`docker compose ps`:

```
NAME                IMAGE          COMMAND                  SERVICE             STATUS          PORTS
cliente             ubuntu:22.04   "sleep infinity"         cliente             Up 10 seconds
servidor-arquivos   ubuntu:22.04   "sleep infinity"         servidor-arquivos   Up 10 seconds
servidor-web        nginx:latest   "/docker-entrypoint.…"   servidor-web        Up 10 seconds   0.0.0.0:9090->80/tcp, [::]:9090->80/tcp
```

Dentro do container `cliente`, com `iputils-ping` e `curl` instalados:

```
$ ping -c 3 servidor-web
PING servidor-web (192.168.20.10) 56(84) bytes of data.
64 bytes from servidor-web.desafio-final_rede-desafio (192.168.20.10): icmp_seq=1 ttl=64 time=0.162 ms
64 bytes from servidor-web.desafio-final_rede-desafio (192.168.20.10): icmp_seq=2 ttl=64 time=0.063 ms
64 bytes from servidor-web.desafio-final_rede-desafio (192.168.20.10): icmp_seq=3 ttl=64 time=0.079 ms
3 packets transmitted, 3 received, 0% packet loss

$ ping -c 3 192.168.20.10
3 packets transmitted, 3 received, 0% packet loss

$ ping -c 3 servidor-arquivos
PING servidor-arquivos (192.168.20.20) 56(84) bytes of data.
64 bytes from servidor-arquivos.desafio-final_rede-desafio (192.168.20.20): icmp_seq=1 ttl=64 time=0.134 ms
3 packets transmitted, 3 received, 0% packet loss

$ ping -c 3 192.168.20.20
3 packets transmitted, 3 received, 0% packet loss

$ curl -s -I http://servidor-web
HTTP/1.1 200 OK
Server: nginx/1.31.3
Content-Type: text/html
```

Do host, confirmando o mapeamento de porta:

```
$ curl -s -I http://localhost:9090
HTTP/1.1 200 OK
Server: nginx/1.31.3
```

Os três requisitos obrigatórios do desafio foram atendidos: ping por nome e por IP
para os dois servidores, acesso via `curl` ao `servidor-web` pelo nome, e a porta
`9090:80` respondendo tanto de dentro da rede quanto do host.

O nome dos containers é resolvido automaticamente pelo DNS embutido do Docker
(`127.0.0.11`), disponível em qualquer rede bridge personalizada — o mesmo mecanismo
descrito na Seção 4 do roteiro para a Atividade 4.3.

## Encerrando

```bash
docker compose down
```
