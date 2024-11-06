## Visão geral

Essa sessão tem foco em mostrar as etapas do deploy automático da aplicação utilizando o GitHub Actions junto a uma instância EC2 na AWS. O processo consiste em configurar uma pipeline que assegura que mudanças no código sejam disponibilizadas no ambiente de produção de forma automática, melhorando o fluxo de entrega e reduzindo erros humanos nos processos de build e deploy das versões.


## Ambiente de deploy

Os pontos chave sobre o ambiente em que a aplicação será disponibilizada são:
* O deploy é feito e uma máquina rodando o sistema operacional Linux Ubuntu.
* O firewall na AWS é configurado para liberar a porta 3001 que é utilizada pela aplicação.


## Pré-requisitos

Como pré-requisitos, temos as chaves de acesso a instância em que o deploy será efetuado, essas são chaves utilizadas para fazer a conexão via SSH na máquina e são configuradas nos segredos do GitHub Actions.
Sem elas, a pipeline do GitHub Actions não consegue fazer a conexão com a máquina para executar as etapas necessárias.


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
