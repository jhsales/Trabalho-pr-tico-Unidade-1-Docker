# Guess Word Game - Infraestrutura Multi-Container com Docker

Este repositório contém a infraestrutura completa, resiliente e escalável para a execução do jogo de adivinhação utilizando Docker Compose, NGINX como Proxy Reverso/Load Balancer, instâncias em Flask (Backend) e base de dados PostgreSQL.

---

## 🌐 URL de Acesso Obrigatória

Após a inicialização do ambiente, a aplicação estará disponível na seguinte URL:
👉 **[http://localhost](http://localhost)** (ou `http://127.0.0.1`)

---

## 🚀 Decisões de Design e Arquitetura

### 1. Escolha de Serviços e Divisão de Responsabilidades
* **Frontend e Proxy Reverso (NGINX):** Centraliza as requisições públicas na porta padrão HTTP (`80`). Ele é responsável por servir os arquivos estáticos compilados do React e interceptar as chamadas de API direcionadas ao ecossistema interno.
* **Backend (Flask):** Executa o core lógico da aplicação em Python 3.12. Opera de forma isolada do ambiente externo, respondendo na porta interna `5000`.
* **Banco de Dados (PostgreSQL):** Utiliza a imagem leve `postgres:15-alpine` para o armazenamento confiável do estado das partidas e dos identificadores dos jogos.

### 2. Rede Isolada, Service Discovery e Balanceamento de Carga
* **Service Discovery:** Todos os componentes estão inseridos em uma mesma rede lógica gerenciada implicitamente pelo Docker Compose. Isso permite que os serviços se comuniquem de forma segura usando seus próprios nomes de serviço como DNS (ex: o backend localiza o banco utilizando a string `db`).
* **Load Balancing (Upstream):** O arquivo `nginx.conf` foi desenhado com uma estrutura de `upstream` apontando diretamente para o hostname `backend:5000`. Quando executado com a flag de replicação do Docker Compose, o NGINX distribui as requisições HTTP de maneira uniforme entre os containers ativos de backend usando a estratégia nativa de rotação distribuída (*Round-Robin*).

### 3. Persistência de Dados (Volumes Separados)
* Para cumprir o requisito de resiliência e integridade, foi mapeado um volume persistente nomeado (`postgres_data`) vinculado ao diretório interno `/var/lib/postgresql/data` do container de banco de dados. Dessa forma, mesmo que os containers sejam interrompidos, recriados ou atualizados com `docker-compose down`, os dados históricos dos jogos permanecem totalmente preservados.

### 4. Resiliência e Manutenção Crítica
* Todos os serviços cruciais receberam a diretiva de resiliência `restart: always` no manifesto de orquestração. Caso o container do banco de dados sofra uma oscilação ou ocorra uma falha crítica na aplicação Flask, o próprio motor do Docker restabelece o serviço de forma imediata e automatizada, anulando a necessidade de intervenção humana manual.

### 5. Estratégia de Atualização Descentralizada (Upgrade de Versão)
* O ecossistema foi construído seguindo o princípio de baixo acoplamento.
  * **Banco de Dados:** Para atualizar a versão do banco de dados de forma indolor, basta alterar a tag da imagem base (ex: trocar `postgres:15-alpine` para `postgres:16-alpine`) dentro do `docker-compose.yml` e reiniciar o container.
  * **Aplicações (Front/Back):** Correções e implementações de novas funcionalidades do frontend ou do backend são efetuadas sem interferir na infraestrutura, bastando atualizar o código em suas respectivas subpastas e executar a reconstrução de imagem (`--build`).

---

## 📦 Instruções de Instalação e Execução

Siga o passo a passo abaixo para clonar, construir e inicializar a infraestrutura com as réplicas necessárias no seu ambiente local:

### 1. Clonar o Repositório
```bash
git clone https://github.com/jhsales/Trabalho-pr-tico-Unidade-1-Docker.git
cd Trabalho-pr-tico-Unidade-1-Docker
````
### 2. Inicializar os Serviços Escalados
Para ativar a infraestrutura exigida, construindo as imagens locais e escalando o backend de forma concorrente em 3 instâncias simultâneas, execute o comando:
```bash
docker-compose up --build --scale backend=3
````

### 3. Encerrar a Execução de Forma Segura
Para parar e remover todos os recursos de rede criados sem comprometer os seus dados persistidos, execute:
```bash
docker-compose down
````


