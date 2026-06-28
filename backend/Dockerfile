FROM python:3.12-slim

WORKDIR /app

# Dependências necessárias para compilar o driver do Postgres
RUN apt-get update && apt-get install -y --no-install-recommends \
    libpq-dev \
    build-essential \
    && rm -rf /var/lib/apt/lists/*

# Instala dependências do Python
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copia o código interno
COPY . .

# Ajusta permissões e corrige quebras de linha invisíveis se você salvou no Windows
RUN chmod +x start-backend.sh

EXPOSE 5000

# Usa o script original para disparar a aplicação
ENTRYPOINT ["./start-backend.sh"]