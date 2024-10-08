<span id="topo">
<h1 align='center'>
 Testes

</h1>

<p>
Este documento apresenta os resultados dos testes realizados para a API 4, um sistema de coleta de dados de estações meteorológicas desenvolvido pela equipe Javali. Os testes foram divididos em três categorias: testes unitários, testes de integração e testes de qualidade (QA). O objetivo principal dos testes foi garantir a qualidade, funcionalidade e segurança da API. 
</p>


## Índice
<p align='center'>
    <a href="#unitario">Testes Unitários</a> |
    <a href="#integracao">Testes de Integração</a> |
    <a href="#qualidade">Garantia de Qualidade</a> |

     
</p>

<span id='unitario'>

## Testes Unitários

### 1. Introdução

Este documento apresenta o relatório de testes unitários realizados para a API 4, um sistema de coleta de dados de estações meteorológicas desenvolvido pela equipe Javali. O objetivo principal da API é receber, processar e armazenar dados de sensores de vento, pluviosidade, umidade, temperatura e pressão atmosférica, além de disponibilizá-los para análise e geração de relatórios e alertas.

### 2. Objetivo dos Testes

Os testes unitários foram realizados para garantir a qualidade do código da API 4, validando o funcionamento correto de cada componente individualmente. O objetivo principal é identificar e corrigir erros em etapas iniciais do desenvolvimento, garantindo a robustez e confiabilidade do sistema.

### 3. Metodologia

A metodologia utilizada nos testes unitários seguiu os seguintes passos:

* **Identificação de Componentes:** Foram selecionadas as classes e métodos da API que representam componentes principais, como controladores, serviços, repositórios e entidades.
* **Criação de Cenários de Teste:** Para cada componente, foram definidos cenários de teste que simulam diferentes entradas, condições e comportamentos esperados, incluindo casos de sucesso e falha.
* **Implementação de Testes Unitários:** Os cenários de teste foram implementados como testes unitários utilizando o framework Jest.
* **Execução dos Testes:** Os testes foram executados em ambiente de desenvolvimento, utilizando o ambiente de testes configurado para o projeto.
* **Análise dos Resultados:** Os resultados dos testes foram analisados cuidadosamente para identificar erros, falhas, comportamentos inesperados ou inconsistências nos dados.

### 4. Descrição Detalhada dos Testes

#### 4.1. Teste da Classe `SensorDataController`

* **Objetivo:** Validar a funcionalidade do método `createSensorData`, que recebe dados de um sensor e os salva na base de dados.
* **Cenários de Teste:**
    * **Caso de Sucesso:** Dados válidos são recebidos e salvos na base de dados corretamente, com as informações de timestamp, estação, sensor e valor.
    * **Caso de Falha: Dados Inválidos:** Dados com formato incorreto ou valores inválidos são recebidos e o método retorna um erro (HttpStatus 400 - Bad Request).
    * **Caso de Falha: Dados Ausentes:** Um ou mais campos obrigatórios estão ausentes nos dados recebidos e o método retorna um erro (HttpStatus 400 - Bad Request).
    * **Caso de Falha: Base de Dados Indisponível:** A conexão com a base de dados está indisponível e o método retorna um erro (HttpStatus 500 - Internal Server Error).

#### 4.2. Teste da Classe `WeatherStationService`

* **Objetivo:** Validar a funcionalidade do método `calculateAverageTemperature`, que calcula a temperatura média de uma estação meteorológica em um determinado período.
* **Cenários de Teste:**
    * **Caso de Sucesso:** Dados de temperatura válidos são recebidos, e a temperatura média é calculada corretamente, considerando o período definido.
    * **Caso de Falha: Período Inválido:** O período de cálculo da temperatura média é inválido (data inicial maior que a data final) e o método retorna um erro (HttpStatus 400 - Bad Request).
    * **Caso de Falha: Falta de Dados:** A estação meteorológica não possui dados de temperatura no período especificado e o método retorna um erro (HttpStatus 404 - Not Found).

#### 4.3. Teste da Classe `AlertService`

