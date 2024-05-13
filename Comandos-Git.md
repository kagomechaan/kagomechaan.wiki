# Comandos do Git 

## Configurações iniciais - primeira vez de uso -

### Instalar o Git no Windows

- Baixe o instalador mais recente do [Git para windows](https://gitforwindows.org/) 

-> Quando tiver iniciado o instalador com sucesso, você vai ver a tela do assistente de configuração do Git. Siga os avisos Next e Finish para concluir a instalação. As opções padrão funcionam para a maioria dos usuários.

-> Abra um prompt de comando (ou Git Bash se durante a instalação você optou por não usar o Git do Prompt de Comando do Windows).

### Instalar o Git no Linux

-> Pelo shell, instale o Git usando apt-get:

`$ sudo apt-get install git`

`$ sudo apt-get update`

-> Verifique se a instalação foi bem-sucedida digitando a git --version:

`$ git --version`

- Agora você deverá configura-lo, estabelecendo seu nome de usuário e endereço de email, já que esta informação será usada de maneira inalterável nos “commits” que enviar.

`$ git config --global user.name "Nome do usuário"`

`$ git config --global user.email "seu@email.com"`

- Antes de iniciar deve saber em qual rota se encontra a pasta do projeto, evitando maior trabalho ao usar o terminal.

  -> ls: O comando ls listará os arquivos e presentes no diretório principal.

  -> cd: Em seguida, para acessar alguma pasta ou arquivo, você precisa digitar o comando ' cd ' e depois o nome da pasta e arquivo, formando o caminho até onde deseja ir.

  -> init: executaremos o comando git init para começar a rastrear o repositório indicado.

O git mostrará o nome da branch principal que está em uso que, normalmente, se chama master.

- Adicionar arquivos para rastrear

Para começar a rastrear os arquivos, executamos o comando git add, que adiciona o conteúdo ao rastreio do Git.

`$ git add nome_do_arquivo ` 

ou

`$ git add `

### Comandos gerais

- Para conhecer o estado em que se encontram os arquivos do repositório, utilize o seguinte comando:

`$ git status`

- Confirmar os arquivos `commit`

Para confirmar os arquivos nomeamos as alterações com um nome que faça sentido, e descreva as mudanças que estamos realizando em uma frase simples.

`git commit -m "Mensagem descritiva do commit"`

- Verificar as branchs existentes (ramificação dentro do repositório):

`$ git branch`

- Para mudar de branch 

`git checkout "nome da branch"`


- Para criar uma branch:

-> Antes dos comandos de terminal, é necessário que você acesse o github, vá ate o repositório que irá trabalhar e crie uma nova branch nele. Você dará uma descrição e um título. Ao criar, o github irá adicionar um código único a ele, ao final do título, após o ` # `. Feito isso, seguimos ao terminal:

`git checkout -b "nome da branch"`

Aqui nós seguimos o seguinte padrão de nome das branchs:

 Prefixo: 

`feature` Quando é uma funcionalidade nova, ou seja, algo novo que você está começando agora.

`refactore` Quando você irá refaturar uma funcionalidade que ja existe.

`bugfix` Quando você for corrigir algum erro.

-> Portanto o comando fica assim:  `git checkout -b "refacture/insertNewHelpVideos#447"`

-> É aqui que entra o código que você gerou no github, após a criação de um nome para sua branch, seguido pelo mesmo ` # `

`$ git log`
- Exibe um histórico de commits. 

`$ git push`

- Envia o conteúdo do repositório local, atualizando automaticamente o repositório remoto.

`$ git pull`

- Baixa o conteúdo do repositório remoto, atualizando automaticamente o repositório local.

-> Você pode usar `pull`, `push`, `commit`, criar uma branch ou trocar de branch, pelo visual studio code também. 

