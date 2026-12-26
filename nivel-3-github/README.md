# Nível 3: GitHub

## Objetivos

No fim deste nível és capaz de:

- [ ] criar um repositório no GitHub e ligá-lo ao teu projeto local (`git remote add`)
- [ ] enviar os teus commits para o GitHub (`git push`)
- [ ] trazer para o teu computador as alterações que estão no GitHub (`git pull`)
- [ ] copiar um repositório do GitHub com o histórico completo (`git clone`)
- [ ] escrever um `README.md` em Markdown
- [ ] decidir o que deve e o que não deve ser público no teu portfólio

## Antes de começar

Ter concluído o [nível 2](../nivel-2-repositorio-local/README.md). Vais usar o projeto `pagina-pessoal` que criaste no exercício, com os seus 4 commits, e a conta de GitHub do [nível 1](../nivel-1-instalar-configurar/README.md).

## Conceitos

### Local e remoto

Até agora o teu repositório vive só no teu computador. Um **repositório remoto** é uma cópia do mesmo repositório guardada noutro sítio, neste caso no GitHub. Normalmente chama-se `origin`.

```text
   O teu computador                          GitHub
  ┌────────────────────┐   git push  ──►  ┌────────────────────┐
  │ repositório local  │                  │ repositório remoto │
  │                    │   ◄──  git pull  │      (origin)      │
  └────────────────────┘                  └────────────────────┘
```

- `git push` **envia** os teus commits para o GitHub.
- `git pull` **traz** para o teu computador os commits que lá estão e tu ainda não tens.
- `git clone` **copia** um repositório do GitHub para o teu computador pela primeira vez, já com todo o histórico e já ligado ao `origin`.

### Porquê usar o GitHub

- **Cópia de segurança:** se o computador avariar, o trabalho está salvo.
- **Acesso de qualquer sítio:** podes continuar em casa o que começaste na escola.
- **Portfólio:** os teus projetos ficam visíveis para professores e empresas.
- **Colaboração:** é a base do trabalho em equipa (nível 5).

### Público ou privado

Ao criares um repositório escolhes quem o pode ver:

- **Public**: qualquer pessoa na internet.
- **Private**: só tu e quem convidares.

## Passo a passo

### 1. Criar um repositório no GitHub

1. No GitHub, clica no **+** no canto superior direito e escolhe **New repository**.
2. Em **Repository name** escreve `pagina-pessoal`. Usa letras minúsculas e hífenes, sem espaços nem acentos.
3. Em **Description** escreve uma frase curta sobre o projeto.
4. Escolhe **Public** (ou **Private**, se preferires).
5. ⚠️ **Não** marques *Add a README file*, *Add .gitignore* nem *Choose a license*. Já tens um projeto com histórico no teu computador e o repositório novo tem de estar vazio.
6. Clica em **Create repository**.

O GitHub mostra uma página com instruções. Vais precisar do endereço do repositório, algo como `https://github.com/o-teu-utilizador/pagina-pessoal.git`.

### 2. Ligar o projeto local ao GitHub

No Git Bash, dentro da pasta do projeto:

```bash
git remote add origin https://github.com/o-teu-utilizador/pagina-pessoal.git
git remote -v
```

```text
origin	https://github.com/o-teu-utilizador/pagina-pessoal.git (fetch)
origin	https://github.com/o-teu-utilizador/pagina-pessoal.git (push)
```

Disseste ao Git: "o repositório remoto, a que vou chamar `origin`, está neste endereço".

### 3. Enviar os commits (o primeiro push)

```bash
git push -u origin main
```

Na primeira vez, o Windows abre uma janela do navegador para iniciares sessão no GitHub e autorizares o Git. Faz o login e autoriza. Esta autorização fica guardada no computador.

> ⚠️ **Computador partilhado?** Se estás num computador da escola, as tuas credenciais ficam guardadas nele. Quando acabares, pede ajuda ao professor para as remover.

Depois deves ver algo como:

```text
Enumerating objects: 12, done.
Counting objects: 100% (12/12), done.
Writing objects: 100% (12/12), 1.85 KiB | 1.85 MiB/s, done.
Total 12 (delta 2), reused 0 (delta 0), pack-reused 0
To https://github.com/o-teu-utilizador/pagina-pessoal.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.
```

