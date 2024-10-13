## Padrão de Branch

Uma branch deve ser criada a partir na `main` sempre que uma tarefa for iniciada.
O nome da branch segue o padrão: `Task - <número da task>`

Por exemplo:
* `Task - 1`
* `Task - 42`

## Padrão de Commit

Existem dois padrões para os commits, um referente ao desenvolvimento direto da task e outro para ajustes que não estão ligados diretamente a nenhuma task.

### Commit de Task

Commits relacionados diretamente a uma task devem seguir o formato: `<Número da task> - <descrição do commit>`

Exemplos:
* `1 - Adição da rota de cadastro de estação`
* `42 - Desenvolvimento da tela de relatórios`

### Commit Geral

Os commits que não estão relacionados diretamente a uma task devem seguir o formato: `<tipo>: <descrição do commit>`

#### Tipos de Commit Geral

* `fix` - Indica que o trecho de código commitado está solucionando um problema ou bug.
* `docs` - Indica que houveram mudanças na documentação.
* `test` - Indica que houveram alterações criando, alterando ou excluindo testes;
* `build` - Indica que houveram alterações relacionadas a build do projeto/dependências.
* `refactor` - Indica que uma parte do código foi refatorada sem alterar nenhuma funcionalidade.
* `ci` - Indica mudanças relacionadas a integração contínua (Continuous Integration).
* `cleanup` - Indica a remoção de código comentado ou trechos desnecessários no código-fonte.
* `remove` - Indica a exclusão de arquivos, diretórios ou funcionalidades obsoletas ou não utilizadas.

Exemplos:
* `fix: Correção na exibição do elemento X`
* `docs: Documentação da funcionalidade Y`