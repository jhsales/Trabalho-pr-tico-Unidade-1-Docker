# Estágio 1: Build da aplicação React
FROM node:18-alpine AS build

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .

# Aponta as requisições ajax/fetch do React diretamente para o endereço relativo do Proxy Reverso
ENV REACT_APP_BACKEND_URL=/api

RUN npm run build

# Estágio 2: NGINX para servir o estático em produção
FROM nginx:alpine

COPY --from=build /app/build /usr/share/nginx/html
COPY nginx.conf /etc/nginx/nginx.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]