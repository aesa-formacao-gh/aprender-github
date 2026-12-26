# Nível 2: Repositório local

## Objetivos

No fim deste nível és capaz de:

- [ ] mover-te entre pastas no terminal com os comandos básicos
- [ ] criar um repositório numa pasta (`git init`)
- [ ] ver o que mudou (`git status`, `git diff`)
- [ ] preparar alterações e gravá-las num commit (`git add`, `git commit`)
- [ ] consultar o histórico (`git log`)
- [ ] escrever mensagens de commit que fazem sentido
- [ ] desfazer alterações que ainda não gravaste
- [ ] dizer ao Git que ficheiros deve ignorar (`.gitignore`)

## Antes de começar

Ter concluído o [nível 1](../nivel-1-instalar-configurar/README.md): Git instalado e configurado com o teu nome e email.

Vais usar o terminal (Git Bash). Estes são os únicos comandos de terminal de que precisas neste nível:

| Comando | Para que serve |
| --- | --- |
| `pwd` | Mostra em que pasta estás |
| `ls` | Lista os ficheiros da pasta (`ls -a` mostra também os escondidos) |
| `cd <pasta>` | Entra numa pasta (`cd ..` sobe uma pasta) |
| `mkdir <pasta>` | Cria uma pasta |
| `cat <ficheiro>` | Mostra o conteúdo de um ficheiro |

Dica: carrega em `Tab` para o terminal completar nomes por ti, e na seta para cima para repetir o comando anterior.

## Conceitos

### As três zonas do Git

O Git organiza o teu trabalho em três zonas:

```text
 Pasta de trabalho         Staging area              Repositório
 (os teus ficheiros)  ──►  (o que vai no próximo ──► (o histórico,
                            commit)                    para sempre)
        git add ficheiro          git commit
```

Pensa numa fotografia de grupo. A **pasta de trabalho** é toda a gente que está na sala. A **staging area** são as pessoas que escolheste para a foto (`git add`). O **commit** é carregar no botão da máquina fotográfica: a foto fica guardada no álbum, que é o **repositório**.

Esta escolha intermédia existe para poderes gravar só parte do teu trabalho: por exemplo, a correção de um erro, sem levar atrás uma experiência a meio.

### O que é um commit

Um commit é um ponto no histórico do projeto. Guarda o estado de todos os ficheiros nesse momento, quem o fez, quando e uma mensagem a explicar o que mudou. Podes voltar a qualquer commit. Cada um tem um identificador único chamado *hash* (por exemplo `3646f15`).

### Uma boa mensagem de commit

A mensagem é para ti e para quem trabalhar contigo daqui a dois meses. Diz **o que mudou** de forma curta e concreta. Um bom teste: a frase "Este commit vai…" fica a fazer sentido.

| ❌ Evita | ✅ Prefere |
| --- | --- |
| `alterações` | `Adicionar formulário de contacto` |
| `asdf` | `Corrigir erro no cálculo do IVA` |
| `versão final` | `Mudar a cor do cabeçalho para azul` |
| `corrigi coisas` | `Corrigir link do menu que não funcionava` |

## Passo a passo

### 1. Criar a pasta do projeto

Abre o Git Bash e cria uma pasta para o projeto:

```bash
cd ~/Desktop
mkdir meu-projeto
cd meu-projeto
pwd
```

Deves ver algo como:

```text
/c/Users/o-teu-nome/Desktop/meu-projeto
```

### 2. Criar o repositório

```bash
git init
```

Deves ver:

```text
Initialized empty Git repository in /c/Users/o-teu-nome/Desktop/meu-projeto/.git/
```

O Git criou uma pasta escondida chamada `.git`. É lá que guarda todo o histórico. Podes vê-la com `ls -a`. **Nunca a apagues nem mexas lá dentro.**

### 3. Ver o estado do repositório

```bash
git status
```

```text
On branch main

No commits yet

nothing to commit (create/copy files and use "git add" to track)
```

`git status` é o comando que vais usar mais vezes. Antes de qualquer coisa, pergunta ao Git em que ponto estás.

### 4. Criar o primeiro ficheiro

Cria um ficheiro `index.html` com o editor que preferires (por exemplo, o VS Code) com este conteúdo:

```html
<!DOCTYPE html>
<html lang="pt">
<head>
  <meta charset="UTF-8">
  <title>A minha página</title>
</head>
<body>
  <h1>Olá, mundo!</h1>
</body>
</html>
```

Vê o que o Git diz:

```bash
git status
```

```text
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	index.html

nothing added to commit but untracked files present (use "git add" to track)
```

