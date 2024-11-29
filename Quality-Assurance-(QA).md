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
  * Indicador: ![(Requisitos atendidos / Requisitos prometidos) × 100](https://latex.codecogs.com/png.latex?\frac{\text{Requisitos%20atendidos}}{\text{Requisitos%20prometidos}}\times100)
  * Importância: Avalia a capacidade da equipe de entregar os requisitos prometidos no prazo
  * Automatização: Não possui, feita de modo manual.

2. **Quantidade média de erros por requisições**
  * Descrição: Percentual de requisições sem erros durante a sprint.
  * Indicador: ![(Requisições sem erros / Total de requisições) × 100](https://latex.codecogs.com/png.latex?\frac{\text{Requisicoes%20sem%20erros}}{\text{Total%20de%20requisicoes}}\times100)
  * Importância: Ajuda a identificar a qualidade das entregas realizadas.
  * Automatização: Não possui, feita de modo manual.

### Métricas para Atendimento do Requisito
1. **Progresso na Entrega Total**
  * Descrição: Quantidade de Pontos entregues na sprint menos a média de pontos das sprints.
  * Indicador: ![Pontos entregues na Sprint - ( ∑_{i=1}^(Pontos das Sprints) Pontos da Sprint_i / Total de Sprints](https://latex.codecogs.com/png.latex?{\text{Pontos%20entregues%20na%20Sprint}}-\frac%7B\sum_%7Bi%3D1%7D%5E{\text{Pontos%20das%20Sprints}}{\text{Pontos%20da%20Sprint}}_i%7D%7B{\text{Total%20de%20Sprints}})
  * Importância: Ajuda a compreender o quão avançados ou atrasados cada sprint se encontra ou se encontrou em relação a entrega total.
  * Automatização: Possui, Através do Python.

2. **Progresso na Entregas da Sprint**
  * Descrição: Percentual de Pontos entregados em relação ao total de pontos planejados.
  * Indicador: ![(Pontos entregues na Sprint / Pontos planejados na Sprint) × 100](https://latex.codecogs.com/png.latex?\frac{\text{Pontos%20entregues%20na%20Sprint}}{\text{Pontos%20planejados%20na%20Sprint}}\times100)
  * Importância: Ajuda a compreender o quão avançados ou atrasados o desenvolvimento se encontra em relação a sprint.
  * Automatização: Possui, Através do Python.

3. **Taxa de Detecção Precoce de Bugs**
  * Descrição: Percentual de bugs detectados nas fases de testes unitários, antes da fase de integração.
  * Indicador: ![(Bugs detectados em testes unitários / Total de bugs detectados) × 100](https://latex.codecogs.com/png.latex?\frac{\text{Bugs%20detectados%20em%20testes%20unitario}}{\text{Total%20de%20bugs%20detectados}}\times100)
  * Importância: Indica a qualidade dos testes unitários e reduz retrabalhos e custos com correções.
  * Automatização: Não possui, feita de modo manual.

4. **Taxa de Passagem de Testes de Integração**
  * Descrição: Percentual de testes de integração bem-sucedidos dentro do ciclo atual.
  * Indicador: ![(Testes de integração bem-sucedidos / Total de testes de integração) × 100](https://latex.codecogs.com/png.latex?\frac{\text{Testes%20de%20integracao%20bem-sucedidos}}{\text{Total%20de%20testes%20de%20integracao}}\times100)
  * Importância: Indica a qualidade e a confiabilidade dos testes de integração do sistema.
  * Automatização: Não possui, feita de modo manual.

### Métricas do Objetivo da Equipe
1. **Participação equilibrada no projeto**:
  * Descrição: Mede a equidade da participação de cada membro da equipe.
  * Indicador: ![1 - ( ∑_{i=1}^TotalMembros ∑_{j=1}^{\text{Total%20de%20membros}} |{\text{Pontos%20do%20membro}}_i - {\text{Pontos%20do%20membro}}_j| ) / ( 2 * TotalMembros² × ( ∑_{i=1}^{\text{Total%20de%20membros}} X_i / TotalMembros ) ) × 100](https://latex.codecogs.com/png.latex?\left(1-\frac%7B\sum_%7Bi%3D1%7D%5E{\text{Pontos%20de%20membros}}\sum_%7Bj%3D1%7D%5E{\text{Pontos%20de%20membros}}|{\text{Pontos%20do%20membro}}_i-{\text{Pontos%20do%20membro}}_j|%7D%7B2\times\left({\text{Total%20de%20membros}}\right)%5E2\times\left(\frac%7B\sum_%7Bi%3D1%7D%5E{\text{Pontos%20de%20membros}}{\text{Pontos%20do%20membro}}_i%7D%7B{\text{Total%20de%20membros}}%7D\right)%7D\right)\times100)
  * Importância: Garante que todos contribuíram de maneira justa para o progresso do projeto.
  * Automatização: Possui, Através do Python.

2. **Eficiência do Fluxo**
  * Descrição: Percentual de tempo ativo de trabalho em relação ao tempo total da sprint.
  * Indicador: ![∑_{i=1}^Total de Trabalhos (Tempo de Trabalho Ativo_i / Número de Dias da Sprint × Meta Diária) × 100](https://latex.codecogs.com/png.latex?\frac%7B\sum_%7Bi%3D1%7D%5E{\text{Tempos%20trabalhados}}%20{\text{Tempo%20trabalhado}}_i%7D%7B{\text{Total%20de%20dias}}+{\text{Meta%20diaria}}%7D\times100)
  * Importância: Ajuda a medir a produtividade e eliminar tempos ociosos.
  * Automatização: Possui, Através do Python.

### Métricas de Conformidade
1. **Cumprimento de Prazos**
  * Descrição: Percentual de tarefas ou funcionalidades concluídas dentro do prazo estabelecido na sprint.
  * Indicador: ![(Tarefas e funcionalidades dentro do prazo / Total de tarefas e funcionalidades da sprint) × 100](https://latex.codecogs.com/png.latex?\frac{\text{Tarefas%20e%20funcionalidades%20dentro%20do%20prazo}}{\text{Total%20de%20tarefas%20e%20funcionalidades}}\times100)
  * Importância: Reflete a conformidade da equipe na entrega de funcionalidades.
  * Automatização: Não possui, feita de modo manual.

2. **Conformidade com Padrões**
  * Descrição: Percentual de código e processos que atendem aos padrões definidos.
  * Indicador: ![(Código dentro do padrão / Total de Códigos) × 100](https://latex.codecogs.com/png.latex?\frac{\text{Codigo%20dentro%20do%20padrao}}{\text{Total%20de%20Codigos}}\times100)
  * Importância: Reflete a conformidade da equipe com os padrões estabelecidos.
  * Automatização: Não possui, feita de modo manual.

### Métricas do Código:
1. **Duplicação de Código**
  * Descrição: Percentual de código duplicado no projeto.
  * Indicador: ![(Linhas dentro do padrão / Total de Códigos) × 100](https://latex.codecogs.com/png.latex?%20\frac{\text{Linhas%20de%20codigo%20duplicadas}}{\text{Total%20de%20codigo}}%20%20\times100)
  * Importância: Reflete a necessidade de refatoração e remoção de código redundante, o que melhora a manutenção do projeto.
  * Automatização: Possui, Através do SonarCloud.

2. **Erros e Vulnerabilidades**
  * Descrição: Número de erros, vulnerabilidades e "code smells" no código.
  * Indicador: ![(Erros + Vulnerabilidades + Code smells](https://latex.codecogs.com/png.latex?{\text{Erros}}+{\text{Vulnerabilidades}}+{\text{Code%20smells}})
  * Contagem de erros e vulnerabilidades identificados pelo SonarCloud
  * Importância: Ajuda a detectar falhas de segurança e erros de programação que podem afetar o desempenho e a segurança do código.
  * Automatização: Possui, Através do SonarCloud.