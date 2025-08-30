# Deploy do Portainer

Este diretório contém as configurações para o deploy do Portainer utilizando Docker Compose.

## Estrutura

Cada subdiretório corresponde a uma versão específica do Portainer CE e contém o arquivo `docker-compose.yml` para essa versão. Isso permite um gerenciamento de versão claro e facilita upgrades ou downgrades.

- `2.33.1-alpine/`: Contém os arquivos de deploy para o Portainer CE 2.33.1 (versão Alpine).

## Como Usar

1.  Navegue até o diretório da versão que você deseja implantar:
    ```sh
    cd /path/to/compose-verse/src/portainer/[versao]
    ```

2.  Execute o Docker Compose para iniciar o contêiner do Portainer em modo detached (segundo plano):
    ```sh
    docker-compose up -d
    ```

## Configuração Inicial

Após iniciar o contêiner, acesse a interface de usuário do Portainer navegando para `https://<ip-do-seu-servidor>:9443` em seu navegador web.

Você será solicitado a criar uma conta de administrador inicial. Este é o método recomendado e mais seguro para configurar sua instância do Portainer.