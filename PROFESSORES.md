# Guia para professores

Notas para quem vai usar este manual numa turma. Os tempos e as sugestões são pontos de partida: ajusta-os à tua turma.

## Preparação (uma vez)

- [ ] **Computadores.** Confirma que o Git (com Git Bash) está instalado nos computadores das aulas, ou que os alunos têm permissão para o instalar. Idealmente, instala também o VS Code.
- [ ] **Contas.** Os alunos precisam de uma conta no GitHub (nível 1). Combina com antecedência que email usam (pessoal ou institucional) e que nomes de utilizador são adequados.
- [ ] **Organização.** Este repositório vive na organização `aesa-formacao-gh`. Convida os alunos como membros, se quiseres que vejam repositórios privados da organização.
- [ ] **Repositório modelo.** Em *Settings → General* deste repositório, marca **Template repository** se quiseres que os alunos criem uma cópia própria com um clique (botão *Use this template*).
- [ ] **Etiquetas (labels).** Cria no separador *Issues → Labels* as etiquetas usadas pelos modelos de issue: `melhoria`, `erro-comum` e `pergunta`.
- [ ] **Repositório de treino do nível 5.** Cria, na organização, um repositório público `treino-colaboracao` com um ficheiro `participantes.md`:

  ```markdown
  # Participantes

  - Professor
  ```

  Boa prática: em *Settings → Rules* protege o ramo `main`, para obrigar a que as alterações entrem por pull request.

- [ ] **Ensaia tu primeiro.** Percorre os cinco níveis uma vez, como se fosses um aluno. Os comandos foram testados, mas as janelas do GitHub, do Windows e do instalador mudam com o tempo.

## Sequência e tempos sugeridos

| Nível | Tema | Tempo (estimativa) | Ponto crítico |
| --- | --- | --- | --- |
| 1 | Instalar e configurar | 45 a 90 min | Permissões nos computadores da escola |
| 2 | Repositório local | 90 min | Perceber a staging area |
| 3 | GitHub | 90 min | Autenticação na primeira vez que se faz push |
| 4 | Ramos | 90 min | Perder o medo dos conflitos |
| 5 | Colaboração | 90 a 135 min | Fork, upstream e revisão entre pares |

Não precisam de ser aulas seguidas. Funciona bem fazer um nível por semana e usar o Git no resto das aulas de programação, para criar o hábito.

## Verificação rápida

Em vez de corrigir trabalhos, pede aos alunos que te mostrem o resultado destes comandos ou páginas:

| Nível | O aluno mostra |
| --- | --- |
| 1 | `git config --global user.name` e `user.email` com os dados certos |
| 2 | `git log --oneline` com 4 ou mais commits e mensagens com sentido; `git status` limpo |
| 3 | A página do repositório no GitHub, com README formatado e os commits do nível 2 |
| 4 | O verificador do exercício a mostrar 7/7, e `git log --oneline --graph` com o merge |
| 5 | O pull request no repositório de treino e as duas revisões que deixou |

## Solução do exercício do nível 4

Depois de juntar os ramos `ana` e `rui` e resolver o conflito, o ficheiro `ementa.txt` deve estar assim:

```text
EMENTA DA CANTINA

Segunda: Arroz de pato
Terça: Frango assado
Quarta: Massa à bolonhesa
Quinta: Feijoada
Sexta: Pizza
```

## Privacidade e menores

- Alguns alunos do 12.º ano ainda são menores. Decide com eles (e, se necessário, com os encarregados de educação) o que fica público.
- Aconselha a um nome de utilizador sóbrio e profissional: vai ser visto por empresas.
- Mostra-lhes como esconder o email pessoal: em *Settings → Emails* do GitHub, *Keep my email addresses private*. Depois podem usar o email `…@users.noreply.github.com` no `git config`.
- Repositórios **Private** são uma boa opção para trabalhos de avaliação, até serem classificados.
- Lembra-lhes que **o que entra no histórico fica no histórico**: palavras-passe, tokens e dados pessoais nunca devem ser gravados.

## Computadores partilhados

Nos computadores da escola, vários alunos usam a mesma máquina. No fim de cada aula:

- Remove as credenciais do GitHub guardadas no Windows: *Painel de Controlo → Gestor de Credenciais → Credenciais do Windows*, e remove as entradas que começam por `git:https://github.com`.
- Se alguém configurou o nome e o email com `--global`, o próximo aluno herda esses dados. Ou se refaz o passo 4 do nível 1 no início de cada aula, ou se usa `--local` (por repositório) em vez de `--global`.

## Avaliação da integração

Indicadores que podes observar ao longo do ano:

- regularidade e qualidade dos commits no histórico de cada aluno;
- número de projetos no portfólio no final do ano;
- se os alunos usam o Git na PAP e na FCT por iniciativa própria;
- contributos dos alunos para este manual (issues e pull requests).

## Manter o manual vivo

- Cada turma tem a tarefa de encontrar o que não funcionou e propor melhorias (nível 5, parte 2).
- Revê os pull requests com a mesma lógica que ensinas: feedback concreto e respeitador.
- No início de cada ano, corre os níveis outra vez e atualiza as capturas de ecrã, as versões e os passos que mudaram. O GitHub altera a interface com frequência.
