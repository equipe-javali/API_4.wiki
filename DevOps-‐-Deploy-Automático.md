# Arquitetura do Projeto

## Requisitos iniciais de escala

Como ponto de partida para o projeto, foi requisitado que o sistema fosse capaz de lidar com pelo menos 100 usuários simultâneos, além de garantir não houvessem perdas dos dados recebidos das estações. O sistema deve ser também capaz de escalar conforme o número de acessos cresce.

## Gargalos

Para garantir que o sistema será capaz de escalar de acordo com os requisitos do cliente, precisamos identificar os pontos da arquitetura onde ocorreriam os gargalos.

Considerando as diferentes partes do projeto, front-end, back-end e bancos de dados, notamos que o peso maior é colocado em cima do back-end e da forma como ele se comunica com os bancos de dados, pois há a possibilidade de haverem muitas requisições simultâneas em curtos períodos de tempo, não só pelo requisito mínimo de 100 usuários simultâneos, mas também pelas diversas estações enviando seus dados.

* Em vermelho: Pontos principais de gargalo
* Em amarelo: Pontos secundários de gargalo

![Imagem gargalos](https://github.com/user-attachments/assets/f01bb0fc-9861-4dbb-aa37-72af4d848af5)

O gargalo principal do sistema está na capacidade do back-end de tratar os dados brutos recebidos das estações e armazena-los no banco de dados permanente, mas devido ao grande número de acessos ao back-end, tanto por parte dos usuários quanto das estações, o número de conexões com o banco de dados como um todo acaba se tornando um ponto de atenção também.

## Como o sistema garante a escalabilidade

O projeto foi estruturado de forma a otimizar a forma como os dados são tratados e minimizando o número de conexões ativas entre o back-end e os bancos de dados, fazendo assim com que o sistema escale com as demandas do cliente.

A solução para o gargalo no número máximo de conexões simultâneas nos bancos de dados foi otimizar ao máximo quando o back-end abre novas conexões com os bancos, abrindo uma pool de conexões que ficam abertas em cada instância do back-end, minimizando o número de conexões simultâneas, fazendo com que seja possível escalar verticalmente e horizontalmente com mais instâncias.

Para solucionar o gargalo gerado pelo tratamento dos dados, nós separamos a tarefa de fazer o tratamento dos dados brutos das estações, da API que recebe tais dados e serve o front-end do sistema.

## Teste de estresse

Para testar as capacidades teóricas do sistema, utilizamos a ferramenta [Locust](https://locust.io) para simular um cenário em que a cada segundo o número de usuários acessando o sistema aumentasse em 10.

Estressamos o sistema gerando relatórios para download, enquanto o back-end continuamente recebia e tratava novos dados de uma estação simulada.
Nos gráficos abaixo estão:
* Total de requisições por segundo
* Tempo de resposta em milisegundos
* Número de usuários simulados

O teste foi feito adicionando 10 usuários por segundo, até que houvessem 1000 usuários ativos requisitando o download de relatórios.

![Teste de estresse](https://github.com/user-attachments/assets/6a2ec441-ef5f-497e-a15d-f10279fe50f8)

# Deploy Automático

O processo de deploy automático foi pensado de forma a possibilitar a escalabilidade do sistema como um todo durante sua vida útil, melhorar a frequência de deploys e garantir a consistência no ambiente de produção. Esse modelo reduz significativamente a possibilidade de erro humano durante as etapas de build e deploy.

## Ambientes de deploy

O sistema é dividido em 3 ambientes:
* Amazon AWS: Back-end | Redis
* Vercel: Front-end
* Neon.tech: PostgreSQL

## Linux

As máquinas na AWS utilizam o sistema operacional Linux Ubuntu, a escolha pelo Linux foi feita pelo fato de ser o sistema operacional que o cliente já utilizava em seus ambientes na Amazon AWS. A distribuição Ubuntu foi escolhida por ser um sistema amplamente utilizado em servidores e por ser bem suportado pela maioria das ferramentas e aplicações modernas.

## AWS

A AWS foi escolhida para o deploy do back-end e do banco de dados não relacional Redis por, além de ser um ambiente já utilizado pelo cliente, ser flexivel e escalável quanto aos recursos de hardware e rede e proporcionar maior controle das máquinas utilizadas pela aplicação. O modelo de cobrança da AWS também é de importante consideração, pois pagamos pelos recursos utilizados, e podemos aumentar e diminuir esses recursos conforme a demanda do sistema.

O Redis foi escolhido para armazenar dados temporários devido à sua capacidade de fornecer alta performance e baixa latência em operações de leitura e gravação. O Redis garante que informações críticas, como as últimas medições das estações sejam acessadas de forma rápida e eficiente. Hospedamos o Redis também em uma máquina na AWS, pois será acessado somente pelo back-end e poderá usufruir da escalabilidade.

## Vercel

O Vercel foi escolhido para o deploy do front-end React devido à sua integração direta com o framework e à simplicidade no processo de deploy. O Vercel é altamente escalável devido ao seu modelo de serverless. O Vercel cuida da infraestrutura automaticamente, servindo o frontend com base na demanda permitindo que o conteúdo estático seja entregue a partir de servidores mais próximos do usuário, otimizando a entrega de conteúdo e reduzindo a latência. Além disso, o Vercel possui integração contínua que facilita a atualização e o deploy de novas versões sem grandes custos operacionais, o que é um grande benefício em um ambiente de desenvolvimento ágil.

## Neon

A escolha pelo Neon.tech, que oferece um banco de dados PostgreSQL gerenciado, se deve à necessidade de um banco de dados robusto e escalável para armazenar os dados do sistema, como cadastros de estações, sensores, parâmetros, usuários, e também as medições de temperatura, umidade e outros parâmetros medidos pelas estações. O Neon.tech é uma solução moderna e altamente escalável, que garante a facilidade de integração com nossa aplicação, além de ter um gerenciamento simplificado em relação a bancos de dados tradicionais, como instalação e manutenção. Além disso, o PostgreSQL é amplamente utilizado em grandes empresas, o que torna essa escolha ainda mais pertinente em um cenário de crescimento futuro.

## Processo de Deploy

O deploy consiste em conectar na máquina na AWS via SSH utilizando as chaves de acesso, depois de conectada a pipeline atualiza o código para a versão atual, atualiza e instala as dependências do projeto, em seguida é executado o build do projeto com o código atualizado e, por fim, o projeto atualizado é executado.


## Configuração da pipeline no GitHub Actions

No repositório há o caminho `.github/workflows/`, aonde se encontra o arquivo `main.yml` com o workflow de deploy utilizado no projeto.

### Workflow do deploy

No arquivo `main.yml` está configurado o workflow de deploy, que rege as etapas do checkout do código fonte até a finalização do deploy.

#### Essa pipeline acontece quando há um push para a branch main
```
name: Deploy
on:
  push:
    branches:
      - main
```

#### Esses são os passos tomados quando a pipeline é iniciada por um push

* Checkout do código
```
- name: Checkout
  uses: actions/checkout@v2
```

* Configuração do SSH para conectar com a instância EC2 via SSH
```
- name: SSH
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
```

* Conexão com a instância EC2
```
- name: Deploy
  run: |
```

##### Abre a conexão com a instância EC2
```
ssh -i ~/.ssh/id_rsa -o "StrictHostKeyChecking=no" ubuntu@"${{ secrets.AWS_HOST }}" << 'EOF'
```

##### Termina o processo que está rodando
```
pkill -f "node build/main.js" || echo "Processo Node.js nao esta rodando."
```

##### Atualiza o código
```
cd API_4_BACK
git pull origin main
```

##### Instala os pacotes
```
npm install
```

##### Faz o build do código
```
npx tsc
```

##### Inicia um processo com o projeto atualizado
```
nohup node build/main.js > output.log 2>&1 &
```
