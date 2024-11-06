## Introdução

A Garantia de Qualidade (QA) abrange isolamento de funcionalidades, detecção rápida de erros, confiabilidade, refatoração segura, verificação de interações, facilidade de manutenção entre outros processos e atividades realizados durante o ciclo de vida da nossa aplicação. O objetivo principal é garantir que a nossa aplicação esteja em conformidade com os requisitos especificados pela TecSus. O QA abrange todas as fases de desenvolvimento, desde a concepção inicial até a entrega final e a manutenção contínua.

As atividades relacionadas ao QA, incluem garantir a qualidade das práticas técnicas, como a automação de testes e revisões de código e a qualidade das tarefas de gerenciamento, como planejamento e monitoramento. Isso assegura que a aplicação seja desenvolvida de acordo com os requisitos e expectativas do cliente.

<details>
<summary>Objetivos do QA</summary>

- **Prevenção de Defeitos**: Garantir que problemas e falhas sejam detectados e corrigidos logo nas primeiras etapas do desenvolvimento, evitando erros futuros.
- **Melhoria Contínua**: Implementar práticas que promovam melhorias contínuas tanto no produto quanto nos processos de desenvolvimento.
- **Conformidade com Requisitos**: Assegurar que o software entregue esteja em conformidade com os requisitos funcionais e não funcionais.
- **Satisfação do Cliente**: Garantir que o produto final atenda ou supere as expectativas dos usuários, proporcionando uma experiência positiva.
- **Redução de Custos**: Detectar falhas nas fases iniciais para minimizar custos com retrabalho, manutenção e suporte pós-lançamento.
- **Eficiência e Produtividade**: Otimizar o processo de desenvolvimento para aumentar a produtividade da equipe, reduzindo o tempo de entrega e melhorando a qualidade do software.

</details>

<details>
<summary>Importância do QA no desenvolvimento</summary>

- **Benefícios**:
  * Detecção de erros logo no início.
  * Ciclos de entrega mais rápidos.
  * Melhoria contínua através de feedback constante.
- **Principais Práticas**:
  * **Testes Automatizados**: Automatização de testes de integração.
  * **CI (Continuous Integration)**: Integrações contínuas do código.
<!-- - **Ferramentas Comuns**:
  * **Jenkins**: Para CI/CD.
  * **Selenium**: Para automação de testes de interface.
  * **JUnit**: Para testes de unidade.
  * **SonarQube**: Para análise de código estático.
  * **New Relic**: Para monitoramento de performance. -->

</details>

## Métrica de Qualidade

A definição de métricas é fundamental para monitorar e garantir a qualidade em cada processo do desenvolvimento de software. As métricas fornecem uma base objetiva para avaliar o desempenho das práticas implementadas e identificar áreas de melhoria. Abaixo estão as métricas propostas para cada processo mencionado.

1. Estratégia de Branches (Rastreabilidade)
- Métrica: Taxa de Pull Requests Aprovadas
  * Descrição: Percentual de pull requests aprovadas sem necessidade de correções críticas.
  * Indicador:
    * (Número de Pull Requests Aprovadas sem Correções Críticas / Total de Pull Requests) * 100
- Métrica: Tempo de Reversão
  * Descrição: Tempo médio necessário para reverter uma alteração problemática.
  * Indicador:
    * (Tempo Total de Reversão de Alterações / Número de Alterações Revertidas)

2. Integração Contínua (CI)
- Métrica: Taxa de Sucesso de Builds
  * Descrição: Percentual de builds que passam sem falhas no processo de integração contínua.
  * Indicador:
    * (Número de Builds Bem-sucedidos / Total de Builds) * 100

- Métrica: Tempo de Feedback
  * Descrição: Tempo médio para a execução dos testes e feedback aos desenvolvedores.
  * Indicador:
    * (Tempo Total de Execução dos Testes / Número de Execuções de Testes)

3. Deploy
- Métrica: Taxa de Sucesso de Deploys
  * Descrição: Percentual de deploys que são realizados sem falhas ou interrupções.
  * Indicador:
    * (Número de Deploys Bem-sucedidos / Total de Deploys) * 100
- Métrica: Tempo de Recuperação
  * Descrição: Tempo médio necessário para corrigir e recuperar a aplicação após um deploy falho.
  * Indicador:
    * (Tempo Total de Recuperação / Número de Falhas de Deploy)

4. Testes de Unidade
- Métrica: Cobertura de Código
  * Descrição: Percentual de linhas de código cobertas por testes unitários.
  * Indicador:
    * (Linhas de Código Cobertas por Testes / Linhas de Código Total) * 100
- Métrica: Taxa de Detecção Precoce de Bugs
  * Descrição: Percentual de bugs detectados durante os testes unitários antes de chegar à integração.
  * Indicador:
    * (Número de Bugs Detectados em Testes Unitários / Total de Bugs Detectados) * 100

5. Testes de Integração
- Métrica: Tempo de Execução dos Testes de Integração
  * Descrição: Tempo médio para a execução dos testes de integração.
  * Indicador:
    * (Tempo Total de Execução dos Testes de Integração / Número de Execuções)
- Métrica: Taxa de Passagem de Testes de Integração
  * Descrição: Percentual de testes de integração que passam sem falhas.
  * Indicador:
    * (Número de Testes de Integração Bem-sucedidos / Total de Testes de Integração) * 100

