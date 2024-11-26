# API_4 CI/CD Documentation

## Table of Contents

1. [Visão Geral](#visão-geral)
2. [Fluxo de Trabalho da CI](#fluxo-de-trabalho-da-ci)
3. [Estrutura dos Pipelines de CI/CD](#estrutura-dos-pipelines-de-cicd)
    - [1. Pipelines Separados para Backend e Frontend](#1-pipelines-separados-para-backend-e-frontend)
        - [Backend (`API_4_BACK`)](#backend-api_4_back)
            - [Pipeline de Testes Unitários](#pipeline-de-testes-unitários)
            - [Pipeline de análise de código SonarCloud](#pipeline-sonarcloud)
            - [Pipeline de Testes de Integração](#pipeline-de-testes-de-integração)
            - [Pipeline de Deploy do Backend](#deploy-backend)
        - [Frontend (`API_4_FRONT`)](#frontend-api_4_front)
            - [Pipeline de Testes Unitários](#pipeline-de-testes-unitários-1)
            - [Pipeline de análise de código SonarCloud](#pipeline-sonarcloud-1)
            - [Pipeline de Testes de Integração](#pipeline-de-testes-de-integração-1)
            - [Pipeline de Deploy do Frontend](#deploy-frontend)
    - [2. Pipeline de Testes Pós-deploy End-to-End (E2E)](#3-pipeline-de-testes-end-to-end-e2e)
4. [SonarCloud no Fluxo de CI](#sonarcloud-no-fluxo-de-ci)
5. [Considerações Adicionais](#considerações-adicionais)
6. [Benefícios da Integração Contínua no Projeto](#benefícios-da-integração-continua-no-projeto)
7. [Referências](#referências)

---

## Visão Geral

A **Integração Contínua (CI)** é uma prática essencial no processo de desenvolvimento ágil, permitindo que as equipes integrem suas mudanças de código de forma frequente e automatizada. No projeto **API_4**, a CI é implementada utilizando o **GitHub Actions**, garantindo que cada alteração no código seja verificada, testada e preparada para o deploy de maneira eficiente e consistente.

## Fluxo de Trabalho da CI

O fluxo de integração contínua no **API_4** segue os seguintes passos:

1. **Planejamento e Criação do Backlog**
   - Em contato com o cliente e reuniões com a equipe de desenvolvimento, o **Product Owner (PO)** elabora o backlog total e o backlog da sprint atual.

2. **Gerenciamento de Tarefas no Taiga**
   - A branch `main` é utilizada para criar as tarefas no **Taiga**.
   - As tarefas no Taiga são atribuídas aos desenvolvedores responsáveis.

3. **Desenvolvimento em Branches de Tarefa**
   - Trabalhamos com uma estrutura de branches trunk-based.
   - Cada desenvolvedor cria uma branch específica para a tarefa, identificada pelo nome, por exemplo, `Task-77`.
   - O desenvolvimento da funcionalidade acontece nessa branch, com commits frequentes que refletem o progresso.

4. **Integração via Pull Request (PR)**
   - Quando há progresso significativo na funcionalidade (idealmente a cada dia), o desenvolvedor cria um **Pull Request** (PR) para integrar a branch da tarefa (`Task-XX`) à branch `main`.
   - O próprio desenvolvedor revisa e aprova o PR, desencadeando o pipeline de testes unitários (tanto no backend quanto no frontend).

5. **Execução dos Pipelines de CI**
   - **GitHub Actions** monitora a branch `main` para eventos de `push` e `pull_request`.
   - **Pipelines Separados para Backend e Frontend**:
     - **Backend (`API_4_BACK`)**
       - **Testes Unitários**: Executados em cada pull request e pushes para a branch main.
       - **Análise de código SonarCloud**: Executado assim que os testes unitários são concluídos.
       - **Testes de Integração**: Executados diariamente à meia-noite UTC ou por acionamento manual do workflow. A execução automática diária pode ser comentada conforme as necessidades da equipe de desenvolvimento. Assim, os desenvolvedores determinam quando todo código a ser testado no teste de integração está pronto e acionam o teste manualmente pela aba Github Actions:
![AcionManual_Integration_Tests](https://github.com/user-attachments/assets/a8e74001-395e-4196-b062-b5c98e6f6d5c)
     - **Frontend (`API_4_FRONT`)**
       - **Testes Unitários**: Executados em cada pull request e pushes para a branch main.
       - **Análise de código SonarCloud**: Executado assim que os testes unitários são concluídos.
       - **Testes de Integração**: Executados diariamente à meia-noite UTC ou por acionamento manual do workflow. Configurados da mesma forma que os testes de integração do backend. Cabe aos desenvolvedores usar a configuração automática ou manual de forma adequada. O acionamento manual pode ser feito pela aba Github Actions:
![AcionManualFront_Integration_Tests](https://github.com/user-attachments/assets/27471df4-4e4e-4fd3-9659-19c11d736cd4)
6. **Deploy Automático**
   - **Deploy Separado para Backend e Frontend**:
     - **Backend**: Deploy automático disparado após aprovação nos testes de integração.
     - **Frontend**: Deploy automático disparado após aprovação nos testes de integração.
   - **Verificação Pós-Deploy**: Utiliza comandos `curl` para assegurar que os serviços estão respondendo conforme o esperado após o deploy.

7. **Testes End-to-End (E2E)**
   - Implementação de testes E2E para garantir que o frontend está interagindo corretamente com o backend após o deploy.
   - **Ferramentas Utilizadas**: Cypress.
   - **Execução dos Testes**: Realizados após o deploy de ambos os componentes, garantindo a integração completa do sistema.

8. **Monitoramento e Feedback**
   - Ferramentas de monitoramento acompanham a saúde do sistema e alertam sobre possíveis problemas.
   - Logs e artefatos do build são analisados para identificar possíveis melhorias ou correções futuras.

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
        run: npm run test:unit
      - name: Build
        run: npm run build

      - name: Upload Test Results
        if: always()
        uses: actions/upload-artifact@v3
        with:
          name: test-results
          path: test-results.xml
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

```yaml:API_4_BACK/.github/workflows/ci-integration-tests.yml
name: CI Backend Integration Tests

on:
  schedule:
    - cron: '0 0 * * *' # Executa diariamente à meia-noite UTC - COMENTE SE NECESSÁRIO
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
  schedule:
    - cron: '0 0 * * *' # Executa diariamente à meia-noite UTC - COMENTE SE NECESSÁRIO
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

#### Deploy Frontend
(***em desenvolvimento***)

```yaml:API_4_FRONT/.github/workflows/deploy.yml
name: Deploy Frontend

on:
  push:
    branches: [ main ]
  workflow_dispatch: # Permite o deploy manual

jobs:
  deploy:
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

      - name: Build
        run: npm run build

      - name: Deploy to Vercel
        run: vercel --prod
        env:
          VERCEL_TOKEN: ${{ secrets.VERCEL_TOKEN }}

      - name: Verify Deployment
        run: |
          curl -f https://frontend.yourdomain.com || exit 1
```

(***em desenvolvimento***)
### 3. Pipeline de Testes End-to-End (E2E) 

```yaml:API_4/.github/workflows/e2e-tests.yml
name: E2E Tests

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  e2e:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'

      - name: Install dependencies
        run: |
          cd API_4_BACK
          npm install
          cd ../API_4_FRONT
          npm install

      - name: Start Backend
        run: |
          cd API_4_BACK
          npm run build
          nohup node build/main.js &

      - name: Start Frontend
        run: |
          cd API_4_FRONT
          npm run build
          vercel --prod &

      - name: Wait for Services
        run: sleep 30 # Aguardar os serviços iniciarem

      - name: Run E2E Tests
        run: |
          cd API_4_FRONT
          npx cypress run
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

- **Segurança**:
  - As chaves e tokens sensíveis devem ser armazenados como [Secrets no GitHub](https://docs.github.com/pt/actions/security-guides/encrypted-secrets) para garantir a segurança durante os processos de build e deploy.

## Benefícios da Integração Contínua no Projeto

- **Detecção Precoce de Erros**: Automatizando as verificações a cada integração, é possível identificar e corrigir erros rapidamente.
- **Automatização do Processo de Build**: Reduz a intervenção manual, aumentando a eficiência e a consistência dos builds.
- **Facilidade no Deploy**: Com a CI bem configurada, o processo de deploy torna-se mais ágil e menos suscetível a falhas humanas.
- **Melhoria na Colaboração**: Facilitando a integração frequente, os desenvolvedores colaboram de forma mais eficaz, minimizando conflitos de código.
- **Qualidade do Código**: Ferramentas como o SonarCloud asseguram que o código mantenha padrões elevados de qualidade e segurança.

## Referências

- [GitHub Actions Documentation](https://docs.github.com/actions)
- [SonarCloud GitHub Action](https://github.com/SonarSource/sonarcloud-github-action)
- [Vercel CLI](https://vercel.com/docs/cli)
- [Cypress Documentation](https://docs.cypress.io)
- [Encrypted Secrets in GitHub](https://docs.github.com/pt/actions/security-guides/encrypted-secrets)

---

*(fim da documentação)*