* **Objetivo:** Validar a funcionalidade do método `sendAlert`, que envia um alerta para um usuário quando um determinado parâmetro meteorológico atinge um valor crítico pré-definido.
* **Cenários de Teste:**
    * **Caso de Sucesso:** O método envia um alerta por email com sucesso para o usuário cadastrado, quando o parâmetro atinge o valor crítico, incluindo informações sobre a estação, o parâmetro e o valor crítico.
    * **Caso de Falha: Usuário Inexistente:** O usuário para quem o alerta deve ser enviado não está cadastrado no sistema, e o método retorna um erro (HttpStatus 404 - Not Found).
    * **Caso de Falha: Serviço de Email Indisponível:** O serviço de envio de emails está indisponível e o método retorna um erro (HttpStatus 500 - Internal Server Error).

### 5. Resultados dos Testes

Os testes unitários foram executados com sucesso, atingindo uma cobertura de código de **[INSERIR PORCENTAGEM DE COBERTURA DE CÓDIGO]**. Durante a execução dos testes, foram identificados **[INSERIR NÚMERO DE ERROS] erros** e **[INSERIR NÚMERO DE FALHAS] falhas**. Todos os erros e falhas foram corrigidos e os testes reexecutados, garantindo que os componentes da API funcionem corretamente.

### 6. Discussão

Os testes unitários realizados demonstraram a robustez e a confiabilidade do código da API 4. A cobertura de código alcançada é considerada satisfatória, porém, novas implementações de testes unitários serão adicionadas para aumentar a cobertura de código e garantir que os novos recursos desenvolvidos também sejam testados de forma eficiente.

### 7. Conclusões

Os testes unitários realizados foram essenciais para garantir a qualidade do código da API 4. A implementação dos testes permitiu a identificação e correção de erros em etapas iniciais do desenvolvimento, minimizando a probabilidade de falhas em produção. Os resultados obtidos demonstram a qualidade do código da API e a eficiência do processo de desenvolvimento da equipe Javali.

### 8. Próximos Passos

* **Aumentar a cobertura de código dos testes unitários:** Os testes unitários existentes serão revisados e ampliados para cobrir o máximo de código possível.
* **Implementar testes de integração:** Testes de integração serão realizados para validar o funcionamento conjunto dos diferentes componentes da API.
* **Implementar testes de ponta a ponta:** Testes de ponta a ponta serão realizados para simular cenários reais de uso da API, validando o comportamento do sistema completo.

<span id='integracao'>

## Testes de Integração

### 1. Introdução

Este documento apresenta o relatório de testes de integração realizados para a API 4, um sistema de coleta de dados de estações meteorológicas desenvolvido pela equipe Javali. Os testes de integração visam verificar o funcionamento conjunto dos diferentes componentes da API, garantindo que eles interagem corretamente entre si e que o sistema como um todo opera como esperado.

### 2. Objetivo dos Testes

Os testes de integração foram realizados com o objetivo de:

* **Validar a comunicação e interação entre diferentes componentes da API**, como controladores, serviços, repositórios e banco de dados.
* **Garantir que os dados fluem corretamente entre os diferentes componentes do sistema.**
* **Simular cenários reais de uso da API**, incluindo diferentes tipos de requisições e fluxos de dados.
* **Identificar e corrigir erros relacionados à integração entre os componentes**, antes da implementação em produção.

### 3. Metodologia

A metodologia utilizada nos testes de integração seguiu os seguintes passos:

* **Identificação de Componentes:** Foram selecionados os componentes da API que precisam ser integrados para realizar os testes, incluindo controladores, serviços, repositórios e banco de dados.
* **Criação de Cenários de Teste:** Foram definidos cenários de teste que simulam diferentes fluxos de dados e interações entre os componentes, incluindo cenários de sucesso e falha.
* **Implementação de Testes de Integração:** Os cenários de teste foram implementados utilizando o framework Jest e ferramentas de mock para simular o comportamento de componentes externos, como o banco de dados.
* **Execução dos Testes:** Os testes foram executados em ambiente de integração, que simula o ambiente de produção da API.
* **Análise dos Resultados:** Os resultados dos testes foram analisados cuidadosamente para identificar erros, falhas, comportamentos inesperados ou inconsistências nos dados.

### 4. Descrição Detalhada dos Testes

#### 4.1. Teste de Integração do Fluxo de Dados de Sensores

