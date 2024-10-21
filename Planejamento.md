<h3 align="center">Índice</h3>
<p align='center'>
    <a href="#projeto">Projeto</a> | 
    <a href="#scrum">Scrum</a> |
    <a href="#devops">DevOps</a> 
</p>

***

# Projeto <span id="projeto">
Desenvolver um sistema onde os dados coletados pelos sensores de direção e velocidade do vento, índice pluviométrico, umidade, temperatura e pressão devem ser recepcionados, tratados e exibidos em um portal capaz de disponibilizar relatórios, dashboards e demonstrar os conceitos matemáticos envolvidos nos cálculos dos parâmetros, bem como relacionar a importância do monitoramento ambiental como ferramenta para evitar desastres naturais através da geração de alertas.

Para o desenvolvimento do projeto, **Sistema de Coleta de Dados de Estações Meteorológicas** foi abordado o método SCRUM em conjunto com a cultura DevOps. Com esta abordagem é previsto uma facilidade na gestão ágil do projeto, mas também promovendo uma colaboração contínua entre os integrantes da equipe, permitindo uma resposta rápida às mudanças e uma entrega de valor mais eficiente.

# Scrum <span id="scrum">
SCRUM é uma metodologia ágil de gerenciamento de projetos que enfatiza a colaboração, a flexibilidade e a entrega incremental de produtos. Baseia-se em ciclos de trabalho chamados "sprints", que sua duração pode variar de acordo com a necessidade de cada projeto. O objetivo do SCRUM é promover uma comunicação eficaz e facilitar a adaptação às mudanças, resultando em um produto final que atenda melhor às necessidades dos usuários.

## DoR
* Especificações técnicas dos sensores (direção e velocidade do vento, índice pluviométrico, umidade, temperatura e pressão) estão claras e disponíveis.
* Acesso aos sensores físicos e ambiente de testes configurado.
* Requisitos funcionais e não funcionais (relatórios, dashboards, alertas) documentados e aprovados pelos stakeholders.
* Metodologia de cálculo dos parâmetros (ex. velocidade média do vento, índice pluviométrico acumulado) definida.
* Diretrizes de UX e layout para o portal finalizados.
* Critérios de aceitação para os relatórios e dashboards estabelecidos.
* Plano de testes disponível para validação de dados e funcionalidades.
* Ferramentas de monitoramento ambiental e alertas definidas com base em padrões de prevenção de desastres.
* Definição das integrações com APIs de alertas e segurança de dados concluída.


## DoD
* Recepção de dados de todos os sensores implementada e funcional.
* Tratamento de dados (cálculos, conversões) funcionando de forma correta e eficiente.
* Dashboards implementados com visualização clara e intuitiva dos parâmetros meteorológicos.
* Relatórios gerados automaticamente com dados meteorológicos precisos e exportáveis.
* Demonstração dos cálculos matemáticos (ex.: médias, desvios, índices acumulados) clara e interativa no portal.
* Alertas configurados e disparados com base em parâmetros de risco previamente definidos.
* Portal acessível via web, com usabilidade testada e aprovada por usuários finais.
* Testes de desempenho concluídos, garantindo que o sistema funcione de forma estável sob diferentes condições de carga de dados.
* Documentação completa do sistema, incluindo integração com APIs e explicações dos conceitos matemáticos.
* Sistema testado em condições reais com dados de sensores funcionando de forma contínua, e todos os bugs críticos corrigidos.

## Backlog
Backlog é uma lista priorizada de tarefas, requisitos e funcionalidades que precisam ser desenvolvidos para o projeto. Existem dois principais tipos de backlog:
* **Product Backlog**: Contém todos os itens necessários para o produto, incluindo novas funcionalidades, correções de bugs e melhorias. É gerenciado pelo Product Owner, que prioriza os itens com base no valor para o negócio e nas necessidades dos stakeholders.
* **Sprint Backlog**: Uma seleção de itens do Product Backlog que a equipe se compromete a completar durante uma sprint específica. O Sprint Backlog é gerenciado pela equipe de desenvolvimento e pode ser ajustado ao longo da sprint conforme necessário.

### Requisitos / Épicos
As funcionalidades e objetivos do produto foram traçados pela empresa Tecsus (cliente) em conjunto com a FATEC. Os requisitos podem ser abordados em duas categorias: **Funcionais**, aqueles que definem o que o sistema deve fazer como funcionalidades, comportamentos e operações; **Não Funcionais**, abordam como o sistema deve se comportar, ou seja, desempenho, segurança, usabilidade e manutibilidade do sistema. Já os **épicos** são grandes grupos de trabalho que representam funcionalidades ou objetivos de alto nível dentro do Product Backlog, por este motivo é comumente apontado o requisito diretamente a um épico, no qual incrementa-o com uma dor do cliente. Por ser tópicos complexos e muito amplos são repartidos futuramente em **histórias de usuário** 

