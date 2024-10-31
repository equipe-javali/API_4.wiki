## Visão geral

Essa sessão tem foco em mostrar as etapas do deploy automático neste projeto, utilizando o GitHub Actions junto a uma instância EC2 na AWS. O processo funciona configurando uma pipeline que assegura que mudanças no código sejam automaticamente testadas e disponibilizadas no ambiente de produção de forma automática, melhorando o fluxo de entrega e reduzindo erros humanos no build e deploy de cada versão.


## Pré-requisitos

Para que o processo de deploy automatizado funcione, é necessário que a instância EC2 esteja operacional e disponível.


## Configuração do GitHub Actions

No repositório, há a pasta o caaminho `.github/workflows/`, aonde se encontra o arquivo `main.yml` com o workflow de deploy utilizado no projeto.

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
