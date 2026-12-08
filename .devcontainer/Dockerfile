# Imagen oficial con Java 17 y Maven 3.9.9
FROM maven:3.9.9-eclipse-temurin-17

USER root

# Instalar herramientas básicas y Docker CLI
RUN apt-get update && apt-get install -y \
    git \
    curl \
    wget \
    unzip \
    zip \
    build-essential \
    docker.io \
    && rm -rf /var/lib/apt/lists/*

# Instalar Node.js 20
RUN curl -fsSL https://deb.nodesource.com/setup_20.x | bash - && \
    apt-get update && \
    apt-get install -y nodejs && \
    rm -rf /var/lib/apt/lists/*

# Instalar Yarn
RUN npm install -g yarn@1.22.22

# Crear usuario de desarrollo con acceso al socket Docker
RUN useradd -m -s /bin/bash vscode && \
    usermod -aG root vscode && \
    mkdir -p /workspaces/thingsboard && \
    chown -R vscode:vscode /workspaces

# Directorio de trabajo
WORKDIR /workspaces/thingsboard

# Usar usuario de desarrollo
USER vscode

CMD ["sleep", "infinity"]