O `-u` diz ao Git para se lembrar de que o teu `main` está ligado ao `origin/main`. Só precisas dele da primeira vez. Nas seguintes basta `git push`.

### 4. Ver o resultado no GitHub

Atualiza a página do repositório no navegador. Deves ver os teus ficheiros e, perto do topo, o número de commits. Clica nele para veres o histórico, igual ao `git log`, mas num site.

### 5. Trazer alterações do GitHub

O GitHub também permite editar ficheiros. Vamos simular uma alteração feita "noutro sítio":

1. No GitHub, abre o ficheiro `index.html` e clica no ícone do lápis (**Edit this file**).
2. Muda uma palavra qualquer.
3. Clica em **Commit changes…**, escreve uma mensagem e confirma.

O teu computador não sabe disto. Para trazer a alteração:

```bash
git pull
```

```text
remote: Enumerating objects: 5, done.
remote: Counting objects: 100% (5/5), done.
From https://github.com/o-teu-utilizador/pagina-pessoal
   1e6b2cd..9a3c4f1  main       -> origin/main
Updating 1e6b2cd..9a3c4f1
Fast-forward
 index.html | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
```

Confirma com `git log --oneline`: o commit feito no GitHub já lá está.

> **Regra de ouro:** faz `git pull` **antes** de começares a trabalhar e `git push` **depois** de gravares commits. Assim evitas a maior parte dos problemas.

### 6. Clonar um repositório

Para copiar um repositório que já está no GitHub, usa `git clone`. Fá-lo fora de qualquer outra pasta com `.git`:

```bash
cd ~/Desktop
git clone https://github.com/o-teu-utilizador/pagina-pessoal.git copia-pagina
cd copia-pagina
git log --oneline
```

Tens uma segunda cópia completa, com o mesmo histórico e já ligada ao `origin`. O último argumento (`copia-pagina`) é o nome da pasta nova. Se o omitires, o Git usa o nome do repositório.

```bash
git status
```

```text
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

> **Clonar não é copiar a pasta.** Se copiares uma pasta de projeto por outros meios (pen, email, ZIP), o histórico pode não ir com ela, e pode acontecer perderes commits ou veres erros como `fatal: unable to read tree`. O `git clone` traz sempre tudo.

### 7. Escrever um README em Markdown

O `README.md` é a primeira coisa que alguém vê quando abre o teu repositório. O GitHub mostra-o formatado. O formato chama-se **Markdown**:

| Escreves | Resultado |
| --- | --- |
| `# Título` | Título grande |
| `## Subtítulo` | Subtítulo |
| `**negrito**` | **negrito** |
| `*itálico*` | *itálico* |
| `- item` | Lista com marcas |
| `1. item` | Lista numerada |
| `` `código` `` | `código` numa linha |
| três acentos graves antes e depois do código, cada um na sua linha | Bloco de código |
| `[texto](https://exemplo.pt)` | Link |
| `![descrição](imagem.png)` | Imagem |

Um bom README de projeto responde a quatro perguntas: **o que é**, **como se usa**, **que tecnologias usa** e **quem o fez**. Usa o [modelo de README](exercicio/modelo-readme.md) como ponto de partida.

### 8. Cuidado com o que publicas

Um repositório público pode ser lido por qualquer pessoa, incluindo futuros empregadores, e **tudo o que lá entrou fica no histórico**, mesmo que apagues depois.

**Nunca publiques:**

- palavras-passe, chaves de API, tokens ou ficheiros `.env`;
- dados pessoais teus ou de outras pessoas (moradas, telefones, fotografias de colegas);
- trabalhos de outras pessoas sem autorização.

**Pensa antes de publicar:**

- O teu nome de utilizador é visível. Escolhe um que não te importes de mostrar a uma empresa.
- Se és menor, combina com o teu professor e com o teu encarregado de educação o que fica público. Podes usar repositórios **Private**.
- Usa o `.gitignore` desde o primeiro commit.

## Exercício

Vais publicar o projeto `pagina-pessoal` no GitHub, com um README, e confirmar que consegues recuperá-lo.

1. Cria o repositório `pagina-pessoal` no GitHub (vazio) e liga-o ao teu projeto local.
2. Faz o primeiro `git push -u origin main`.
3. Cria um `README.md` na pasta do projeto, com base no [modelo](exercicio/modelo-readme.md), a descrever a tua página. Faz commit e push.
4. No GitHub, edita o README (muda uma frase) e faz commit lá. De volta ao teu computador, faz `git pull` para trazer a alteração.
5. Clona o repositório para outra pasta, com `git clone`, e confirma que o histórico é o mesmo.

