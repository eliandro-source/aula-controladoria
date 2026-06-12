# 📘 Documentação de Publicação — Controladoria Financeira com IA

Documentação oficial para publicar o material **Controladoria Financeira com IA** no
**GitHub Pages**, do método BPOCLASS · BPO Class Mentor IA.

Cobre os dois caminhos: **pela interface web** (sem instalar nada) e **por linha de comando (Git)**.

---

## 1. O que é este projeto

Uma apresentação de aula em HTML, autônoma (roda só no navegador), com:

- Tela de **login** (usuário + senha) antes do conteúdo.
- 13 telas navegáveis por teclado, clique ou toque.
- Identidade visual BPOCLASS (logo transparente embutido + paleta dourada).

Por ser um único `index.html` sem dependências, é ideal para hospedar no GitHub Pages.

---

## 2. Estrutura do repositório

```
controladoria-ia/
├── index.html                  # O material (NÃO renomear — é o que o Pages publica)
├── README.md                   # Capa/descrição do repositório
├── DOCUMENTACAO.md             # Este arquivo
├── COMO_PUBLICAR_NO_GITHUB.md  # Guia rápido (versão resumida, sem terminal)
├── LICENSE                     # Aviso de uso restrito
├── .nojekyll                   # Garante que o GitHub sirva o HTML sem processar
└── .gitignore                  # Ignora arquivos locais desnecessários
```

> **Por que `.nojekyll`?** O GitHub Pages usa o Jekyll por padrão e pode ignorar pastas/arquivos
> que começam com `_`. O arquivo vazio `.nojekyll` desliga esse comportamento e serve o site "como está".
> Mantenha-o no repositório.

---

## 3. Pré-requisitos

- Uma conta no **GitHub** (gratuita): https://github.com
- Os arquivos desta pasta.
- (Apenas para o caminho via Git) o **Git** instalado: https://git-scm.com/downloads

---

## 4. Publicação pela interface web (recomendado)

Sem terminal, em ~5 minutos.

### 4.1 Criar o repositório
1. Faça login em **https://github.com**.
2. Canto superior direito: **➕ → New repository**.
3. **Repository name:** `controladoria-ia` (ou outro nome).
4. Visibilidade: **Public** (ver *Segurança*, seção 8).
5. **Create repository**.

### 4.2 Subir os arquivos
1. Na tela do repositório: **Add file → Upload files**.
2. Arraste **todos** os arquivos desta pasta (inclusive `.nojekyll`).
3. **Commit changes**.

> Se o `.nojekyll` não aparecer ao arrastar, crie-o pelo GitHub:
> **Add file → Create new file**, nome `\.nojekyll` (com o ponto), deixe vazio, **Commit**.

### 4.3 Ativar o GitHub Pages
1. **Settings → Pages**.
2. **Source:** *Deploy from a branch*.
3. **Branch:** `main` · pasta `/(root)` → **Save**.

### 4.4 Acessar
- Aguarde 1–2 min e recarregue a página de Pages.
- Aparece **“Your site is live at https://SEU-USUARIO.github.io/controladoria-ia/”**.
- Esse é o link para distribuir. ✅

---

## 5. Publicação por linha de comando (Git)

Para quem prefere o terminal.

```bash
# 1. Entre na pasta com os arquivos
cd caminho/para/github-controladoria

# 2. Inicialize o repositório
git init
git add .
git commit -m "Publica material Controladoria Financeira com IA"

# 3. Aponte para o repositório criado no GitHub (crie-o vazio antes, sem README)
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/controladoria-ia.git

# 4. Envie
git push -u origin main
```

Depois, ative o Pages em **Settings → Pages → Branch: main /(root) → Save** (passo 4.3).

---

## 6. Atualizar o material depois

**Pela web:** abra o arquivo no GitHub → ✏️ (Edit) ou **Upload files** para substituir → **Commit changes**.
A página atualiza em 1–2 min.

**Por Git:**
```bash
git add .
git commit -m "Atualiza material"
git push
```

---

## 7. Trocar usuário e senha

Edite estas linhas no `index.html` (próximas ao fim do arquivo):

```js
const ACESSO_USUARIO = "mentorado";
const ACESSO_SENHA   = "bpoclass2026";
```

Envie as credenciais aos mentorados por **canal privado** (WhatsApp, área de membros).
Nunca coloque a senha no README, no commit ou em qualquer arquivo público.

---

## 8. Segurança e distribuição

- A tela de login é um **portão visual**: controla acesso casual, não é criptografia.
- Em repositório **público**, qualquer um pode abrir o código e **ler a senha** embutida no HTML.
  Para a aula entre mentorados, isso é aceitável.
- Se precisar de sigilo real: use **repositório privado com GitHub Pages** (planos pagos do GitHub)
  ou um host com autenticação no servidor (ex.: área de membros).
- Material de **uso exclusivo dos mentorados BPOCLASS** — distribuição restrita.

---

## 9. Domínio próprio (opcional)

Para usar algo como `controladoria.seudominio.com.br`:

1. **Settings → Pages → Custom domain:** digite o domínio → **Save**.
2. No seu provedor de DNS, crie um registro **CNAME** apontando para `SEU-USUARIO.github.io`.
3. Marque **Enforce HTTPS** quando ficar disponível.

---

## 10. Solução de problemas (FAQ)

| Sintoma | Causa provável | Solução |
|---|---|---|
| Página 404 | Pages não ativado ou branch errada | Refaça o passo 4.3 (Branch `main` /root) |
| Tela em branco | Arquivo não se chama `index.html` | Renomeie o arquivo principal para `index.html` |
| Estilo "quebrado" | Jekyll processou o site | Adicione o `.nojekyll` e dê novo commit |
| Logo não aparece | Arquivo alterado/corrompido no upload | Suba novamente o `index.html` original |
| Mudança não apareceu | Cache do navegador | Atualize com `Ctrl+F5` e aguarde 2 min |
| Fontes não carregam | Sem internet no momento | O texto continua legível; fontes voltam online |

---

© BPO Class Mentor IA · Comandante Eliandro Prado · @eliandro.prado
