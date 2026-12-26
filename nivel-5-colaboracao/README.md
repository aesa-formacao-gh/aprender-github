# Nível 5: Colaboração

## Objetivos

No fim deste nível és capaz de:

- [ ] fazer um fork de um repositório e trabalhar na tua cópia
- [ ] ligar o teu fork ao repositório original (`upstream`) e mantê-lo atualizado
- [ ] abrir um pull request e responder a comentários de revisão
- [ ] resolver um conflito num pull request
- [ ] usar issues para registar tarefas, erros e ideias
- [ ] rever o pull request de um colega com feedback útil
- [ ] contribuir para este manual

## Antes de começar

Ter concluído o [nível 4](../nivel-4-ramos/README.md). Neste nível vais precisar de saber criar ramos, fazer commits, `push` e resolver conflitos.

Vais trabalhar num repositório de treino, `treino-colaboracao`, cujo endereço o teu professor indica. Tem um ficheiro `participantes.md`, onde cada pessoa vai acrescentar o seu nome.

## Conceitos

### Como se contribui para um projeto que não é teu

Num projeto de outra pessoa ou equipa, não podes enviar alterações diretamente para o repositório original. Em vez disso, segues este fluxo, que é o mesmo que se usa em muitas empresas e projetos abertos:

```text
 Repositório original (upstream)
        │  1. fork (cópia na tua conta, no GitHub)
        ▼
 O teu fork (origin) ──── 2. clone ───► O teu computador
        ▲                                     │
        │      3. push do teu ramo            │ criar ramo, editar, commit
        └─────────────────────────────────────┘
        │
        │  4. pull request: "por favor, juntem isto ao original"
        ▼
 Revisão e conversa  ──►  5. merge pelo responsável do projeto
```

- **Fork:** cópia de um repositório para a tua conta do GitHub. Podes fazer nela o que quiseres.
- **Pull request (PR):** um pedido a dizer "fiz estas alterações, queres juntá-las?". É também o sítio onde os colegas **revêem** o trabalho e comentam antes de ele entrar.
- **Issue:** uma conversa sobre uma tarefa, um erro ou uma ideia, antes ou independente de qualquer código.

Dois nomes de remotos vão aparecer:

| Nome | É... |
| --- | --- |
| `origin` | o **teu fork**, onde podes fazer push |
| `upstream` | o repositório **original**, onde só consegues ler |

> Se fores colaborador do repositório (porque o responsável te convidou), não precisas de fork: crias ramos diretamente no repositório e abres o PR a partir deles. O resto é igual.

## Passo a passo

### 1. Fazer fork

1. Abre a página do repositório `treino-colaboracao` no GitHub.
2. Clica em **Fork**, no canto superior direito.
3. Mantém as opções por defeito e clica em **Create fork**.

Ficas na tua cópia: o endereço agora é `github.com/o-teu-utilizador/treino-colaboracao`, e por baixo do nome diz *forked from …*.

### 2. Clonar o teu fork

Clona o **teu** fork (não o original):

```bash
cd ~/Desktop
git clone https://github.com/o-teu-utilizador/treino-colaboracao.git
cd treino-colaboracao
```

### 3. Ligar ao repositório original

```bash
git remote add upstream https://github.com/aesa-formacao-gh/treino-colaboracao.git
git remote -v
```

```text
origin	https://github.com/o-teu-utilizador/treino-colaboracao.git (fetch)
origin	https://github.com/o-teu-utilizador/treino-colaboracao.git (push)
upstream	https://github.com/aesa-formacao-gh/treino-colaboracao.git (fetch)
upstream	https://github.com/aesa-formacao-gh/treino-colaboracao.git (push)
```

(O endereço do `upstream` é o do repositório original que o teu professor indicou.)

### 4. Criar um ramo para a tua alteração

Nunca trabalhes diretamente no `main` do teu fork. Cria um ramo com um nome que descreva o que vais fazer:

```bash
git switch -c adicionar-o-meu-nome
```

### 5. Fazer a alteração e o commit

Abre `participantes.md`, acrescenta o teu nome no fim da lista e grava:

```text
- O Teu Nome
```