**Como verificar:**

- O repositório aparece na tua página de perfil do GitHub com o README formatado.
- No GitHub, o número de commits é pelo menos 6 (os 4 do nível 2, o README e a edição feita no site).
- `git log --oneline` na pasta clonada mostra os mesmos commits que na original.
- `git status` na pasta original diz `Your branch is up to date with 'origin/main'.`

## Erros comuns

| Erro ou mensagem | Causa | Solução |
| --- | --- | --- |
| `error: remote origin already exists.` | Já tinhas feito `git remote add origin` | Vê o endereço atual com `git remote -v`. Se estiver errado: `git remote set-url origin <endereço-certo>` |
| `fatal: The current branch main has no upstream branch.` | É o primeiro push deste ramo | Usa `git push -u origin main` (ou o comando que o Git sugere) |
| `error: src refspec main does not match any` | Ainda não tens nenhum commit, ou o ramo não se chama `main` | Confirma com `git log` e `git branch`. Se o ramo se chama `master`, renomeia-o com `git branch -M main` |
| `! [rejected] main -> main (fetch first)` | O GitHub tem commits que tu ainda não tens | Faz `git pull` e depois `git push` |
| `Authentication failed` ou `Support for password authentication was removed` | O GitHub já não aceita a palavra-passe da conta no terminal | Inicia sessão pela janela do navegador que o Git abre, ou cria um *personal access token* e usa-o como palavra-passe |
| `Permission denied` / `403` | Estás ligado com uma conta que não tem permissão neste repositório | Confirma o utilizador com quem iniciaste sessão. Se o repositório é de outra pessoa, não podes fazer push diretamente (ver nível 5) |
| `fatal: refusing to merge unrelated histories` | Criaste o repositório no GitHub **com** README e o teu projeto local tem outro histórico | Evita-o criando o repositório vazio. Se já aconteceu, pede ajuda ao professor |
| `hint: You have divergent branches and need to specify how to reconcile them.` | Há commits novos nos dois lados e o Git não sabe como juntar | Corre `git config --global pull.rebase false` (nível 1, passo 6) e repete o `git pull` |
| `Automatic merge failed; fix conflicts and then commit the result.` ao fazer pull | Alteraste as mesmas linhas no computador e no GitHub | É um conflito. Vais aprender a resolvê-lo no [nível 4](../nivel-4-ramos/README.md) |
| `fatal: unable to read tree (...)` | Copiaste ficheiros para outra pasta em vez de clonares, e o commit que procuras não existe nesse repositório | Faz a operação no repositório onde o commit existe, ou usa `git clone` para teres o histórico completo |
| Publiquei por engano uma palavra-passe | O ficheiro foi gravado e enviado | **Muda logo a palavra-passe ou chave** (apagar o ficheiro não chega, fica no histórico) e fala com o professor |

## Resumo de comandos

| Comando | Para que serve |
| --- | --- |
| `git clone <url>` | Copia um repositório do GitHub para o computador |
| `git remote add origin <url>` | Liga o repositório local a um repositório no GitHub |
| `git remote -v` | Mostra os repositórios remotos ligados |
| `git push -u origin main` | Primeiro envio do ramo `main` para o GitHub |
| `git push` | Envia os commits locais para o GitHub |
| `git pull` | Traz e junta as alterações do GitHub |
| `git remote set-url origin <url>` | Corrige o endereço do `origin` |

## Desafio extra

1. **Perfil.** Cria um repositório com **o mesmo nome do teu utilizador** e um `README.md` lá dentro. O GitHub mostra esse README no topo do teu perfil. Apresenta-te: quem és, o que estás a aprender, os teus projetos.
2. **Fixar projetos.** No teu perfil, usa **Customize your pins** para destacar os repositórios de que mais gostas.
3. **Publicar a página.** Em *Settings → Pages* do repositório `pagina-pessoal`, escolhe publicar a partir do ramo `main`. Passado um minuto, a tua página fica na internet em `https://o-teu-utilizador.github.io/pagina-pessoal/`.

---

[← Nível anterior](../nivel-2-repositorio-local/README.md) · [Próximo nível →](../nivel-4-ramos/README.md)
