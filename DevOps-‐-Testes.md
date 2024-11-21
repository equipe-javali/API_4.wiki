# Testes

Este documento descreve a aplicação dos testes, com o objetivo de assegurar que a aplicação seja confiável, segura e de alta qualidade.
Os testes foram divididos em duas categorias principais: **testes unitários** e **testes de integração**.  

## Índice
<p align='center'>
    <a href="#unitario">Testes Unitários</a> |
    <a href="#integracao">Testes de Integração</a>
</p>

<span id='unitario'></span>



## Testes Unitários

**1. Introdução**

Este documento detalha a estratégia de testes unitários, com foco em identificar e corrigir erros existentes para garantir a qualidade do código e a estabilidade da aplicação. 
Os testes unitários são responsáveis por testar a menor unidade do nosso software de maneira isolada. Nesse caso, consideraremos as funções como menor unidade.  
Esses testes validam o comportamento esperado de uma função: dada uma determinada execução espera-se uma saída.

**2. Ferramentas e Tecnologias**

Utilizamos as seguintes ferramentas e tecnologias:

* **Linguagens de Programação:** React (Front-end), Node.js (Back-end)
* **Frameworks de Teste:** Jest
* **Gerenciador de Pacotes:** npm
* **Sistema de Controle de Versão:** Git
* **Plataforma de CI:** GitHub Actions 
* **Banco de Dados:** PostgreSQL

**3. Estratégia de Testes Corretivos**

Optamos por adotar testes corretivos em vez de uma abordagem TDD (Test-Driven Development) devido às características do projeto e às seguintes razões:  

* **Cenário de Projeto:** O sistema já possui uma base de código consolidada e a prioridade é identificar e corrigir problemas em funcionalidades existentes.  
* **Foco na Qualidade do Código Atual:** Os testes corretivos nos permitem assegurar que o código existente funcione conforme esperado antes de implementar novas funcionalidades.  
* **Agilidade na Correção de Erros:** Em projetos com prazos curtos, os testes corretivos permitem um ciclo rápido de identificação e solução de problemas, o que é essencial para entregar resultados de alta qualidade em menor tempo.  

Embora o TDD seja útil para novos projetos ou funcionalidades, a abordagem corretiva é mais eficaz no contexto atual para priorizar a estabilidade da aplicação. 

**3.1. Identificação de Erros**

Nosso objetivo principal é identificar erros existentes no código para garantir a qualidade da aplicação. Para isso, seguimos estes passos:

* **Análise de Logs:** Monitoramos os logs do sistema para identificar erros ou comportamentos inesperados.
* **Monitoramento de Erros:** Implementamos mecanismos para capturar e registrar erros que ocorrem durante a execução da aplicação.
* **Feedback da Equipe:** Incentivamos a equipe de desenvolvimento a relatar quaisquer problemas ou erros que encontrem durante o desenvolvimento.

**3.2. Testes Unitários**

Utilizamos testes unitários para verificar o comportamento individual de cada componente da aplicação:

* **Criação de Testes:** Os testes unitários serão criados pelo desenvolvedor responsável por cada função importante, visando verificar se o código está funcionando como esperado.
Os testes deverão ser independentes uns dos outros, evitando que a falha em um teste afete outros testes. O nome deverá seguir o padrão: **_nomedafuncaotestada.test.tsx_**.  
Cada teste deve ser focado em uma única funcionalidade, o que facilita o entendimento e a manutenção. Ademais, é importante manter os testes atualizados, refletindo as mudanças no código-fonte. Sempre que houver alterações no código, os testes unitários devem ser revisados e atualizados, assegurando que continuem testando adequadamente a funcionalidade desejada.  
Deverão conter mensagens sugestivas, apresentando o que era esperado e qual o retorno que está acontecendo, por exemplo: “Esperava-se 4, mas o retorno é 20”
* **Armazenamento dos teste:** Os testes serão armazenados na pasta **_tests_** dentro da raiz do projeto.
* **Execução de Testes:**  Os testes unitários serão executados pelo desenvolvedor responsável pela criação da função.  
Os testes realizados após qualquer alteração significativa no código serão apenas aqueles que envolvem a parte em desenvolvimento, usando o comando "**_npm test nomedafuncaotestada.test.tsx_**"  
Os testes completos serão executados de forma automatizada, após o _pull request_,  conforme nosso plano de integração contínua.  
* **Análise dos Resultados:**  Os resultados serão analisados para identificar erros e realizar as correções necessárias.
* **Ao encontrar os erros, o desenvolvedor deverá seguir os passos abaixo:**  
    1. Executar novamente o teste que falhou para analisar e documentar as condições em que o erro ocorre (entradas, estados dos componentes e mensagens de erro);
    2. Analisar as causas do erro, a partir de logs e mensagens de erro para entender o contexto.    
    3. Verificar se o erro está relacionado a um bug no código, na lógica ou em problemas de configuração do ambiente de teste.    
    4. Corrigir o erro: 
        1. **Erros de Lógica:** Nesse caso o desenvolvedor deverá fazer a correção da lógica.   
        2. **Erros de Configuração:** Problemas na configuração do ambiente de teste deverão ser relatados à equipe responsável para a devida correção.  
    5. Após a correção deve-se executar o teste novamente, até que não apresente erro algum.

**4. Implementação**

**4.1. Ambiente de Teste**