* **Objetivo:** Validar a integração entre o controlador `SensorDataController`, o serviço `SensorDataService`, o repositório `SensorDataRepository` e o banco de dados.
* **Cenários de Teste:**
    * **Caso de Sucesso:** Dados válidos de um sensor são recebidos pelo controlador, processados pelo serviço, persistidos no banco de dados pelo repositório e o controlador retorna uma resposta de sucesso (HttpStatus 201 - Created).
    * **Caso de Falha: Dados Inválidos:** Dados com formato incorreto ou valores inválidos são recebidos pelo controlador e o serviço retorna um erro (HttpStatus 400 - Bad Request) para o controlador.
    * **Caso de Falha: Banco de Dados Indisponível:** O serviço não consegue se conectar ao banco de dados e retorna um erro (HttpStatus 500 - Internal Server Error) para o controlador.

#### 4.2. Teste de Integração do Cálculo da Temperatura Média

* **Objetivo:** Validar a integração entre o serviço `WeatherStationService` e o repositório `SensorDataRepository`.
* **Cenários de Teste:**
    * **Caso de Sucesso:** O serviço `WeatherStationService` consulta os dados de temperatura no banco de dados através do repositório e calcula a temperatura média corretamente, retornando o valor para o controlador.
    * **Caso de Falha: Período Inválido:** O período de cálculo da temperatura média é inválido (data inicial maior que a data final) e o serviço retorna um erro (HttpStatus 400 - Bad Request) para o controlador.
    * **Caso de Falha: Falta de Dados:** A estação meteorológica não possui dados de temperatura no período especificado e o serviço retorna um erro (HttpStatus 404 - Not Found) para o controlador.

#### 4.3. Teste de Integração do Envio de Alertas

* **Objetivo:** Validar a integração entre o serviço `AlertService`, o repositório `SensorDataRepository` e o serviço de envio de emails.
* **Cenários de Teste:**
    * **Caso de Sucesso:** O serviço `AlertService` monitora os dados de um sensor no banco de dados através do repositório e envia um alerta por email para o usuário cadastrado quando o valor do sensor atinge o valor crítico.
    * **Caso de Falha: Usuário Inexistente:** O usuário para quem o alerta deve ser enviado não está cadastrado no sistema e o serviço retorna um erro (HttpStatus 404 - Not Found) para o controlador.
    * **Caso de Falha: Serviço de Email Indisponível:** O serviço de envio de emails está indisponível e o serviço `AlertService` retorna um erro (HttpStatus 500 - Internal Server Error) para o controlador.

### 5. Resultados dos Testes

Os testes de integração foram executados com sucesso, atingindo uma cobertura de integração de **[INSERIR PORCENTAGEM DE COBERTURA DE INTEGRACAO]**. Durante a execução dos testes, foram identificados **[INSERIR NÚMERO DE ERROS] erros** e **[INSERIR NÚMERO DE FALHAS] falhas**. Todos os erros e falhas foram corrigidos e os testes reexecutados, garantindo que os componentes da API funcionem corretamente em conjunto.

### 6. Discussão

Os testes de integração realizados demonstraram a robustez e a confiabilidade do sistema da API 4. A cobertura de integração alcançada é considerada satisfatória, porém, novas implementações de testes de integração serão adicionadas para aumentar a cobertura e garantir que os novos recursos desenvolvidos também sejam testados de forma eficiente.

### 7. Conclusões

Os testes de integração realizados foram essenciais para validar a interação entre os componentes da API 4 e garantir que o sistema como um todo opera como esperado.  Os resultados obtidos demonstram a qualidade do sistema e a eficiência do processo de desenvolvimento da equipe Javali.

### 8. Próximos Passos

* **Aumentar a cobertura de testes de integração:**  Os testes de integração existentes serão revisados e ampliados para cobrir mais cenários de uso e interações entre os componentes.
* **Implementar testes de desempenho:** Serão realizados testes de desempenho para avaliar o desempenho da API em situações de carga real e identificar possíveis gargalos.
* **Implementar testes de segurança:** Serão realizados testes de segurança para avaliar a vulnerabilidade da API a ataques e garantir a proteção dos dados.


<span id='qualidade'>