6. Documentação
- Métrica: Atualização da Documentação
  * Descrição: Frequência com que a documentação é revisada e atualizada após alterações no software.
  * Indicador:
    * (Número de Atualizações de Documentação / Total de Alterações no Sistema) * 100

<!--
## Plano de Garantia de Qualidade do Software

A seguir está a descrição detalhada das práticas de Garantia de Qualidade implementadas no projeto.

### **1. Estratégia de Branches (Rastreabilidade)**

**Importância:** A estratégia de rastreabilidade garantiu a conexão entre requisitos, user stories, critérios de aceitação e o status de desenvolvimento do projeto, demonstrando a eficácia de branches no controle de versão e permitindo que diferentes funcionalidades, correções de bugs e experimentos fossem desenvolvidos de forma independente, sem interferir nas outras funcionalidades.

**Impacto na Qualidade:**

- **Isolamento de Funcionalidades:** Facilita o desenvolvimento de novas funcionalidades sem comprometer a estabilidade do código principal.
- **Histórico de Mudanças:** Fornece um registro claro de todas as modificações feitas no código, essencial para auditorias e acompanhamento da evolução do software. 
- **Facilidade de Reversão:** Torna mais simples reverter mudanças problemáticas, minimizando o impacto de erros no código principal.

> Para mais detalhes, consulte a página sobre [Rastreabilidade de Requisitos](https://github.com/equipe-javali/API_4/wiki/Rastreabilidade-de-Requisitos).

### **2. CI (Integração Contínua)**

**Importância:** O processo de integração contínua consistiu na integração do código das branches de desenvolvimento na branch main através da validação dos testes unitários, pull request e testes de integração, garantindo que a aplicação seja distribuida sempre em um estado funcional.

**Impacto na Qualidade:**

- **Detecção Rápida de Erros:** Identifica falhas rapidamente, permitindo que sejam corrigidas antes de se tornarem grandes obstáculos.
- **Feedback Rápido:** Proporciona feedback imediato sobre a qualidade do código, assegurando altos padrões de qualidade.
- **Automação de Tarefas Repetitivas:** Automatiza tarefas repetitivas, como testes e builds, aumentando a eficiência da equipe.

### **3. Deploy**

**Importância:** O deploy ocorre após as etapas da integração contínua, efetuando a instalação e atualização de dependências, o processo de build e a publicação da aplicação atualizada para o ambiente de produção, evitando erros durante o processo.

**Impacto na Qualidade:**

- **Confiabilidade:** Um processo de deploy bem estruturado minimiza o risco de falhas, garantindo que o software funcione corretamente após o lançamento.
- **Consistência:** Automatiza a implantação para garantir que o software seja distribuído uniformemente em todos os ambientes.
- **Rápida Recuperação:** Permite reverter rapidamente para versões anteriores em caso de problemas, reduzindo o impacto para os usuários.

> Para mais detalhes, consulte a página sobre [Deploy Automático](https://github.com/equipe-javali/API_4/wiki/DevOps-‐-Deploy-Automático).


### **4. Testes de Unidade**
**Importância**: Os testes unitários são realizados pelo desenvolvedor da tarefa antes da realização do pull request, verificando individualmente cada funcionalidade realizada ou influenciada na tarefa, amenizando a quantidade de erros da aplicação e garantindo que a tarefa foi realizada corretamente de forma isolada.

**Impacto na Qualidade**:

- **Detecção de Bugs**: Ajuda a identificar e corrigir falhas logo no início do desenvolvimento.
- **Documentação de Código**: Serve como documentação do comportamento esperado do código.
- **Refatoração Segura**: Permite refatorar o código com segurança, sabendo que os testes detectarão quaisquer problemas.

> Para mais detalhes, consulte a página sobre [Testes (Testes Unitários)](https://github.com/equipe-javali/API_4/wiki/DevOps-‐-Testes#unitario).

### **5. Testes de Integração**
**Importância:** Os testes de integração são realizados de maneira automática no processo de integração contínua, realizado após o pull request, validando o funcionamento das diferentes partes da aplicação em conjunto, detectando erros e garantindo que a aplicação como um todo funcione corretamente.

**Impacto na Qualidade:**

- **Verificação de Interações:** Garante que os módulos integrados funcionem como esperado, detectando problemas de comunicação.
- **Cobertura de Cenários Reais:** Aumenta a confiança de que o software funcionará adequadamente no ambiente de produção.
- **Redução de Riscos:** Melhora a estabilidade do software, reduzindo o risco de falhas em produção.

> Para mais detalhes, consulte a página sobre [Testes (Testes de Integração)](https://github.com/equipe-javali/API_4/wiki/DevOps-‐-Testes#testes-de-integração)

### 6. Documentação
**Importância:** A documentação teve como objetivo garantir a comunicação clara dos procedimentos e dos processos realizados na aplicação, afim de documentar o valor das entregas e facilitar o desenvolvimento e a manutenção dela.

**Impacto na Qualidade:**

- **Facilidade de Manutenção:** Torna a manutenção do software mais eficiente ao fornecer um guia claro sobre como o sistema funciona.
- **Onboarding de Novos Desenvolvedores:** Facilita a integração de novos membros na equipe, tornando-os produtivos mais rapidamente.
- **Redução de Erros:** Evita erros causados pela falta de compreensão sobre o funcionamento do sistema.
