# 🚀 Como publicar no GitHub Pages — passo a passo

Guia sem terminal, feito para você publicar o material em poucos minutos.
Ao final, você terá um link público (ex.: `https://seu-usuario.github.io/controladoria-ia/`)
para enviar aos mentorados.

---

## ✅ Antes de começar

Você vai precisar dos arquivos desta pasta:

- `index.html` — o material (precisa ter exatamente esse nome)
- `README.md` — descrição do repositório (opcional, mas recomendado)

> ⚠️ **Importante:** repositório **público** deixa o código visível, incluindo a senha do material.
> Para a aula entre mentorados isso é aceitável. Se precisar de sigilo real, use a **Opção B**.

---

## 🅰️ OPÇÃO A — Repositório novo (recomendado)

### 1. Crie o repositório
1. Acesse **https://github.com** e faça login.
2. Clique em **+** (canto superior direito) → **New repository**.
3. Em **Repository name**, escreva algo como `controladoria-ia`.
4. Marque **Public**.
5. Clique em **Create repository**.

### 2. Suba os arquivos
1. Na página do repositório, clique em **“uploading an existing file”**
   (ou **Add file → Upload files**).
2. Arraste o `index.html` e o `README.md` para a área de upload.
3. Em baixo, clique em **Commit changes**.

### 3. Ative o GitHub Pages
1. No repositório, vá em **Settings** (engrenagem no topo).
2. No menu lateral, clique em **Pages**.
3. Em **Source**, selecione **Deploy from a branch**.
4. Em **Branch**, escolha **main** e a pasta **/ (root)** → **Save**.

### 4. Pegue o link
- Aguarde **1 a 2 minutos** e atualize a página de Pages.
- O GitHub mostra: **“Your site is live at …”**
- Esse é o link para enviar aos mentorados. Pronto. ✅

---

## 🅱️ OPÇÃO B — Dentro do hub que você já tem

Se quiser publicar junto do seu hub atual (`eliandro-source.github.io/claude-alunos`):

1. Acesse o repositório **`claude-alunos`** no seu GitHub.
2. Clique em **Add file → Upload files**.
3. Suba o `index.html` **renomeado** para algo como `controladoria.html`
   (assim não substitui a página inicial do hub).
4. **Commit changes**.
5. O material fica acessível em:
   `https://eliandro-source.github.io/claude-alunos/controladoria.html`

> Dica: depois é só adicionar esse link como um card de produto dentro do hub.

---

## 🔁 Como atualizar o material depois

1. Abra o repositório no GitHub.
2. Clique no arquivo (`index.html` ou `controladoria.html`).
3. Clique no **lápis** (Edit) — ou em **Add file → Upload files** para substituir.
4. Cole/suba a nova versão → **Commit changes**.
5. A página atualiza sozinha em 1–2 minutos.

---

## 🔑 Trocar usuário e senha

Antes de subir (ou editando direto no GitHub), altere estas linhas no `index.html`:

```js
const ACESSO_USUARIO = "mentorado";
const ACESSO_SENHA   = "bpoclass2026";
```

Envie as credenciais aos mentorados por um canal separado (WhatsApp, área de membros) —
nunca no README nem em mensagem pública.

---

© BPO Class Mentor IA · Comandante Eliandro Prado