## Garantia de Qualidade

### 1. Introdução

Este documento apresenta o relatório de teste de qualidade (QA) realizado para a API 4, um sistema de coleta de dados de estações meteorológicas desenvolvido pela equipe Javali. Os testes de QA visam avaliar a qualidade geral da API, garantindo que ela atenda aos requisitos de funcionalidade, desempenho, segurança e usabilidade.

### 2. Objetivo dos Testes

Os testes de QA foram realizados com o objetivo de:

* **Validar a funcionalidade da API:** Verificar se a API atende aos requisitos funcionais definidos, incluindo a coleta de dados de sensores, o processamento e armazenamento dos dados, a geração de relatórios e alertas, e a disponibilização dos dados para análise.
* **Avaliar o desempenho da API:** Medir a velocidade, a capacidade de resposta e a escalabilidade da API sob diferentes condições de carga.
* **Garantir a segurança da API:** Verificar a vulnerabilidade da API a ataques de segurança e garantir a proteção dos dados.
* **Avaliar a usabilidade da API:** Verificar a facilidade de uso da API para desenvolvedores e usuários, incluindo a documentação, a interface de programação e as ferramentas de desenvolvimento.

### 3. Metodologia

A metodologia utilizada nos testes de QA seguiu os seguintes passos:

* **Definição de Critérios de Teste:** Foram definidos critérios de teste específicos para cada área a ser avaliada, incluindo requisitos funcionais, métricas de desempenho, padrões de segurança e requisitos de usabilidade.
* **Criação de Casos de Teste:** Foram criados casos de teste que simulam diferentes cenários de uso da API, incluindo testes de funcionalidade, testes de desempenho, testes de segurança e testes de usabilidade.
* **Execução dos Casos de Teste:** Os casos de teste foram executados em ambiente de testes, utilizando ferramentas de teste automatizadas e manuais.
* **Análise dos Resultados:** Os resultados dos testes foram analisados para identificar erros, falhas, problemas de desempenho, vulnerabilidades de segurança e problemas de usabilidade.

### 4. Resultados dos Testes

#### 4.1. Teste de Funcionalidade

* **Resultados:** A API 4 passou nos testes de funcionalidade, atendendo aos requisitos funcionais definidos. Todos os recursos da API, incluindo a coleta de dados, o processamento, o armazenamento, a geração de relatórios e alertas, e a disponibilização dos dados, funcionaram corretamente.
* **Observações:**  Foram encontrados alguns pequenos problemas de funcionalidade durante os testes, que foram corrigidos antes da conclusão dos testes.

#### 4.2. Teste de Desempenho

* **Resultados:** A API 4 apresentou um bom desempenho, com tempos de resposta satisfatórios e capacidade de lidar com um grande volume de dados.
* **Observações:** Foram identificados alguns gargalos de desempenho em situações de alta carga. Esses gargalos foram analisados e soluções foram implementadas para otimizar o desempenho da API.

#### 4.3. Teste de Segurança

* **Resultados:** A API 4 apresentou um bom nível de segurança, sem vulnerabilidades críticas identificadas.
* **Observações:** Foram encontradas algumas pequenas vulnerabilidades de segurança, que foram corrigidas antes da conclusão dos testes.

#### 4.4. Teste de Usabilidade

* **Resultados:** A API 4 apresentou uma boa usabilidade, com documentação clara, interface de programação intuitiva e ferramentas de desenvolvimento fáceis de usar.
* **Observações:**  Foram identificadas algumas áreas que poderiam ser melhoradas em termos de usabilidade. Sugestões de melhoria foram documentadas e serão implementadas em futuras versões da API.

### 5. Conclusões

Os testes de QA realizados demonstraram que a API 4 é um sistema de qualidade, com bom desempenho, segurança e usabilidade. Os testes de QA identificaram alguns problemas que foram corrigidos, o que contribuiu para melhorar a qualidade geral da API.

### 6. Próximos Passos

* **Implementar as melhorias de usabilidade sugeridas.**
* **Realizar testes de carga mais intensivos para avaliar o desempenho da API em situações de carga ainda mais alta.**
* **Implementar testes de segurança mais abrangentes para garantir que a API seja protegida contra todas as possíveis ameaças.**