```bash
git add participantes.md
git commit -m "Adicionar o meu nome à lista de participantes"
```

### 6. Enviar o ramo para o teu fork

```bash
git push -u origin adicionar-o-meu-nome
```

### 7. Abrir o pull request

1. Vai à página do **teu fork** no GitHub. Aparece uma faixa amarela com **Compare & pull request**. Clica nela.
2. Confirma o destino: o **base repository** deve ser o original (`aesa-formacao-gh/treino-colaboracao`), com o **base** `main`. A origem (**head**) é o teu ramo.
3. Escreve um **título** curto e uma **descrição**: o que mudaste e porquê. Se existir um modelo, preenche-o.
4. Clica em **Create pull request**.

Pronto: o pull request está aberto e os colegas e o professor podem vê-lo.

### 8. Rever o pull request de um colega

Rever é ler o trabalho de outra pessoa e ajudar a melhorá-lo. É metade do que se faz numa equipa.

1. Abre um pull request de um colega e clica no separador **Files changed**.
2. Passa o rato por cima de uma linha e clica no **+** azul para deixar um comentário nessa linha.
3. Quando terminares, clica em **Review changes** e escolhe:
   - **Comment**: só comentários, sem decisão;
   - **Approve**: está bom para entrar;
   - **Request changes**: é preciso mudar algo antes.

**Como dar bom feedback:**

- Sê **concreto**: diz que linha e porquê.
- Começa pelo que está bem.
- Faz **perguntas** em vez de ordens: "Podemos usar o mesmo formato que os outros nomes?"
- Critica o **código**, não a pessoa.

**Como receber feedback:** agradece, responde, e se concordares faz a correção no **mesmo ramo**, com um novo commit e `git push`. O pull request atualiza-se sozinho.

### 9. Resolver um conflito no pull request

Quando várias pessoas acrescentam uma linha no fim do mesmo ficheiro, o Git não sabe a ordem e dá conflito. No pull request podes ver:

```text
This branch has conflicts that must be resolved
```

Para resolver, atualiza o teu ramo com o que entretanto entrou no original:

```bash
git switch main
git fetch upstream
git merge upstream/main
git switch adicionar-o-meu-nome
git merge main
```

```text
Auto-merging participantes.md
CONFLICT (content): Merge conflict in participantes.md
Automatic merge failed; fix conflicts and then commit the result.
```

Resolve o conflito como aprendeste no nível 4: abre o ficheiro, **mantém as duas linhas** (a tua e a dos colegas), apaga as marcas `<<<<<<<`, `=======` e `>>>>>>>`, depois:

```bash
git add participantes.md
git commit -m "Resolver conflito com as alterações do main"
git push
```

O pull request atualiza-se e o aviso desaparece.

### 10. Depois do merge: sincronizar o fork

Quando o teu pull request for aceite, o original tem as tuas alterações mas o teu fork não. Atualiza-o:

**No GitHub:** na página do teu fork, clica em **Sync fork** e depois em **Update branch**.

**No terminal:**

```bash
git switch main
git fetch upstream
git merge upstream/main
git push origin main
```

```text
From https://github.com/aesa-formacao-gh/treino-colaboracao
 * [new branch]      main       -> upstream/main
Updating 2c1bf7f..b7d4bb6
Fast-forward
 participantes.md | 1 +
 1 file changed, 1 insertion(+)
```

Apaga o ramo que já cumpriu a sua função:

```bash
git branch -d adicionar-o-meu-nome
git push origin --delete adicionar-o-meu-nome
```

> **Hábito a criar:** antes de começares qualquer alteração nova, sincroniza o fork e cria o ramo a partir de um `main` atualizado.

### 11. Usar issues

Uma **issue** é uma conversa à volta de um problema ou ideia. Para criar uma:

1. No separador **Issues** do repositório, clica em **New issue**.
2. Escreve um título claro (por exemplo, "O nível 2 diz `git add` mas devia dizer `git commit`") e explica o problema: onde está, o que esperavas, o que aconteceu.
3. Clica em **Submit new issue**.

Para ligar um pull request a uma issue, escreve na descrição do PR `Closes #12` (com o número da issue). Quando o PR for aceite, a issue fecha-se sozinha.