Para garantir testes confiáveis e independentes, criamos um ambiente de teste separado:

* **Configuração do Ambiente de Teste:** Criamos um ambiente de teste separado, numa _branch_ nomeada **_"Devops-Testes"_** com uma configuração próxima à do ambiente de produção.
* **Dados de Teste:** Desenvolvemos dados específicos para testes unitários, de modo que os testes não interfiram na produção.

**4.2. Implementação dos Testes**

**Teste Unitário para Visualização de Alertas**

Este exemplo demonstra um teste unitário para o componente AlertView, que é responsável por exibir os alertas gerados no nosso sistema de coleta de dados de estações meteorológicas. O teste verifica dois cenários principais:  

1. Renderização correta dos dados:  
   - Mock dos serviços de API (ocorrências, alertas e estações)  
   - Verificação da exibição correta dos dados na interface  
   - Validação do formato específico da mensagem (emoji + estação + alerta + valor)  
  

2. Tratamento de erro:  
   - Simulação de falha nas chamadas da API  
   - Verificação da exibição da mensagem de erro  
   - Validação do comportamento do componente em caso de erro  
  
**Exemplo de implementação:**

```javascript
import React from 'react';
import { render, screen, waitFor } from '@testing-library/react';
import axios from 'axios';
import MockAdapter from 'axios-mock-adapter';
import AlertView from '../components/AlertView';
import { listarOcorrencia } from '../services/ocorrenciaServices';
import { listarAlertas } from '../services/alertaServices';
import { listarEstacoes } from '../services/estacaoServices';

// Mocking axios
const mock = new MockAdapter(axios);

// Mocking the services
jest.mock('../services/ocorrenciaServices', () => ({
  listarOcorrencia: jest.fn(),
}));

jest.mock('../services/alertaServices', () => ({
  listarAlertas: jest.fn(),
}));

jest.mock('../services/estacaoServices', () => ({
  listarEstacoes: jest.fn(() => Promise.resolve({ data: { rows: [] } })),
}));

describe('AlertView', () => {
  beforeAll(() => {
    process.env.REACT_APP_API_BACK = 'http://localhost:3001';
  });

  afterEach(() => {
    mock.reset();
  });

  test('deve renderizar ocorrências, alertas e estações corretamente', async () => {
    const mockOcorrencias = {
      data: {
        rows: [
          { id: 1, id_alerta: 1, valor: 10 },
          { id: 2, id_alerta: 2, valor: 20 }
        ]
      }
    };
    const mockAlertas = {
      data: {
        rows: [
          { id: 1, nome: 'Alerta 1', id_estacao: 1 },
          { id: 2, nome: 'Alerta 2', id_estacao: 2 }
        ]
      }
    };
    const mockEstacoes = {
      data: {
        rows: [
          { id: 1, nome: 'Estação 1' },
          { id: 2, nome: 'Estação 2' }
        ]
      }
    };

    (listarOcorrencia as jest.Mock).mockResolvedValue(mockOcorrencias);
    (listarAlertas as jest.Mock).mockResolvedValue(mockAlertas);
    (listarEstacoes as jest.Mock).mockResolvedValue(mockEstacoes);

    render(<AlertView />);

    await waitFor(() => {
      expect(screen.getByText('📢 Estação 1 : Alerta 1 10')).toBeInTheDocument();
      expect(screen.getByText('📢 Estação 2 : Alerta 2 20')).toBeInTheDocument();
    });
  });

  test('deve lidar com erro na resposta da API', async () => {
    (listarOcorrencia as jest.Mock).mockRejectedValue(new Error('Erro ao buscar dados'));
    (listarAlertas as jest.Mock).mockRejectedValue(new Error('Erro ao buscar dados'));
    (listarEstacoes as jest.Mock).mockRejectedValue(new Error('Erro ao buscar dados'));

    render(<AlertView />);

    await waitFor(() => {
      const errorMessage = screen.getByTestId('error-message');
      expect(errorMessage).toBeInTheDocument();
      expect(errorMessage).toHaveTextContent('Erro ao buscar dados');
    });
  });
});
``` 

**Explicação do Teste:**  

  * **Mock do Serviço:** Mockamos as funções `listarOcorrencia`, `listarAlertas` e `listarEstacoes` para evitar chamadas reais à API, simulando respostas específicas, sejam dados válidos ou erros.  
  * **Renderização do Componente:** Renderizamos o componente _AlertView_ isoladamente, sem interferência de outros componentes ou do contexto externo.  
  * **Cenário 1: Renderização Correta dos Dados:** Simulamos respostas bem-sucedidas das APIs e verificamos se os dados fornecidos são exibidos corretamente na interface. Exemplo: O teste valida que as ocorrências, alertas e estações são renderizados no formato esperado, como: `📢 Estação 1 : Alerta 1 10`.  
  * **Cenário 2: Tratamento de Erros:** Simulamos falhas nas chamadas às APIs e verificamos se o componente exibe uma mensagem de erro apropriada. Exemplo: Garantimos que, em caso de erro, o componente exibe um elemento específico com a mensagem: `"Erro ao buscar dados"`.  

**Resposta do teste:**  
![image](https://github.com/user-attachments/assets/f2bb0151-e020-4a88-a18c-d3c856f07902)
![image](https://github.com/user-attachments/assets/d0d03216-f3d5-4939-bcff-5c2ac943bc9b)


   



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