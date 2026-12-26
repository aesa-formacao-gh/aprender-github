# Nível 1: Instalar e configurar

## Objetivos

No fim deste nível és capaz de:

- [ ] explicar a diferença entre Git e GitHub
- [ ] ter uma conta no GitHub
- [ ] instalar o Git e abrir o Git Bash
- [ ] dizer ao Git quem és, para que os teus commits fiquem com o teu nome

## Antes de começar

Não precisas de nada. Este é o ponto de partida. Precisas apenas de um computador com acesso à internet e de um endereço de email.

## Conceitos

**Git** é um programa que vive no teu computador e regista a história do teu projeto: o que mudou, quando e porquê. Pensa num caderno em que cada versão do teu trabalho fica guardada e a que podes voltar quando quiseres.

**GitHub** é um site onde guardas esses projetos na internet. Serve de cópia de segurança e permite trabalhar em equipa. Pensa na nuvem onde o caderno fica arquivado e partilhado.

Resumindo: o Git faz o registo, o GitHub guarda-o e partilha-o. Podes usar Git sem GitHub, mas não o contrário.

## Passo a passo

### 1. Criar a conta no GitHub

1. Vai a [github.com](https://github.com) e clica em **Sign up**.
2. Escolhe um nome de utilizador com cuidado. Vai aparecer no teu portfólio e pode ser visto por empresas. Algo simples e profissional, como `joaosilva` ou `joao-silva-dev`, funciona bem.
3. Confirma o email.

### 2. Instalar o Git

1. Vai a [git-scm.com/download/win](https://git-scm.com/download/win) e descarrega o instalador.
2. Executa-o e vai clicando em **Next**. As opções que vêm por defeito servem.
3. No fim, o instalador já inclui o **Git Bash** (um terminal) e o Git Credential Manager (que vamos usar no nível 3).

Nos computadores da escola, se não tiveres permissão para instalar, pede ao professor.

### 3. Abrir o Git Bash e verificar a instalação

Procura "Git Bash" no menu Iniciar e abre-o. Escreve:

```bash
git --version
```

Deves ver algo como:

```text
git version 2.47.0.windows.1
```

O número da versão pode ser diferente. O importante é não aparecer um erro.

### 4. Dizer ao Git quem és

O Git associa cada commit a um nome e a um email. Configura-os uma única vez:

```bash
git config --global user.name "O Teu Nome"
git config --global user.email "o.teu.email@exemplo.pt"
```

Usa o mesmo email da tua conta do GitHub, para o GitHub reconhecer os teus commits como teus. Se não quiseres mostrar o teu email, em **Settings → Emails** do GitHub podes ativar um email privado do tipo `12345+utilizador@users.noreply.github.com` e usá-lo aqui.

### 5. Definir `main` como nome do ramo inicial

```bash
git config --global init.defaultBranch main
```

Assim os teus repositórios novos começam com o ramo `main`, que é o nome que o GitHub usa.

### 6. Definir como o `git pull` junta o trabalho

```bash
git config --global pull.rebase false
```

Sem isto, o Git pergunta-te como queres juntar o trabalho quando fazes `git pull` e há alterações nos dois lados (vais ver isto no nível 3). Com esta opção ele faz um *merge*, que é o que explicamos no nível 4.

### 7. Confirmar a configuração

```bash
git config --list
```

Deves ver, entre outras linhas, o teu nome, o teu email e as opções que definiste:

```text
user.name=O Teu Nome
user.email=o.teu.email@exemplo.pt
init.defaultbranch=main
pull.rebase=false
```

Para sair da lista, carrega em `q`.

## Exercício

1. Abre o Git Bash.
2. Escreve `git config --global user.name` e carrega em Enter.
3. Escreve `git config --global user.email` e carrega em Enter.

**Como verificar:** o terminal deve mostrar o teu nome e o teu email, cada um na sua linha. Se aparecer a linha em branco, repete o passo 4.

## Erros comuns

| Erro ou mensagem | Causa | Solução |
| --- | --- | --- |
| `git: command not found` | O Git não está instalado ou o terminal foi aberto antes da instalação terminar | Fecha o Git Bash e abre-o outra vez. Se continuar, reinstala o Git |
| `git config --global user.name` não mostra nada | O nome nunca foi configurado | Repete o passo 4 |
| Os commits aparecem com um nome ou email que não são teus | Configuraste um computador partilhado com os dados de outra pessoa | Corrige com `git config --global user.name "O Teu Nome"` e o mesmo para o email |
| Não consigo instalar o Git no computador da escola | Falta de permissões de administrador | Pede ao professor ou ao responsável de informática da escola |
| O terminal mostra `(END)` e não deixa escrever | O Git abriu uma lista longa num leitor de texto | Carrega em `q` para sair |
| Abriu-se uma janela de texto estranha (editor `vim`) e não consigo sair | O Git abre um editor quando precisa de uma mensagem e não lha deste | Carrega em `Esc`, escreve `:q!` e carrega em Enter para sair sem gravar. Vais aprender a evitar isto no nível 2 |

## Resumo de comandos

| Comando | Para que serve |
| --- | --- |
| `git --version` | Mostra a versão instalada e confirma que o Git funciona |
| `git config --global user.name "Nome"` | Define o nome que aparece nos commits |
| `git config --global user.email "email"` | Define o email associado aos commits |
| `git config --global init.defaultBranch main` | Define `main` como ramo inicial dos repositórios novos |
| `git config --global pull.rebase false` | Define que o `git pull` junta o trabalho com um merge |
| `git config --list` | Mostra toda a configuração |

## Desafio extra

Instala o [Visual Studio Code](https://code.visualstudio.com) e define-o como editor do Git:

```bash
git config --global core.editor "code --wait"
```

Para confirmares, corre `git config --global core.editor`.

---

[Próximo nível →](../nivel-2-repositorio-local/README.md)
