# Compose Verse

Um repositório centralizado de configurações Docker Compose para facilitar o deploy de diversos serviços.

## 🚀 Sobre o Projeto

O `Compose Verse` nasceu da necessidade de ter um local único e versionado para configurações de `docker-compose.yml` de diferentes aplicações. O objetivo é fornecer arquivos de composição testados, seguros e fáceis de usar, seguindo as melhores práticas.

## 🛠️ Pré-requisitos

Antes de começar, garanta que você tem as seguintes ferramentas instaladas em seu ambiente:

-   [Docker](https://docs.docker.com/get-docker/)
-   [Docker Compose](https://docs.docker.com/compose/install/)

## 📁 Estrutura do Repositório

O repositório está organizado por serviços. Cada serviço possui seu próprio diretório dentro de `src/`, que por sua vez pode conter subdiretórios para diferentes versões da aplicação.

```
/
├── src/
│   ├── servico-a/
│   │   ├── 1.0.0/
│   │   │   └── docker-compose.yml
│   │   └── README.md
│   └── servico-b/
│       └── docker-compose.yml
└── README.md
```

## ▶️ Como Usar

1.  Navegue até o diretório do serviço e versão que deseja implantar:
    ```sh
    cd src/<nome-do-servico>/[versao]
    ```

2.  Inicie o serviço usando o Docker Compose:
    ```sh
    docker-compose up -d
    ```

3.  Para mais detalhes, configurações específicas ou passos de pós-instalação, consulte o `README.md` dentro do diretório de cada serviço.

## ❤️ Contribuições

Contribuições são bem-vindas! Se você deseja adicionar um novo serviço ou melhorar uma configuração existente, por favor, abra uma Pull Request.

## 📄 Licença

Distribuído sob a licença MIT. Veja `LICENSE` para mais informações.