# Conceito

QA (Quality Assurance) é um conjunto de atividades e processos sistemáticos implementados em um projeto de software para garantir que os produtos atendam aos requisitos especificados e sejam livres de defeitos. O QA abrange todo o ciclo de desenvolvimento, desde a concepção até a entrega e manutenção.

Os processos de garantia de qualidade incluem atividades técnicas, como testes automatizados e revisão de código, e tarefas gerenciais, como planejamento e monitoramento. O objetivo é assegurar que o software seja desenvolvido conforme os requisitos estabelecidos e atenda às expectativas dos usuários.

<details>
<summary>Objetivos do QA</summary>

- **Prevenção de Defeitos**: Identificar e corrigir problemas e falhas no início do ciclo de desenvolvimento para evitar defeitos futuros.
- **Melhoria Contínua**: Implementar práticas e processos que promovam a melhoria contínua da qualidade do software e dos processos de desenvolvimento.
- **Conformidade com Requisitos**: Garantir que o software desenvolvido atenda aos requisitos funcionais e não funcionais especificados pelos stakeholders.
- **Satisfação do Cliente**: Assegurar que o produto final atenda ou exceda as expectativas do cliente, proporcionando uma experiência de usuário positiva.
- **Redução de Custos**: Detectar e corrigir problemas o mais cedo possível para reduzir os custos associados a retrabalho, manutenção e suporte pós-lançamento.
- **Eficiência e Produtividade**: Otimizar processos de desenvolvimento para aumentar a eficiência e produtividade da equipe, reduzindo o tempo de entrega e melhorando a qualidade do produto final.

</details>

<details>
<summary>Importância do QA no DevOps</summary>

- **Integração**: DevOps é uma cultura que combina desenvolvimento (Dev) e operações (Ops) para melhorar a colaboração e produtividade. QA no DevOps é integrado ao longo de todo o ciclo de vida do desenvolvimento de software, desde o planejamento até a entrega e manutenção.
- **Benefícios**:
  * Detecção precoce de defeitos.
  * Redução do tempo de entrega.
  * Melhoria contínua através de feedback rápido.
- **Principais Práticas**:
  * **Testes Automatizados**: Execução automática de testes de unidade, integração e end-to-end.
  * **CI/CD (Continuous Integration/Continuous Deployment)**: Integração contínua de código e entrega contínua de software.
  * **Monitoramento e Feedback Contínuo**: Uso de ferramentas para monitorar a performance e qualidade do software em produção.
<!-- - **Ferramentas Comuns**:
  * **Jenkins**: Para CI/CD.
  * **Selenium**: Para automação de testes de interface.
  * **JUnit**: Para testes de unidade.
  * **SonarQube**: Para análise de código estático.
  * **New Relic**: Para monitoramento de performance. -->

</details>

# Plano de Garantia de Qualidade do Software

Segue abaixo a descrição detalhada da implementação da Garantia da Qualidade de Software.

1. ** Estratégia de Branches (Rastreabilidade) **

**Importância:** Uma estratégia de branches bem definida no controle de versão (como Git) é crucial para a rastreabilidade e organização do desenvolvimento. Ela permite que diferentes funcionalidades, correções de bugs e experimentos sejam trabalhados em paralelo sem interferir diretamente no código principal.

**Impacto na Qualidade:**

- **Isolamento de Funcionalidades:** Facilita o desenvolvimento isolado de novas funcionalidades, reduzindo o risco de introdução de bugs no código estável.
- **Histórico de Mudanças:** Mantém um registro claro e organizado das mudanças feitas no código, o que é vital para auditorias e para entender a evolução do software.
- **Facilidade de Reversão:** Torna mais simples reverter mudanças problemáticas, minimizando o impacto de erros no código principal.

Para saber mais detalhadamente sobre Estratégia de Branches (Rastreabilidade), acesse: [Rastreabilidade de Requisitos](https://github.com/equipe-javali/API_4/wiki/Rastreabilidade-de-Requisitos)

