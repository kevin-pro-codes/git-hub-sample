# 🤝 Tutorial Prático: Fluxo Completo de Colaboração (`GitSample` + `GitCollab`)

Este guia explica a **lógica** e o **passo a passo** de como usar as duas pastas (`GitSample` e `GitCollab`) no mesmo computador para simular dois desenvolvedores trabalhando juntos no mesmo repositório do GitHub (`origin`).

---

## 🧠 A Lógica Fundamental

As duas pastas **não se comunicam diretamente** pelo disco rígido. Quem conecta as duas é o **GitHub na nuvem (`origin`)**:

```text
[ GitSample (Dev A) ]  <── push / fetch / pull ──>  ☁️ GITHUB (origin)  <── push / fetch / pull ──>  [ GitCollab (Dev B) ]
```

* **`GitSample` (Dev A):** Simula o desenvolvedor principal / Tech Lead que mantém a `main` e revisa Pull Requests.
* **`GitCollab` (Dev B):** Simula o colaborador que cria branches isoladas, desenvolve features, abre Pull Requests e resolve conflitos.

---

## 🛠️ Preparação Inicial (Nas Duas Aplicações)

Antes de começar qualquer cenário, garanta que ambas as pastas estão limpas e sincronizadas com a `main` do GitHub:

```cmd
git switch main
git pull origin main
```

*(Se houver alguma alteração solta travando a troca de branch, use `git stash` antes).*

---

## 🔄 Fluxo 1: Desenvolvimento em Branch + Pull Request + Review

### 1. No `GitCollab` (Dev B — Quem cria a feature)
**Lógica:** Nunca trabalhe direto na `main`. Crie uma branch isolada, faça seus commits, envie para o GitHub e abra o Pull Request.

```cmd
REM 1. Crie e mude para uma nova branch
git switch -c feat/nova-funcionalidade

REM 2. Faça suas alterações nos arquivos (ex: index.html, app.js) e salve

REM 3. Adicione e comite as mudanças
git add .
git commit -m "feat: implementa nova funcionalidade"

REM 4. Envie a branch para o GitHub criando o vínculo (-u)
git push -u origin feat/nova-funcionalidade

REM 5. Abra o Pull Request via GitHub CLI (ou pelo site do GitHub)
"C:\Program Files\GitHub CLI\gh.exe" pr create --title "feat: Nova funcionalidade" --body "Descrição do que foi feito"
```

---

### 2. No `GitSample` (Dev A — Quem revisa e testa)
**Lógica:** Em vez de dar `git pull` cego na `main`, use **Fetch & Observe** para baixar a branch do colega sem afetar seu trabalho atual, inspecionar as diferenças e testar localmente.

```cmd
REM 1. Baixe as novidades do GitHub sem alterar seus arquivos locais
git fetch origin

REM 2. Observe os commits e diferenças antes de rodar
git log main..origin/feat/nova-funcionalidade --oneline
git diff main..origin/feat/nova-funcionalidade

REM 3. Mude para a branch do Pull Request para testar no navegador
git switch feat/nova-funcionalidade
```

*(Abra o `index.html` no navegador e teste. Se precisar de ajustes, você pode até comitar e dar `git push origin feat/nova-funcionalidade` daqui mesmo — o PR no GitHub será atualizado automaticamente!).*

---

### 3. Aprovação, Merge e Limpeza (Nas Duas Aplicações)
**Lógica:** Depois de aprovado no GitHub (ou via `gh pr merge`), a branch `main` no GitHub avançou. Agora ambos os devs precisam atualizar suas `main` locais e apagar a branch antiga.

```cmd
REM 1. Volte para a main
git switch main

REM 2. Puxe o código mesclado do GitHub
git pull origin main

REM 3. Delete a branch local que já foi mesclada
git branch -d feat/nova-funcionalidade
```

*(No GitHub, a branch remota pode ser apagada com `git push origin --delete feat/nova-funcionalidade`, ou pelo botão "Delete branch" na página do PR).*

---

## 💥 Fluxo 2: Simulando e Resolvendo um Conflito de Merge

**Lógica:** Um conflito só acontece quando **dois desenvolvedores editam a mesma linha do mesmo arquivo** em paralelo.

### Passo 1: No `GitSample` (Dev A altera a `main` primeiro)
1. Garanta que está na `main` atualizada (`git switch main` e `git pull origin main`).
2. Edite a **linha 1** do arquivo `x.txt` (ex: escreva `Versao Dev A`).
3. Comite e envie para o GitHub:
   ```cmd
   git add x.txt
   git commit -m "feat(devA): altera linha 1 do x.txt"
   git push origin main
   ```

### Passo 2: No `GitCollab` (Dev B altera a mesma linha sem saber)
1. **Sem** dar `git pull` antes, crie uma branch:
   ```cmd
   git switch -c feat/conflito-dev-b
   ```
2. Edite a **mesma linha 1** do arquivo `x.txt` com outro texto (ex: `Versao Dev B`).
3. Comite:
   ```cmd
   git add x.txt
   git commit -m "feat(devB): altera linha 1 do x.txt"
   ```

### Passo 3: No `GitCollab` (Provocar e Resolver o Conflito)
1. Baixe as novidades da `main` e tente mesclar na sua branch:
   ```cmd
   git fetch origin
   git merge origin/main
   ```
2. O Git vai parar e avisar: `CONFLICT (content): Merge conflict in x.txt`.
3. Abra o `x.txt` no editor. Você verá os marcadores:
   ```text
   <<<<<<< HEAD
   Versao Dev B
   =======
   Versao Dev A
   >>>>>>> origin/main
   ```
