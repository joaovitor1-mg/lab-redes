# Laboratório de Redes de Computadores - Aula Prática 07 (Servidores DNS com BIND9)

## Objetivos de Aprendizagem
* ✓ Compreender a estrutura e funcionamento do servidor DNS BIND9
* ✓ Criar e configurar arquivos de zona DNS (zona direta e reversa)
* ✓ Adicionar registros A, CNAME, MX e PTR nos arquivos de zona
* ✓ Subir o BIND9 em container Docker usando Docker Compose
* ✓ Testar a resolução de nomes com as ferramentas dig, nslookup e host
* ✓ Verificar e recarregar configurações com named-checkzone e rndc

## Seção 1 - Preparação do Ambiente

### 1.1 Estrutura de diretórios do laboratório
A estrutura de pastas foi criada em `bind/config` e `bind/cache`.

O arquivo `docker-compose.yml` foi configurado para subir o servidor DNS (BIND9) e um cliente Ubuntu.

### 1.2 Criar os arquivos de configuração do BIND9
Os arquivos `named.conf.options` e `named.conf.local` foram criados dentro da pasta `bind/config/`. O BIND9 lê a configuração local que carrega as zonas.

## Seção 2 - Configurar Zona Direta (lab.local)

### 2.1 Criar o arquivo de zona direta
O arquivo `db.lab.local` foi criado configurando os registros `SOA`, `NS`, `A`, `CNAME` e `MX`.

### 2.2 Subir o BIND9 e testar a zona direta
Comandos utilizados:
```bash
docker-compose up -d
docker-compose ps
docker-compose logs dns-server
dig @192.168.10.10 www.lab.local
```

✍ Resultado do comando dig @192.168.10.10 www.lab.local:
192.168.10.20

❓ **Pergunta 1:** Qual a diferença entre um registro A e um registro CNAME? Por que não é possível usar CNAME no apex da zona (@)?
**Resposta:** O registro A liga um nome direto a um IP. O CNAME liga um nome a outro nome; a resolução segue o apelido até encontrar um A no fim da cadeia. No apex a regra do protocolo trava: um nome que carrega CNAME não pode carregar mais nada, e o @ da zona precisa carregar o SOA e o NS. Os dois requisitos são incompatíveis, então CNAME no @ é proibido.

## Seção 3 - Configurar Resolução Reversa

### 3.1 Criar o arquivo de zona reversa
O arquivo `db.192.168.10` foi criado.

### 3.2 Recarregar o BIND9 e testar PTR
Comandos:
```bash
docker exec dns-server rndc reload
dig @192.168.10.10 -x 192.168.10.20
```

✍ Resultado do comando dig @192.168.10.10 -x 192.168.10.20:
www.lab.local

❓ **Pergunta 2:** O que acontece se você esquecer o ponto '.' ao final de um FQDN nos registros PTR? Como isso pode causar erros?
**Resposta:** Sem o ponto, o BIND lê o nome como relativo e cola o nome da zona no final. Um www.lab.local sem ponto na zona reversa vira www.lab.local.10.168.192.in-addr.arpa.. A consulta reversa passa a devolver esse nome quebrado, e qualquer serviço que valide PTR rejeita — servidor de e-mail é o caso clássico.

## Seção 4 - Testes e Ferramentas de Diagnóstico

### 4.1 Validar configuração com named-checkzone
```bash
docker exec dns-server named-checkzone lab.local /etc/bind/db.lab.local
docker exec dns-server named-checkzone 10.168.192.in-addr.arpa /etc/bind/db.192.168.10
docker exec dns-server named-checkconf /etc/bind/named.conf
```

### 4.2 Testes a partir do container cliente
```bash
docker exec -it cliente bash
apt-get update -qq && apt-get install -y -q dnsutils
```

✍ **Diagrama** - Topologia de rede criada:
- Network: `rede-dns` (192.168.10.0/24)
- Container `dns-server`: IP 192.168.10.10 (Autoridade para lab.local)
- Container `cliente`: IP 192.168.10.20 (dns: 192.168.10.10)

