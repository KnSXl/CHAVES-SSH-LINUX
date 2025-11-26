# CHAVES-SSH-LINUX

Guia rápido para criar e usar chaves SSH no WSL e clonar repositórios do GitHub.

### VERIFICAR SE EXISTEM CHAVES SSH NO WSL

```bash
ls -la ~/.ssh
```

### CRIAR UMA NOVA CHAVE SSH

```bash
ssh-keygen -t ed25519 -C "seu-email@exemplo.com"
```

**Parâmetros:**

* **-t** → tipo da chave (ed25519 é a opção mais moderna e segura)
* **-C** → comentário para identificar a chave (geralmente seu e-mail)

Esse comando gera duas chaves:

* **privada** → `id_ed25519` (não compartilhe)
* **pública** → `id_ed25519.pub` (é a que será adicionada ao GitHub)

## USAR A CHAVE SSH NO GITHUB

### VERIFICAR O CONTEÚDO DA CHAVE PÚBLICA

```bash
cat ~/.ssh/id_ed25519.pub
```

Copie **todo o conteúdo exibido**.

### ADICIONAR A CHAVE NO GITHUB

1. Acesse: **Settings → SSH and GPH Keys → New SSH Key**
2. Cole a chave pública que você copiou.
3. Salve.

### TESTAR A CONEXÃO SSH COM O GITHUB

```bash
ssh -T git@github.com
```

No primeiro uso, digite **yes** para confirmar a conexão.

**Resposta esperada (OK):**

```
Hi <seu-username>! You've successfully authenticated...
```

**Se der erro:**

```
Permission denied (publickey)
```

Possíveis causas:

* chave privada não encontrada
* chave pública não foi adicionada ao GitHub
* permissões incorretas na pasta **~/.ssh**

---

### CLONAR REPOSITÓRIO USANDO SSH

```bash
git clone git@github.com:<usuario>/NOME_DO_REPOSITORIO.git
```