*Untracked* quer dizer que o Git vê o ficheiro, mas ainda não o está a acompanhar.

### 5. Preparar o ficheiro (staging)

```bash
git add index.html
git status
```

```text
On branch main

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
	new file:   index.html
```

O ficheiro está na staging area, pronto para entrar no próximo commit. (A mensagem exata do Git pode variar um pouco de versão para versão.)

### 6. Gravar o primeiro commit

```bash
git commit -m "Criar página inicial"
```

```text
[main (root-commit) 3646f15] Criar página inicial
 1 file changed, 10 insertions(+)
 create mode 100644 index.html
```

O `-m` serve para escreveres a mensagem na própria linha. Se te esqueceres dele, o Git abre um editor de texto. Vê a secção "Erros comuns" se isso te acontecer.

### 7. Ver o histórico

```bash
git log
```

```text
commit 3646f15a24869ba09861529ea1fa7951ba6b7fb4 (HEAD -> main)
Author: O Teu Nome <o.teu.email@exemplo.pt>
Date:   Mon Nov 23 21:32:47 2026 +0000

    Criar página inicial
```

Para uma vista mais curta, uma linha por commit:

```bash
git log --oneline
```

```text
3646f15 Criar página inicial
```

Se a lista for longa, o Git mostra-a num leitor: carrega em `q` para sair.

### 8. Fazer uma alteração e gravá-la

Muda o título no `index.html` de `Olá, mundo!` para `Olá, sou o <o teu nome>!`. Depois:

```bash
git status
```

```text
On branch main
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   index.html

no changes added to commit (use "git add" and/or "git commit -a")
```

Antes de gravar, vê exatamente o que mudou:

```bash
git diff
```

```text
diff --git a/index.html b/index.html
index 86077f8..4d347e3 100644
--- a/index.html
+++ b/index.html
@@ -5,6 +5,6 @@
   <title>A minha página</title>
 </head>
 <body>
-  <h1>Olá, mundo!</h1>
+  <h1>Olá, sou o Aluno!</h1>
 </body>
 </html>
```

A linha com `-` é o que saiu, a linha com `+` é o que entrou. Grava a alteração:

```bash
git add index.html
git commit -m "Apresentar o autor na página"
git log --oneline
```

```text
1e6b2cd Apresentar o autor na página
3646f15 Criar página inicial
```

Já tens dois pontos no histórico. Podes voltar a qualquer um deles.

### 9. Desfazer alterações que ainda não gravaste

Mudaste um ficheiro e queres voltar à versão do último commit?

```bash
git restore index.html
```

⚠️ Isto **apaga as alterações** que não gravaste e não há volta atrás. Usa `git diff` primeiro para teres a certeza.

E se fizeste `git add` a um ficheiro por engano? Tira-o da staging area sem perder o trabalho:

```bash
git restore --staged index.html
```

O ficheiro continua alterado na tua pasta, mas já não vai no próximo commit.

### 10. Ignorar ficheiros com `.gitignore`

Há ficheiros que não queres no repositório: ficheiros temporários, notas pessoais, palavras-passe, pastas geradas automaticamente. Cria um ficheiro chamado `.gitignore` com uma linha por padrão:

```text
notas-privadas.txt
*.log
tmp/
```

Cria agora um ficheiro de teste e vê o que o Git diz:

```bash
echo "lembrete" > notas-privadas.txt
git status --short
```

```text
?? .gitignore
```

Só aparece o `.gitignore`. O `notas-privadas.txt` está a ser ignorado. Grava o `.gitignore`:

```bash
git add .gitignore
git commit -m "Adicionar .gitignore"
```

⚠️ O `.gitignore` só funciona para ficheiros que ainda **não** foram gravados. Se gravares um ficheiro por engano, ignorá-lo depois não o retira do histórico. Por isso cria o `.gitignore` cedo.

### 11. Espreitar uma versão antiga

Podes ver o projeto como estava num commit anterior. Vê os identificadores com `git log --oneline` e depois:

```bash
git switch --detach 3646f15
```

```text
HEAD is now at 3646f15 Criar página inicial
```

Os teus ficheiros voltaram ao que eram nesse commit. O Git avisa que estás em *detached HEAD*, o que quer dizer que estás a ver um ponto antigo, fora de qualquer ramo. É só para espreitar. Não faças alterações aqui. Para voltares ao presente:

```bash
git switch main
```

## Exercício

Vais criar uma página pessoal e registar a sua evolução em commits.

