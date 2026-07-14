# Guess Word Game - Infraestrutura Multi-Container com Kubernetes (k3d, Helm & HPA)

Este repositório contém a orquestração completa, resiliente e autoescalável para a execução do jogo **Guess Game** utilizando **Kubernetes (k3d)**, empacotada e gerenciada via **Helm Charts**.

---

## 🌐 URL de Acesso Obrigatória

Após a inicialização do ambiente, a aplicação estará disponível na seguinte URL:
👉 **[http://localhost:30080](http://localhost:30080)**

---

## 🏛️ Descrição dos Componentes e Arquitetura

### 1. Banco de Dados (`db`)
* **Tecnologia:** PostgreSQL 15 (`postgres:15-alpine`).
* **Função:** Armazenamento confiável e persistente dos dados do jogo.
* **Exposição:** Exposto apenas internamente na rede do cluster Kubernetes através de um Service (`ClusterIP`) na porta `5432`.

### 2. Backend (`backend`)
* **Tecnologia:** API Flask em Python 3.12 (Imagem: `jhsales/guess-backend:v1`).
* **Escalabilidade Concorrente:** Executa com 2 réplicas iniciais e é gerenciado por um **HorizontalPodAutoscaler (HPA)**.
* **Recursos:** Métrica de autoscaling baseada no consumo de CPU (mínimo de 2 pods, máximo de 5 pods, alvo de 50% de utilização de CPU).
* **Exposição:** Exposto internamente no cluster via Service (`ClusterIP`) na porta `5000`.

### 3. Frontend (`frontend`)
* **Tecnologia:** React + NGINX (Imagem: `jhsales/guess-frontend:v1`).
* **Exposição:** Exposto diretamente para o ambiente externo utilizando o tipo de serviço **NodePort** mapeado na porta `30080`.

### 4. Empacotamento com Helm (`/k8s/guess-game-chart`)
* Todos os manifestos da aplicação (Deployments, Services e HPA) estão organizados e parametrizados na pasta `/k8s/guess-game-chart`, permitindo a implantação automatizada com um único comando.

---

## 📦 Instruções de Instalação e Execução

### 1. Pré-requisitos
* Docker
* k3d
* kubectl
* Helm

### 2. Clonar o Repositório
```bash
git clone [https://github.com/jhsales/Trabalho-pr-tico-Unidade-1-Docker.git](https://github.com/jhsales/Trabalho-pr-tico-Unidade-1-Docker.git)
cd Trabalho-pr-tico-Unidade-1-Docker
```
### 3. Criar o Cluster k3d
Crie o cluster vinculando a porta do NodePort ao seu ambiente local:
```bash
k3d cluster create guess-cluster --port "30080:30080@loadbalancer"
```
### 4. Realizar o Deploy via Helm
```bash
helm install guess-game ./k8s/guess-game-chart
```
### 5. Verificar o Status dos Recursos
Acompanhe os pods, serviços e o HPA até que todos estejam com o status Running:
```bash
kubectl get pods
kubectl get svc
kubectl get hpa
```
6. Acessar a Aplicação
Abra o navegador e acesse:
```bash
http://localhost:30080
```
🧹 Removendo o Ambiente
Para remover a aplicação e destruir o cluster Kubernetes local:

```bash
helm uninstall guess-game
k3d cluster delete guess-cluster
```
__________________________________________________________________________________________________
### Codigo antigo do Guess game sem alteraçoes para caso queira seguir ou entender a regras do jogo 
_________________________________________________________________________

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