❓ **Pergunta 3:** Usando o comando dig +short www.lab.local, qual é a resposta obtida? O que significa o campo AUTHORITY SECTION quando você usa dig sem o +short?
**Resposta:** O +short devolve só o resultado: o IP do www, 192.168.10.20. Sem o +short, o dig mostra a AUTHORITY SECTION, que lista os NS da zona responsável pela resposta. No lab, aparece ns1.lab.local — o servidor com autoridade sobre lab.local.

## Seção 5 - Editar Zona e Recarregar

### 5.1 Adicionar novos registros na zona
Foram adicionados os registros git, vpn e monitor no `db.lab.local`.

❓ **Pergunta 4:** O que acontece se você recarregar o BIND9 sem incrementar o Serial do SOA? Isso causa problemas em qual cenário?
**Resposta:** Num master sozinho, como no lab, nada quebra: o servidor recarrega e responde com o conteúdo novo. O problema aparece na replicação master/slave. O secundário compara o Serial pra decidir se puxa a zona; Serial igual significa "nada mudou", e ele segue servindo dados velhos por tempo indeterminado.

## Seção 6 - Desafio Final

Criação da zona `empresa.lab` e da respectiva zona reversa, arquivos configurados em `db.empresa.lab` e `db.192.168.20`.

✍ Cole aqui o conteúdo do arquivo db.empresa.lab:
Arquivo de zona configurado em `bind/config/db.empresa.lab`.

✍ Cole aqui o conteúdo do arquivo de zona reversa (db.192.168.20):
Arquivo de zona reversa configurado em `bind/config/db.192.168.20`.

✍ Evidência — Resultado do dig @192.168.10.10 -x 192.168.20.30:
`30.20.168.192.in-addr.arpa. 86400 IN PTR mail.empresa.lab.`

## Seção 8 - Demais Questões

❓ **Pergunta 5:** Explique o papel do registro SOA (Start of Authority) em uma zona DNS. O que acontece se o Serial não for incrementado ao editar a zona?
**Resposta:** O SOA define quem manda na zona e como os secundários se comportam. Ele guarda o servidor primário, o contato do administrador e cinco valores: Serial (versão da zona), Refresh (intervalo de checagem do slave), Retry (reintento após falha), Expire (prazo pro slave descartar a zona se o master sumir) e Negative TTL (cache de respostas "não existe"). Sem incrementar o Serial, os secundários nunca detectam a mudança.

❓ **Pergunta 6:** Por que a zona reversa usa o formato 10.168.192.in-addr.arpa para a rede 192.168.10.0/24? O que é o domínio in-addr.arpa?
**Resposta:** A árvore do DNS cresce da direita pra esquerda: o mais genérico fica no fim do nome. No IP é o inverso — a rede vem primeiro, o host por último. Inverter os octetos encaixa o IP na árvore: a delegação desce por arpa, in-addr, 192, 168, 10. O in-addr.arpa é o domínio reservado pra esse mapeamento reverso de IPv4.

❓ **Pergunta 7:** Compare as ferramentas dig, nslookup e host. Em que situação você preferiria usar cada uma delas? Justifique.
**Resposta:** O dig entrega a resposta completa, com todas as seções e flags — é a ferramenta pra depurar problema de DNS e pra usar em script. O host responde numa linha; serve pra conferir um nome rapidinho. O nslookup é o mais antigo dos três, tem modo interativo e vem instalado até no Windows — é o que sobra quando você está numa máquina alheia sem poder instalar nada.

❓ **Pergunta 8:** Cite dois cenários do mundo real onde a resolução reversa (registros PTR) é indispensável. Por que servidores de e-mail verificam PTR?
**Resposta:** Primeiro cenário: e-mail. O servidor que recebe uma mensagem consulta o PTR do IP remetente; sem PTR, ou com PTR que não bate com o registro direto, a mensagem cai no spam ou é recusada na porta. Spammer dispara de IP de botnet, que não tem PTR arrumado — PTR coerente sinaliza servidor administrado de verdade. Segundo cenário: logs e diagnóstico. Auditoria, traceroute e análise de tráfego resolvem IPs pra nomes; sem a reversa, sobra uma lista de números sem contexto.
