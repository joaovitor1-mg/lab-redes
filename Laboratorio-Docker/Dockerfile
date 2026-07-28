# Partir de uma imagem base
FROM ubuntu:22.04
# Instalar pacotes (cada RUN vira uma camada)
RUN apt-get update && apt-get install -y nginx curl
# Copiar arquivos do host para o container
COPY index.html /var/www/html/index.html
COPY nginx.conf /etc/nginx/nginx.conf
# Definir variáveis de ambiente
ENV NGINX_PORT=80
# Expor porta (documentação — não abre porta automaticamente)
EXPOSE 80
# Comando padrão ao iniciar o container
CMD ["nginx", "-g", "daemon off;"]