## Exercício

**Parte 1: no repositório de treino.** Segue os passos 1 a 7 com o `treino-colaboracao`: fork, clone, ramo, acrescenta o teu nome, push e pull request. Depois revê o pull request de **dois** colegas (passo 8). Se aparecer um conflito, resolve-o (passo 9).

**Parte 2: neste manual (exercício final).** Contribui para o `aprender-github`:

1. Lê o [guia para contribuir](../CONTRIBUTING.md).
2. Procura algo que possas melhorar: um erro de escrita, uma explicação confusa, um erro comum que encontraste e não está na tabela, um exercício que não funcionou.
3. Abre uma **issue** a descrever o que vais fazer.
4. Faz o fork, cria um ramo, faz a alteração e abre um pull request que referencie a issue (`Closes #n`).
5. Responde aos comentários de revisão, se os houver.

**Como verificar:**

- **Parte 1:** o teu nome está em `participantes.md` do repositório original, e deixaste pelo menos 2 revisões em pull requests de colegas.
- **Parte 2:** o teu pull request aparece na lista de pull requests do `aprender-github`, ligado a uma issue, e recebeu pelo menos uma revisão.

## Erros comuns

| Erro ou mensagem | Causa | Solução |
| --- | --- | --- |
| `remote: Permission to ... denied to ...` / `403` ao fazer push | Estás a tentar fazer push para o repositório original, onde não tens permissão | Faz push para o **teu fork** (`origin`). Confirma com `git remote -v` |
| O pull request vai para o repositório ou ramo errado | Escolheste mal o **base** ao abrir o PR | Fecha o PR e abre outro com o destino certo |
| O PR tem alterações que não fizeste (muitos ficheiros diferentes) | O teu ramo não foi criado a partir de um `main` atualizado, ou foi alterado o fim de linha de ficheiros | Antes de abrir o PR, vê o separador **Files changed**. Pede ajuda ao professor se vires ficheiros que não tocaste |
| `This branch has conflicts that must be resolved` | O original mudou as mesmas linhas entretanto | Segue o passo 9 |
| `error: remote upstream already exists.` | Já tinhas adicionado o `upstream` | Confirma com `git remote -v`. Se o endereço estiver errado: `git remote set-url upstream <endereço>` |
| `merge: upstream/main - not something we can merge` | Ainda não fizeste `git fetch upstream` | Corre `git fetch upstream` e repete |
| Fiz as alterações diretamente no `main` do meu fork | Esqueceste-te de criar um ramo | Cria o ramo com as alterações (`git switch -c novo-ramo`), depois repõe o `main` com o do original. Pede ajuda ao professor |
| Alterei o ficheiro depois de abrir o PR e a alteração não aparece | Não fizeste `push` do novo commit | Faz `git push` no mesmo ramo: o PR atualiza-se sozinho |
| Comentário de revisão confuso ou duro | Feedback mal formulado | Responde com educação e pede um exemplo. E lembra-te disto quando fores tu a rever |

## Resumo de comandos

| Comando | Para que serve |
| --- | --- |
| `git remote add upstream <url>` | Liga o teu fork ao repositório original |
| `git fetch upstream` | Traz as novidades do original, sem as juntar ainda |
| `git merge upstream/main` | Junta as novidades do original ao teu ramo atual |
| `git push -u origin <ramo>` | Envia o ramo para o teu fork |
| `git push origin --delete <ramo>` | Apaga um ramo do teu fork |

## Desafio extra

Ir mais longe, para quem terminou tudo:

1. **Sinalizar o trabalho.** Abre uma issue no repositório do manual com a etiqueta `pergunta` e vê o que aparece.
2. **Projetos.** Experimenta o separador **Projects** do GitHub para organizares tarefas num quadro (Por fazer, A fazer, Feito).
3. **Automatizar.** Descobre o que são **GitHub Actions** e vê um exemplo simples que corre automaticamente quando fazes push.
4. **Reescrever a história.** Pesquisa o que faz o `git rebase` e quando é preferível ao `merge`. Fica fora dos cinco níveis, mas é uma ótima próxima etapa.

---

[← Nível anterior](../nivel-4-ramos/README.md)
