# Guia de Git e GitHub para Iniciantes

Este guia reúne os principais comandos e conceitos básicos de Git e GitHub para quem está começando.

## 1. Configuração inicial

1. Configure seu nome e e-mail no Git:
```bash
git config --global user.name "Seu Nome"
```
```bash
git config --global user.email "seu@email.com"
```
2. Crie um repositório local em uma pasta:
   - `git init`

3. Conecte seu repositório local a um repositório remoto no GitHub:
   - `git remote add origin https://github.com/SEU_USUARIO/NOME_REPO.git`

## 2. Fluxo básico de uso

1. Verifique o estado dos arquivos do repositório:
   - `git status`

2. Adicione arquivos à área de staging (preparar para commit):
   - `git add .`

3. Faça um commit com uma mensagem clara:
   - `git commit -m "Texto para commit"`

4. Envie suas alterações para o repositório remoto:
   - `git push origin master`

> Observação: o branch principal pode ser `master` ou `main` dependendo do repositório. Use o nome correto do branch remoto.

## 3. Trabalhando com repositórios remotos

- Clonar um repositório do GitHub para sua máquina:
  - `git clone https://github.com/SEU_USUARIO/NOME_REPO.git`

- Trazer alterações do remoto para sua cópia local:
  - `git pull origin master`

- Verificar as branches locais:
  - `git branch`

## 4. .gitignore e problemas comuns

O arquivo `.gitignore` define quais arquivos o Git deve ignorar. Se você alterar o `.gitignore` e precisar remover arquivos que já estão versionados, use:

- `git rm -r --cached .`
- `git add .`

Para validar se um arquivo está sendo ignorado:
- `git check-ignore -v path/file_name`

### Dicas para `.gitignore`

- No Windows, verifique se o arquivo está no formato UTF-8, pois arquivos em UTF-16 podem causar problemas.
- Para converter `.gitignore` para UTF-8 no PowerShell:
  - `Get-Content .gitignore | Out-File -Encoding UTF8 .gitignore_temp`
  - `Move-Item -Force .gitignore_temp .gitignore`

## 5. Conexão SSH com GitHub

Usar SSH é uma maneira segura e prática de se conectar ao GitHub sem precisar digitar sua senha a cada push/pull.

### Gerar chaves SSH

- Para chaves modernas, use `ed25519`:
  - `ssh-keygen -t ed25519 -C "seuemail@exemplo.com"`

- Para compatibilidade antiga, use `rsa`:
  - `ssh-keygen -t rsa -b 4096 -C "seuemail@exemplo.com"`

### Copiar a chave pública

- No Linux/macOS:
  - `cat ~/.ssh/id_ed25519.pub`

- No Windows CMD:
  - `type %USERPROFILE%\.ssh\id_ed25519.pub`

- No PowerShell:
  - `type $env:USERPROFILE\.ssh\id_ed25519.pub`

> Não compartilhe sua chave privada. Ela fica em `~/.ssh/id_ed25519`.

### Testar a conexão SSH com o GitHub

- `ssh -T git@github.com`

### Passos para usar SSH no GitHub

1. Gere a chave SSH no seu computador.
2. Copie o conteúdo da chave pública (`id_ed25519.pub`).
3. Cole essa chave nas configurações de SSH keys do GitHub.
4. Teste a conexão com `ssh -T git@github.com`.

## 6. Resumo de comandos principais

- `git init` — iniciar repositório local
- `git remote add origin <URL>` — conectar ao remoto
- `git add .` — preparar arquivos para commit
- `git commit -m "mensagem"` — criar commit
- `git push origin master` — enviar alterações para o remoto
- `git pull origin master` — buscar atualizações do remoto
- `git status` — ver status atual
- `git branch` — listar branches
- `git clone <URL>` — clonar repositório

## 7. Recomendações para iniciantes

- Use mensagens de commit descritivas.
- Verifique o `git status` frequentemente.
- Crie um `.gitignore` adequado ao seu projeto.
- Prefira SSH para conectividade com GitHub quando possível.

---

Com este guia, você já pode iniciar um repositório, fazer commits, conectar ao GitHub e trabalhar com arquivos ignorados e autenticação SSH.