4. Escolha qual versão manter (ou combine as duas), **apague as linhas `<<<<<<<`, `=======` e `>>>>>>>`**, e salve o arquivo (`Ctrl + S`).
5. Conclua o merge e envie para o GitHub:
   ```cmd
   git add x.txt
   git commit -m "merge: resolve conflito com origin/main"
   git push -u origin feat/conflito-dev-b
   ```

---

## 📋 Resumo Rápido de Comandos por Ação

| Objetivo | Comando |
| :--- | :--- |
| **Observar sem alterar arquivos** | `git fetch origin` |
| **Ver commits novos no remoto** | `git log HEAD..origin/main --oneline` |
| **Ver código alterado antes de mesclar** | `git diff HEAD..origin/main` |
| **Criar branch e mudar para ela** | `git switch -c nome-da-branch` |
| **Enviar branch e vincular ao GitHub** | `git push -u origin nome-da-branch` |
| **Criar PR pelo terminal** | `"C:\Program Files\GitHub CLI\gh.exe" pr create --title "..." --body "..."` |
| **Cancelar um merge com conflito** | `git merge --abort` |
| **Deletar branch local** | `git branch -d nome-da-branch` (ou `-D` para forçar) |
| **Deletar branch no GitHub** | `git push origin --delete nome-da-branch` |


---

## ⚡ Cola Rápida: Fluxo Completo (PR + Conflito + Merge) em 4 Passos

### 1. Criar e enviar o Pull Request (`GitCollab`)
```cmd
git switch main
git pull origin main
git switch -c feat/teste-pr
REM Edite algum arquivo (ex: x.txt)
git add .
git commit -m "feat: alteracao para PR"
git push -u origin feat/teste-pr
"C:\Program Files\GitHub CLI\gh.exe" pr create --title "feat: Teste PR" --body "Testando fluxo"
```

### 2. Provocar um conflito (`GitSample`)
Na outra pasta, altere a **mesma linha** do mesmo arquivo na `main` e envie:
```cmd
git switch main
git pull origin main
REM Edite a mesma linha do x.txt com outro texto
git add .
git commit -m "feat: alteracao conflitante na main"
git push origin main
```

### 3. Resolver o conflito na branch do PR (`GitCollab`)
```cmd
git fetch origin
git merge origin/main
REM O Git vai avisar CONFLICT in x.txt.
REM Abra o x.txt, escolha a versão, apague <<< === >>> e salve.
git add .
git commit -m "merge: resolve conflito com origin/main"
git push origin feat/teste-pr
```

### 4. Testar e fazer o Merge final (`GitSample` ou GitHub)
```cmd
REM No GitSample, baixe e teste a branch do PR:
git fetch origin
git switch feat/teste-pr

REM Depois de testar, faça o merge (no GitHub ou pelo CLI):
"C:\Program Files\GitHub CLI\gh.exe" pr merge --squash --delete-branch
```

---

## 📚 Teoria e Conceitos por Trás dos 4 Passos

### 1. Isolamento de Trabalho & Pull Request (`feat/teste-pr` -> `main`)
* **Por que sair da `main`?** A `main` representa o código estável (produção). Criar uma branch (`git switch -c feat/teste-pr`) cria uma linha do tempo paralela e segura.
* **`git push -u origin feat/teste-pr`:** O `-u` (*upstream*) cria um vínculo permanente entre a branch local e a remota, permitindo usar `git push` e `git pull` sem precisar repetir o nome da branch.
* **O que é o Pull Request (`gh pr create`)?** Não é um comando do Git, mas uma ferramenta do **GitHub**. É um pedido formal: *"Quero integrar os commits da minha branch na `main`"*, abrindo espaço para revisão de código (*Code Review*) e testes antes do merge.

### 2. Divergência de Histórico & Conflito (`GitSample` na `main`)
* **Por que o conflito acontece?** O Git consegue unir alterações automaticamente quando duas pessoas mexem em arquivos diferentes ou em linhas distantes do mesmo arquivo.
* **Quando ele trava?** Quando dois históricos **divergem** (seguem caminhos diferentes a partir de um mesmo ponto) e ambos modificam **a mesma linha do mesmo arquivo** (`x.txt`). Como o Git não sabe qual versão é a certa, ele para e pede decisão humana.

### 3. `fetch` + `merge` + Resolução de Conflito (`GitCollab`)
* **`git fetch origin` vs `git pull`:** O `fetch` apenas baixa os metadados e commits novos do servidor para o ponteiro `origin/main`, **sem tocar nos seus arquivos**. Isso permite observar antes de juntar.
* **`git merge origin/main`:** Tenta unir a `main` atualizada do servidor dentro da sua branch `feat/teste-pr`. Como houve colisão na mesma linha, o Git entra em estado de *merging* e escreve os marcadores `<<<<<<<`, `=======` e `>>>>>>>` no arquivo.
* **Resolução:** Ao apagar os marcadores, salvar, rodar `git add .` e `git commit`, você cria um **Merge Commit** (um commit com dois pais) que sela a união das duas linhas do tempo.
* **Atualização automática do PR:** Ao dar `git push origin feat/teste-pr`, o PR aberto no GitHub detecta o novo commit, remove o aviso de conflito e fica pronto para merge.

### 4. Revisão Local & Merge Final (`GitSample`)
* **`git fetch origin` + `git switch feat/teste-pr`:** Permite que o revisor baixe a branch exata do PR para o computador dele e execute/teste a aplicação localmente antes de aprovar.
* **`gh pr merge --squash --delete-branch`:**
  * **`--squash`:** Compacta todos os commits da branch do PR (incluindo correções e merges intermediários) em **1 único commit limpo** na `main`.
  * **`--delete-branch`:** Apaga a branch temporária `feat/teste-pr` após o merge, mantendo o repositório organizado.
