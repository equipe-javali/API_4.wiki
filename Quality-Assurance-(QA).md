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

</details>

## Métrica de Qualidade

A definição de métricas é essencial para monitorar e garantir a qualidade de cada etapa no desenvolvimento de software. Elas proporcionam uma base objetiva para avaliar o desempenho das práticas implementadas e identificar áreas de melhoria. Abaixo estão as métricas propostas para cada um dos processos mencionados.

### Métricas de resultado
1. **Quantidade de requisitos atendidos por sprint**
  * Descrição: Percentual de requisitos cumpridos com sucesso durante a sprint.
  * Indicador: _`(Número de requisitos atendidos / Total de requisitos prometidos) * 100`_
  * Importância: Avalia a capacidade da equipe de entregar os requisitos prometidos no prazo
  * Automatização: Não possui, feita de modo manual.

2. **Quantidade média de erros por requisições**
  * Descrição: Percentual de requisitos com erros durante a sprint.
  * Indicador: _`(Requisições com erros / Total de requisições) * 100`_
  * Importância: Ajuda a identificar a qualidade das entregas realizadas.
  * Automatização: Não possui, feita de modo manual.

### Métricas para Atendimento do Requisito
1. **Progresso de Entregas do Total**
  * Descrição: Quantidade de Pontos entregues na sprint menos a média de pontos das sprint.
  * Indicador: ![Pontos entregues na Sprint - ( ∑_{i=1}^(Pontos das Sprints) Pontos da Sprint_i / Total de Sprints](https://latex.codecogs.com/png.latex?{\text{Pontos%20entregues%20na%20Sprint}}-%5Cleft(%5Cfrac%7B%5Csum_%7Bi%3D1%7D%5E{\text{Pontos%20das%20Sprints}}%20{\text{Pontos%20da%20Sprint}}_i%7D%7B{\text{Total%20de%20Sprints}}%7D%5Cright))
  * Importância: Ajuda a compreender o quão avançados ou atrasados cada sprint se encontra ou se encontrou em relação a entrega total.
  * Automatização: Possui, Através do Python.

1. **Progresso de Entregas da Sprint**
  * Descrição: Percentual de Pontos entregados em relação ao total de pontos planejados pontos planejados.
  * Indicador: ![(Pontos entregues na Sprint / Pontos planejados na Sprint) × 100](https://latex.codecogs.com/png.latex?\left(%20\frac{\text{Pontos%20entregues%20na%20Sprint}}{\text{Pontos%20planejados%20na%20Sprint}}%20\right)%20\times%20100)
  * Importância: Ajuda a compreender o quão avançados ou atrasados o desenvolvimento se encontra em relação a sprint.
  * Automatização: Possui, Através do Python.

3. **Taxa de Detecção Precoce de Bugs**
  * Descrição: Percentual de bugs detectados nas fases de testes unitários, antes da fase de integração.
  * Indicador: ![(Bugs detectados em testes unitários / Total de bugs detectados) × 100](https://latex.codecogs.com/png.latex?\left(%20\frac{\text{Bugs%20detectados%20em%20testes%20unitario}}{\text{Total%20de%20bugs%20detectados}}%20\right)%20\times%20100)
  * Importância: Indica a qualidade dos testes unitários e reduz retrabalhos e custos com correções.
  * Automatização: Não possui, feita de modo manual.

3. **Taxa de Passagem de Testes de Integração**
  * Descrição: Percentual de testes de integração bem-sucedidos dentro do ciclo atual.
  * Indicador: _`(Número de testes de integração bem-sucedidos / Total de testes de integração) * 100`_
  * Importância: Indica a qualidade e a confiabilidade dos testes de integração do sistema.
  * Automatização: Não possui, feita de modo manual.

### Métricas do Objetivo da Equipe
1. **Participação equilibrada no projeto**:
  * Descrição: Mede a equidade da participação de cada membro da equipe.
  * Indicador: ![1 - ( ∑_{i=1}^{TotalMembros} ∑_{j=1}^{TotalMembros} |PontosMembro_i - PontosMembro_j| ) / ( 2 * TotalMembros² × ( ∑_{i=1}^{TotalMembros} X_i / TotalMembros ) ) × 100](https://latex.codecogs.com/png.latex?%5Cleft(1%20-%20%5Cfrac%7B%5Csum_%7Bi%3D1%7D%5E{TotalMembros}%5Csum_%7Bj%3D1%7D%5E{TotalMembros}%20%7CPontosMembro_i%20-%20PontosMembro_j%7C%7D%7B2TotalMembros%5E2%5Cleft(%5Cfrac%7B%5Csum_%7Bi%3D1%7D%5E{TotalMembros}%20X_i%7D%7BTotalMembros%7D%5Cright)%7D%5Cright)%20%5Ctimes%20100)
  * Importância: Garante que todos contribuíram de maneira justa para o progresso do projeto.
  * Automatização: Possui, Através do Python.

2. **Eficiência do Fluxo**
  * Descrição: Percentual de tempo ativo de trabalho em relação ao tempo total da sprint.
  * Indicador: ![∑_{i=1}^Total de Trabalhos (Tempo de Trabalho Ativo_i / Número de Dias da Sprint × Meta Diária) × 100](https://latex.codecogs.com/png.latex?%5Cfrac%7B%5Csum_%7Bi%3D1%7D%5E{\text{Total%20de%20Trabalhos}}%20{\text{Tempo%20de%20Trabalho%20Ativo}}_i%7D%7B{\text{Total%20de%20Dias}}%2B{\text{Meta%20diaria}}%7D%20)
  * Importância: Ajuda a medir a produtividade e eliminar tempos ociosos.
  * Automatização: Possui, Através do Python.

### Métricas de Conformidade
1. **Cumprimento de Prazos**
  * Descrição: Percentual de tarefas ou funcionalidades concluídas dentro do prazo estabelecido na sprint.
  * Indicador: _`(Tarefas ou funcionalidades dentro do prazo / Total de tarefas ou funcionalidades da sprint) * 100`_
  * Importância: Reflete a conformidade da equipe na entrega de funcionalidades.
  * Automatização: Não possui, feita de modo manual.

2. **Conformidade com Padrões**
  * Descrição: Percentual de código e processos que atendem aos padrões definidos.
  * Indicador: _`(Código dentro do padrão / Total de códigos) * 100`_
  * Importância: Reflete a conformidade da equipe com os padrões estabelecidos.
  * Automatização: Não possui, feita de modo manual.

### Métricas dos repositórios:
1. **Duplicação de Código**
  * Descrição: Percentual de código duplicado no projeto.
  * Indicador: (Linhas de código duplicadas / Total de linhas de código) * 100
  * Importância: Reflete a necessidade de refatoração e remoção de código redundante, o que melhora a manutenção do projeto.
  * Automatização: Possui, Através do SonarCloud.

2. **Erros e Vulnerabilidades**
  * Descrição: Número de erros, vulnerabilidades e "code smells" no código.
  * Indicador: Contagem de erros e vulnerabilidades identificados pelo SonarCloud
  * Importância: Ajuda a detectar falhas de segurança e erros de programação que podem afetar o desempenho e a segurança do back-end.
  * Automatização: Possui, Através do SonarCloud.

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

> Para mais detalhes, consulte a página sobre [CI](https://github.com/equipe-javali/API_4/wiki/DevOps-‐-Continuos-Integration-(CI)).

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

> Para mais detalhes, consulte a página sobre [Documentação](https://github.com/equipe-javali/API_4/wiki/DevOps-‐-Documentação).