# Relatório: Servidores DNS com BIND9

## Objetivo
O objetivo desta prática foi compreender a estrutura e o funcionamento do servidor DNS BIND9, configurando zonas diretas e reversas, e testando a resolução de nomes na prática.

## Preparação do Ambiente
Para iniciar o laboratório, comecei criando a estrutura de pastas necessária (`bind/config` e `bind/cache`) e elaborei um arquivo `docker-compose.yml` para instanciar o servidor DNS e uma máquina cliente Ubuntu isolados em uma rede dedicada (`rede-dns`: `192.168.10.0/24`).

## Configurações e Arquivos de Zona
Configurei os arquivos `named.conf.options` e `named.conf.local` dentro da pasta `bind/config` para definir as regras globais e declarar as zonas do laboratório.

### Zona Direta (`lab.local`)
Criei o arquivo de zona primária `db.lab.local`, onde configurei os registros fundamentais: `SOA`, `NS`, `A`, `CNAME` e `MX`.
Para testar, subi os containers via `docker-compose up -d` e acessei o cliente. Ao executar a consulta `dig @192.168.10.10 www.lab.local`, o servidor resolveu perfeitamente e me retornou o IP `192.168.10.20`.

### Zona Reversa
Em seguida, configurei a resolução reversa criando o arquivo `db.192.168.10`.
Executei o comando `docker exec dns-server rndc reload` para recarregar as zonas sem derrubar o serviço. Ao testar com `dig @192.168.10.10 -x 192.168.10.20`, a resposta correta foi entregue apontando para `www.lab.local`.

## Diagrama da Rede

Desenho feito no Excalidraw durante a atividade, mostrando o container cliente
consultando o container DNS (zona `lab.local`) na porta 53, e a resolução para os
dois hosts da zona:

![Topologia BIND9](topologia.jpg)

## Desafio Final
Para finalizar, criei uma nova zona chamada `empresa.lab` e sua respectiva zona reversa na faixa `192.168.20.0`. Executei todas as checagens de sintaxe usando `named-checkzone` e `named-checkconf` e todos os arquivos passaram nas validações sem erros.