1. Copia a pasta [`exercicio/pagina-pessoal`](exercicio/pagina-pessoal) **para fora** da pasta `aprender-github` (por exemplo, para o Ambiente de Trabalho). Não faças `git init` dentro do repositório do manual.
2. Entra na pasta copiada e cria um repositório. Faz o **primeiro commit** com os ficheiros que já lá estão.
3. Edita o `index.html`: escreve o teu nome e a tua turma. Faz o **segundo commit**.
4. Cria um ficheiro `notas-privadas.txt` com qualquer texto. Cria um `.gitignore` que o ignore. Confirma com `git status` que o ficheiro de notas não aparece. Faz o **terceiro commit** (só com o `.gitignore`).
5. Muda uma cor no `estilo.css`. Usa o `git diff` para ver a alteração. Faz o **quarto commit**.
6. Escreve mensagens de commit que expliquem cada alteração.

**Como verificar:**

- `git log --oneline` mostra pelo menos 4 commits, com mensagens que fazem sentido.
- `git status` diz `nothing to commit, working tree clean`.
- O ficheiro `notas-privadas.txt` existe na pasta (`ls`), mas nunca apareceu no `git status` depois de criares o `.gitignore`.

## Erros comuns

| Erro ou mensagem | Causa | Solução |
| --- | --- | --- |
| `fatal: not a git repository (or any of the parent directories): .git` | Não estás numa pasta com repositório, ou esqueceste-te do `git init` | Usa `pwd` para ver onde estás, entra na pasta do projeto com `cd`, ou corre `git init` |
| `nothing to commit, working tree clean` | Não há alterações desde o último commit | Normal: ou já gravaste tudo, ou ainda não guardaste o ficheiro no editor |
| Alterei o ficheiro mas o commit não o inclui | Esqueceste o `git add` | Faz `git add ficheiro` e depois `git commit` |
| `fatal: pathspec 'ficheiro' did not match any files` | O nome do ficheiro está errado ou estás na pasta errada | Confirma o nome com `ls`. Usa `Tab` para completar |
| `Author identity unknown` / `Please tell me who you are` | O nome e o email não estão configurados | Volta ao [nível 1](../nivel-1-instalar-configurar/README.md), passo 4 |
| Abriu-se uma janela de texto (vim) ao fazer commit | Fizeste `git commit` sem `-m` | Para cancelar: `Esc`, escreve `:q!` e Enter. Depois repete com `git commit -m "mensagem"` |
| `warning: in the working copy of 'x', LF will be replaced by CRLF` | O Windows e o Git usam formas diferentes de marcar o fim de linha | É só um aviso, não um erro. Podes ignorá-lo |
| `git status` mostra ficheiros que não são do meu projeto | Fizeste `git init` numa pasta errada (por exemplo, o Ambiente de Trabalho ou dentro de outro repositório) | Pede ajuda ao professor. Em geral resolve-se apagando a pasta `.git` **dessa** pasta errada. Confirma com `pwd` antes |
| Ficheiro que devia ser ignorado continua a aparecer | Já tinha sido gravado antes de o pores no `.gitignore` | Fala com o professor. Exige um comando extra (`git rm --cached`) |
| `git commit -am` não gravou o ficheiro novo | `-a` só inclui ficheiros que o Git já conhecia | Faz `git add` ao ficheiro novo primeiro |

## Resumo de comandos

| Comando | Para que serve |
| --- | --- |
| `git init` | Transforma a pasta atual num repositório Git |
| `git status` | Mostra o que mudou e o que está preparado para commit |
| `git add <ficheiro>` | Coloca alterações na staging area |
| `git add .` | Coloca todas as alterações da pasta na staging area |
| `git commit -m "mensagem"` | Grava um ponto no histórico |
| `git log` | Mostra o histórico completo |
| `git log --oneline` | Mostra o histórico, uma linha por commit |
| `git diff` | Mostra o que mudou e ainda não está na staging area |
| `git restore <ficheiro>` | Descarta as alterações não gravadas de um ficheiro |
| `git restore --staged <ficheiro>` | Tira um ficheiro da staging area |
| `git switch --detach <hash>` | Espreita uma versão antiga |
| `git switch main` | Volta ao ramo principal |

## Desafio extra

1. Experimenta `git log --stat` e `git show <hash>`. O que mostram a mais do que o `git log`?
2. Fizeste um erro de escrita na mensagem do último commit? Corrige-o (só antes de enviar o commit para o GitHub!) com:
   ```bash
   git commit --amend -m "Nova mensagem"
   ```
3. Cria um atalho para um histórico mais bonito:
   ```bash
   git config --global alias.lg "log --oneline --graph --decorate --all"
   git lg
   ```

---

[← Nível anterior](../nivel-1-instalar-configurar/README.md) · [Próximo nível →](../nivel-3-github/README.md)
