# API_4 CI/CD Documentation

## Table of Contents

1. [Visão Geral](#visão-geral)
2. [Fluxo de Trabalho da CI](#fluxo-de-trabalho-da-ci)
3. [Estrutura dos Pipelines de CI/CD](#estrutura-dos-pipelines-de-cicd)
    - [1. Pipelines Separados para Backend e Frontend](#1-pipelines-separados-para-backend-e-frontend)
        - [Backend (`API_4_BACK`)](#backend-api_4_back)
            - [Pipeline de CI](#pipeline-de-testes-unitários)
            - [Testes de Integração](#pipeline-de-testes-de-integração)
            - [Deploy](#deploy-backend)
        - [Frontend (`API_4_FRONT`)](#frontend-api_4_front)
            - [Pipeline de CI](#pipeline-de-testes-unitários-1)
            - [Testes de Integração](#pipeline-de-testes-de-integração-1)
            - [Deploy](#deploy-frontend)
5. [Considerações Adicionais](#considerações-adicionais)
6. [Benefícios da Integração Contínua no Projeto](#benefícios-da-integração-continua-no-projeto)

---

## Visão Geral

A **Integração Contínua (CI)** é uma prática essencial no processo de desenvolvimento ágil, permitindo que as equipes integrem suas mudanças de código de forma frequente e automatizada. No projeto **API_4**, a CI é implementada utilizando o **GitHub Actions**, garantindo que cada alteração no código seja verificada, testada e preparada para o deploy de maneira eficiente e consistente.

## Fluxo de Trabalho da CI

O fluxo de integração contínua no **API_4** segue os seguintes passos:

1. **Gerenciamento de Tarefas no Taiga**
   - A partir do backlog, as tarefas a serem desenvolvidas são criadas no **Taiga**.
   - As tarefas no Taiga são atribuídas aos desenvolvedores responsáveis.

2. **Desenvolvimento em Branches de Tarefa**
   - Trabalhamos com uma estrutura de branches trunk-based.
   - Cada desenvolvedor cria uma branch específica para a tarefa, identificada pelo nome, por exemplo, `Task-77`.
   - O desenvolvimento da funcionalidade acontece nessa branch, com commits frequentes que refletem o progresso.

4. **Integração via Pull Request (PR)**
   - Quando há progresso significativo na funcionalidade (idealmente a cada dia), o desenvolvedor deve criar um **Pull Request** (PR) para integrar a branch da tarefa (`Task-XX`) à branch `main`.
   - O próprio desenvolvedor revisa e aprova o PR, desencadeando a pipeline principal de CI (seja no backend ou no frontend).

5. **Integração por commit diretamente na branch main**
   - Se houver necessidade de alterar algo no código e for feito um commit na branch main, a pipeline principal de CI também é acionada.

5. **Pipeline Principal de CI (main-ci-pipeline.yml)**
   - Este pipeline é acionado por pushes ou pull requests na branch main
   - Instala todas as **dependências** do projeto
   - Verifica a qualidade do código com **ESLint**
   - Executa os **testes unitários**
   - Armazena os resultados dos testes como artefato
   - Realiza o **build** do projeto

O pipeline é importante pois:
- Garante que o código está seguindo os padrões de qualidade
- Verifica se os testes estão passando
- Confirma que o build do projeto pode ser feito
- Mantém um histórico dos resultados dos testes
- Previne que código com problemas seja integrado à branch main

Ao fazer um pull request ou commit na branch main, o desenvolvedor deve observar se os processos do Pipeline Principal de CI são concluídos com sucesso. Se houver erros, ele precisa corrigi-los e refazer o pull request ou push para a branch main. Tipos de erros:
- 1. **Instalação de Dependências**: Conflito de versões das dependências
   Solução: Verificar a compatibilidade das dependências no package.json
- 2. **Verificação de Qualidade (ESLint)**: Descumprimento de padrões de código (como formatação)
   Solução: Verificar os logs do ESLint e corrigir o código
- 3. **Testes Unitários**:         
    - Falha nos testes
       Solução: Verificar logs e corrigir implementação
    - Cobertura insuficiente
       Solução: Adicionar mais casos de teste
- 4. **Build do Projeto**:
    Solução: verificar os logs do build e fazer as correções necessárias


    - **Testes de Integração** por **acionamento manual** (veja detalhes sobre os [testes de integração](https://github.com/equipe-javali/API_4/wiki/DevOps-%E2%80%90-Testes#testes-de-integra%C3%A7%C3%A3o)):
O desenvolvedor que estiver responsável pelos testes de integração, alguém com conhecimentos mais amplos sobre o código do projeto, determina quando o código para a realização do teste já foi desenvolvido e quando é adequado que o teste de integração seja executado. 
Ao acionar os estes de integração, o desenvolvedor deve observar se há erros durante o processo. Caso necessário, ele deve encaminhar o problema ao desenvolvedor (ou desenvolvedores) que criou a funcionalidade que está causando os problemas. 
Seu acionamento é feito na aba Github Actions:
![AcionManual_Integration_Tests](https://github.com/user-attachments/assets/a8e74001-395e-4196-b062-b5c98e6f6d5c)
   
   - **Deploy Automático** (veja detalhes sobre os [**deploys do backend e frontend**](https://github.com/equipe-javali/API_4/wiki/DevOps-%E2%80%90-Deploy-Autom%C3%A1tico):
      - Após a execução bem sucedida dos testes de integração (seja do backend ou do frontend), o respectivo deploy é disparado automaticamente. 
      - Como o deploy é desencadeado pelos testes de integração, o desenvolvedor que aciona os testes de integração também deve observar se o deploy acionado em seguida é executado sem erros. Se houver erros, deve investigar sua causa e comunicar o desenvolvedor da funcionalidade ou comunicar à equipe para que a causa dos erros seja identificada.


## Estrutura dos Pipelines de CI/CD

### 1. Pipelines Separados para Backend e Frontend

#### Backend (`API_4_BACK`)

##### Pipeline de Testes Unitários

```yaml:API_4_BACK/.github/workflows/ci-unit-test.yml
name: CI Unit Tests

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build-and-test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'

      - name: Install dependencies
        run: npm install

      - name: Run unit tests
        run: npm test

      - name: Upload Test Results
        if: always()
        uses: actions/upload-artifact@v3
        with:
          name: test-results
          path: test-results.xml

      - name: Build
        run: npm run build
```

##### Pipeline de Testes de Integração

```yaml:API_4_BACK/.github/workflows/ci-integration-tests.yml
name: CI Backend Integration Tests

on:
  workflow_dispatch:       # Permite acionamento manual do workflow

  jobs:
  test-integration:
    name: Testes de Integração
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'

      - name: Install dependencies
        run: npm install

      - name: Run integration tests
        run: npm run test:integration

      - name: Build
        run: npm run build
```

#### Frontend (`API_4_FRONT`)

##### Pipeline de Testes Unitários

```yaml:API_4_FRONT/.github/workflows/ci-unit-tests.yml
name: CI Frontend Unit Tests

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  test-unit:
    runs-on: ubuntu-latest

    defaults:
      run:
        working-directory: api4  # Define o diretório de trabalho padrão

    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'

      - name: Install dependencies
        run: npm install

      - name: Run unit tests
        run: npm run test:unit

      - name: Build
        run: npm run build
```

##### Pipeline SonarCloud

```
name: SonarCloud Analysis

on:
  workflow_run:
    workflows: ["CI Unit Tests"]
    types:
      - completed

jobs:
  sonarcloud:
    if: ${{ github.event.workflow_run.conclusion == 'success' }}
    runs-on: ubuntu-latest

    defaults:
      run:
        working-directory: api4  # Define o diretório de trabalho padrão

    steps:
      - name: Checkout code
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'

      - name: Install dependencies
        run: npm install

      - name: SonarQube Cloud Scan
        uses: SonarSource/sonarcloud-github-action@master
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
```

##### Pipeline de Testes de Integração

```yaml:API_4_FRONT/.github/workflows/ci-integration-tests.yml
name: CI Frontend Integration Tests

on:
  workflow_dispatch:       # Permite acionamento manual do workflow

jobs:
  test-integration:
    name: Testes de Integração
    runs-on: ubuntu-latest

    defaults:
      run:
        working-directory: api4  # Define o diretório de trabalho padrão

    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'

      - name: Install dependencies
        run: npm install

      - name: Run integration tests
        run: npm run test:integration

      - name: Build
        run: npm run build
```

### 2. Pipeline de Deploy Automático

#### Deploy Backend

```yaml:API_4_BACK/.github/workflows/deploy.yml
name: Deploy

on:
  workflow_run:
    workflows: ["CI Backend Integration Tests"]  # Nome exato do workflow de CI
    types:
      - completed

jobs:
  deploy:
    if: ${{ github.event.workflow_run.conclusion == 'success' && github.event.workflow_run.head_branch == 'main' }}
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: SSH Setup
        run: |
          mkdir -p ~/.ssh
          echo "${{ secrets.AWS_SSH_PUB_KEY }}" > ~/.ssh/id_rsa
          chmod 600 ~/.ssh/id_rsa
          echo "StrictHostKeyChecking no" >> ~/.ssh/config
          echo "Host *" >> ~/.ssh/config
          echo "    ServerAliveInterval 20" >> ~/.ssh/config
          echo "    TCPKeepAlive no" >> ~/.ssh/config
          eval "$(ssh-agent -s)"
          ssh-add ~/.ssh/id_rsa

      - name: Deploy
        run: |
          echo "Iniciando o processo de deploy..."
          ssh -i ~/.ssh/id_rsa -o "StrictHostKeyChecking=no" ubuntu@"${{ secrets.AWS_HOST }}" << 'EOF'
            echo "Finalizando processos Node.js existentes..."
            pkill -f "node build/main.js" || echo "Processo Node.js não está rodando."
            echo "Atualizando o repositório..."
            cd API_4_BACK
            git pull origin main
            echo "Instalando dependências..."
            npm install
            echo "Compilando o código TypeScript..."
            npx tsc
            echo "Iniciando a aplicação..."
            nohup node build/main.js > output.log 2>&1 &
            echo "Deploy concluído com sucesso."
          EOF
```

#### Deploy Frontend **INSERIR AQUI SCRIPT DE DEPLOY AUTOMÁTICO DO FRONT**

```yaml:API_4_FRONT/.github/workflows/deploy.yml
```

## SonarCloud no Fluxo de CI

O **SonarCloud** é integrado aos pipelines de CI do backend e frontend para garantir a qualidade do código e identificar potenciais vulnerabilidades. A análise de código é realizada após a etapa de testes unitários do Frontend e do Backend.

### Benefícios do SonarCloud

- **Detecção de Vulnerabilidades**: Identifica falhas de segurança no código.
- **Qualidade do Código**: Avalia a qualidade do código baseado em métricas predefinidas.
- **Manutenibilidade**: Ajuda a manter o código limpo e fácil de manter.
- **Feedback Rápido**: Fornece feedback imediato aos desenvolvedores sobre a qualidade de suas alterações.

## Considerações Adicionais

- **Branches Existentes**:
  - `main`: Branch principal para produção no backend e frontend.
  - `Task-XX`: Branches específicas para cada tarefa.

- **Frequência de Integração**:
  - Recomenda-se que os desenvolvedores realizem integrações ao menos uma vez por dia para evitar acumulação de mudanças e facilitar a detecção de conflitos.

- **Correções Rápidas**:
  - Correções emergenciais são realizadas diretamente na branch `main` com commits claramente identificados como `fix`.

## Benefícios da Integração Contínua no Projeto

- **Detecção Precoce de Erros**: Automatizando as verificações a cada integração, é possível identificar e corrigir erros rapidamente.
- **Automatização do Processo de Build**: Reduz a intervenção manual, aumentando a eficiência e a consistência dos builds.
- **Facilidade no Deploy**: Com a CI bem configurada, o processo de deploy torna-se mais ágil e menos suscetível a falhas humanas.
- **Melhoria na Colaboração**: Facilitando a integração frequente, os desenvolvedores colaboram de forma mais eficaz, minimizando conflitos de código.
- **Qualidade do Código**: Ferramentas como o SonarCloud asseguram que o código mantenha padrões elevados de qualidade e segurança.

---