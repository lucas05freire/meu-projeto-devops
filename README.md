# Meu Projeto DevOps

Projeto prático construído no **Bootcamp DevOps 2026 do Instituto Matera** (nov/2026): uma esteira completa de **build → test → deploy** para uma aplicação web, do script em Shell até a integração contínua no GitHub Actions e o empacotamento com Docker.

## O que este projeto demonstra

- **Automação com Shell Script:** scripts separados por etapa (build, teste, deploy) e um orquestrador que para a esteira no primeiro erro (`set -e`), protegendo a "produção".
- **Integração contínua (CI):** a cada `push` na `main` ou `pull request`, o GitHub Actions executa o build e o teste automaticamente.
- **Containers:** imagem da aplicação baseada em `nginx:alpine` e ambiente com Docker Compose (aplicação + Redis).
- **Operação de infraestrutura:** script de health check que verifica internet, uso de disco (alerta acima de 80%), memória e tempo ligado da máquina.

## Stack

Linux · Bash · Git/GitHub · GitHub Actions · Docker · Docker Compose · Nginx · Redis

## Estrutura

```
.
├── .github/workflows/ci.yml   # pipeline de CI (build + teste)
├── scripts/
│   ├── build.sh               # gera a aplicação (app/index.html)
│   ├── test.sh                # valida se o conteúdo esperado existe
│   ├── deploy.sh              # publica em ~/producao
│   ├── pipeline.sh            # roda build → test → deploy em sequência
│   ├── pipeline-show.sh       # mesma esteira, com saída visual por stage
│   ├── healthcheck.sh         # saúde básica da máquina
│   └── relatorio.sh           # relatório rápido do sistema
├── Dockerfile                 # imagem nginx:alpine com a aplicação
└── compose.yaml               # app (porta 8080) + Redis
```

## Como rodar

Pré-requisitos: Linux (ou WSL), Git e Docker. Os scripts usam o caminho `~/meu-projeto-devops`, então clone o repositório na sua home:

```bash
git clone https://github.com/lucas05freire/meu-projeto-devops.git ~/meu-projeto-devops
cd ~/meu-projeto-devops
```

**Esteira local (build → test → deploy):**

```bash
cd scripts
./pipeline.sh        # ou ./pipeline-show.sh para a versão visual
```

**Aplicação em container:**

```bash
./scripts/build.sh               # gera app/index.html
docker compose up -d --build     # sobe app + Redis
# acesse http://localhost:8080
```

**Health check da máquina:**

```bash
./scripts/healthcheck.sh
```

## Pipeline de CI

O workflow `.github/workflows/ci.yml` roda em `ubuntu-latest` e executa:

1. **Checkout** do código
2. **Build** (`scripts/build.sh`)
3. **Teste** (`scripts/test.sh`) — se o conteúdo esperado não for encontrado, o job falha e o problema aparece no pull request antes de chegar à `main`.

## Próximos passos

- [ ] Trocar caminhos fixos (`~/meu-projeto-devops`) por caminhos relativos ao repositório
- [ ] Adicionar `docker build` e o health check ao CI
- [ ] Publicar a imagem em um registry (GitHub Container Registry)
- [ ] Provisionar a infraestrutura na AWS com Terraform

## Autor

**Lucas Freire** — Infraestrutura e Cloud em transição para DevOps
[LinkedIn](https://www.linkedin.com/in/lucassantosfreire/)
