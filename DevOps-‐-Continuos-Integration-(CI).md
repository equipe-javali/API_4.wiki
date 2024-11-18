# DevOps - Integração Contínua (CI)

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
   - Cada desenvolvedor cria uma branch específica para a tarefa, identificada pelo nome, por exemplo, `Task-77`.
   - O desenvolvimento da funcionalidade acontece nessa branch, com commits frequentes que refletem o progresso.

4. **Integração via Pull Request (PR)**
   - Quando há progresso significativo na funcionalidade (idealmente a cada dia), o desenvolvedor cria um **Pull Request** (PR) para integrar a branch da tarefa (`Task-XX`) à branch `main`.
   - O próprio desenvolvedor revisa e aprova o PR, desencadeando o processo de CI.

5. **Execução do Pipeline de CI**
   - O **GitHub Actions** monitora a branch `main` para eventos de `push` e `pull_request`.
   - Ao aprovar o PR, o pipeline de CI é iniciado automaticamente, realizando as seguintes etapas:
     - **Checkout do Código:** Obtém o código-fonte da branch `main`.
     - **Configuração do Ambiente:** Configura o ambiente Node.js versão 18.
     - **Instalação de Dependências:** Executa `npm install` para instalar as dependências do projeto.
     - **Testes Automatizados:** (Atualmente comentado e simulado) Executa testes automatizados para verificar a integridade do código.
     - **Build do Projeto:** Compila o projeto utilizando `npm run build`.
     - **Upload de Artefatos:** Faz upload dos resultados dos testes para análise.

6. **Deploy Automático**
   - Se todas as etapas do pipeline de CI forem bem-sucedidas, o processo de **deploy automático** é acionado.
   - O sistema é atualizado na nuvem, garantindo que a versão mais recente esteja no ar sem intervenção manual.

7. **Manutenção da Branch `main`**
   - A branch `main` contém o código estável e pronto para produção.
   - Não mantemos uma branch de teste; toda a integração é feita diretamente na branch `main`.

8. **Correções no Código**
   - Caso seja identificada a necessidade de correções, os desenvolvedores realizam as alterações diretamente na branch `main`, utilizando commits com a descrição no formato `fix - {alterações feitas}`.

## Configuração do Pipeline de CI no GitHub Actions

A configuração do pipeline de CI está localizada no arquivo `.github/workflows/ci.yml`. A seguir, detalhamos as etapas configuradas neste arquivo:


### Descrição das Etapas

1. **Gatilhos (`on`)**
   - O pipeline é acionado em eventos de `push` e `pull_request` na branch `main`.

2. **Jobs**
   - **build:** Define um job chamado `build` que será executado em um ambiente `ubuntu-latest`.

3. **Steps**
   - **Checkout code:** Utiliza a ação `actions/checkout@v3` para obter o código-fonte do repositório.
   - **Setup Node.js:** Configura o ambiente Node.js na versão 18 usando `actions/setup-node@v3`.
   - **Install dependencies:** Instala as dependências do projeto com `npm install`.
   - **Testes (Comentados):**
     - As etapas de lint e testes estão atualmente comentadas e substituídas por uma simulação de sucesso.
   - **Simulate Test Success:** Simula a passagem dos testes com um comando `echo`.
   - **Build:** Executa o build do projeto com `npm run build`.
   - **Upload Test Results:** Faz o upload dos resultados dos testes, mesmo que falhem, utilizando `actions/upload-artifact@v3`.

## Considerações Adicionais

- **Branches Existentes:**
  - `main`: Branch principal para produção no backend e frontend.
  - `Task-XX`: Branches específicas para cada tarefa.

- **Frequência de Integração:**
  - Recomenda-se que os desenvolvedores realizem integrações ao menos uma vez por dia para evitar acumulação de mudanças e facilitar a detecção de conflitos.

- **Correções Rápidas:**
  - Correções emergenciais são realizadas diretamente na branch `main` com commits claramente identificados como `fix`.

## Benefícios da Integração Contínua no Projeto

- **Detecção Precoce de Erros:** Automatizando as verificações a cada integração, é possível identificar e corrigir erros rapidamente.
- **Automatização do Processo de Build:** Reduz a intervenção manual, aumentando a eficiência e a consistência dos builds.
- **Facilidade no Deploy:** Com a CI bem configurada, o processo de deploy torna-se mais ágil e menos suscetível a falhas humanas.
- **Melhoria na Colaboração:** Facilitando a integração frequente, os desenvolvedores colaboram de forma mais eficaz, minimizando conflitos de código.