Esta é a listagem e categorização de épicos que serão abordados no planejamento deste produto (RF: Requisito Funcional, RFN: Requisito não funcional):
![epicos](https://github.com/user-attachments/assets/d3d90802-5ea8-454c-b790-8691828676c8)

### Product Backlog
Referenciando os épicos abordados anteriormente foi estruturado um Product Backlog em que distribui por 4 sprints as **histórias de usuário** correspondentes, alinhadas com o cliente para garantir uma entrega de valor ao final de cada ciclo.

![backlog1](https://github.com/user-attachments/assets/23125dfa-1250-4ead-bb91-a8d830c85c86)
![backlog2](https://github.com/user-attachments/assets/32755e31-64e9-4329-92eb-2ef0fbdb5a81)

Dentro de cada **história de usuário** é definido uma DoD (Definition of Done). Como mostrado em cada **Sprint Backlog** especulada:
1. Sprint
![sprint1](https://github.com/user-attachments/assets/4d6b9a50-b718-4436-947d-5a7620d87674)

2. Sprint
![sprint2](https://github.com/user-attachments/assets/6ff38e1f-5666-42e4-9cf2-bade87f7a4e6)

3. Sprint
![sprint 3](https://github.com/user-attachments/assets/2e48b548-a453-4895-a39d-6dcaba82521e)

4. Sprint
![sprint 4](https://github.com/user-attachments/assets/9051ca6f-f2c4-42d8-a2ec-acb7a67c5e6a)



Para visualizar um relatório mais específico para cada Sprint com seus objetivo, DoD (Definition of Done) e DoR (Definition of Done) e MVP (Minimum Viable Product), segue tabela:
| Sprint |  Entrega   |            Status           | Relatório |
|:------:|:----------:|:---------------------------:|:---------:|
| 01     | 29/09/2024 | ✔️ Finalizada | [Clique aqui](https://github.com/equipe-javali/API_4/tree/sprint1) |
| 02     | 20/10/2024 | :construction: Em Andamento | [Clique aqui](https://github.com/equipe-javali/API_4/tree/sprint2) |
| 03     | 10/11/2024 | Não iniciada | [Clique aqui](https://github.com/equipe-javali/API_4/tree/sprint3) |
| 04     | 01/12/2024 | Não iniciada | [Clique aqui](https://github.com/equipe-javali/API_4/tree/sprint4) |


# DevOps <span id="devops">
DevOps é uma prática que integra o desenvolvimento de software (Dev) e as operações de TI (Ops) para melhorar a colaboração e a eficiência no ciclo de vida do software. O foco é promover uma cultura de comunicação contínua, automação de processos e integração constante, permitindo entregas mais rápidas e de maior qualidade. Ao alinhar equipes de desenvolvimento e operações, o DevOps busca aumentar a agilidade, reduzir erros e acelerar a inovação, garantindo que os produtos atendam às necessidades dos usuários de forma eficaz.

Para este projeto, abordamos apenas algumas vertentes desta cultura. Como os seguintes tópicos:
* **Requisitos**: Para um melhor rastreamento dos requisitos apontados pelo cliente, com o processo de DevOps de requisitos é possível rastrear desde o código até o ponto e a dor apontada anteriormente pelo cliente
* **Documentação**: Abordando os conceitos de Gestão de conhecimento, as documentações necessárias para o desenvolvimento do sistema são classificadas e agrupadas para uma facilidade de acesso do time de desenvolvimento, tornando o desenvolvimento mais ágil e preciso
* **CI (Continuous Integration)**: 
* **Deploy automático**: 
* **Qualidade**: 
* **Testes**: 

Para maiores detalhes de cada tópico visite os relatórios estruturados:
| Vertente | Relatório |
|:--------:|:---------:|
| Requisitos         | [Clique aqui](https://github.com/equipe-javali/API_4/wiki) |
| Documentação       | [Clique aqui](https://github.com/equipe-javali/API_4/wiki) |
| CI                 | [Clique aqui](https://github.com/equipe-javali/API_4/wiki) |
| Deploy Automático  | [Clique aqui](https://github.com/equipe-javali/API_4/wiki) |
| Qualidade | [Clique aqui](https://github.com/equipe-javali/API_4/wiki/DevOps-%E2%80%90-Testes) |
| Testes | [Clique aqui](https://github.com/equipe-javali/API_4/wiki/DevOps-%E2%80%90-Testes) |

