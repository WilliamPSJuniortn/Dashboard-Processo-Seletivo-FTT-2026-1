# 🚀 Guia Completo de Publicação

Este documento contém instruções passo a passo para publicar o dashboard FTT 2026/1 de forma permanente na internet.

---

## 📋 Pré-requisitos

- Conta em uma das plataformas (GitHub, Vercel ou Netlify)
- Navegador web moderno
- Conexão com internet

---

## ✅ Opção 1: GitHub Pages (Recomendado)

**Vantagens:**
- Completamente gratuito
- Domínio permanente (`seu-usuario.github.io/ftt-seletivo-2026`)
- Integrado com Git
- Histórico de versões

### Passo 1: Criar Repositório no GitHub

1. Acesse [github.com](https://github.com) e faça login
2. Clique no ícone **+** no canto superior direito
3. Selecione **New repository**
4. Preencha os dados:
   - **Repository name:** `ftt-seletivo-2026`
   - **Description:** "Dashboard Processo Seletivo FTT 2026/1"
   - **Public** (deixe marcado)
   - Não inicialize com README (já temos um)
5. Clique em **Create repository**

### Passo 2: Fazer Upload dos Arquivos

**Opção A: Via GitHub Web (Mais Fácil)**

1. Na página do repositório, clique em **Add file** → **Upload files**
2. Arraste os arquivos ou clique para selecionar:
   - `index.html`
   - `alunos.json`
   - `README.md`
   - `.gitignore`
   - `package.json`
3. Clique em **Commit changes**

**Opção B: Via Git (Mais Profissional)**

```bash
# Clone o repositório (substitua SEU_USUARIO)
git clone https://github.com/SEU_USUARIO/ftt-seletivo-2026.git
cd ftt-seletivo-2026

# Copie os arquivos do projeto para esta pasta
# (index.html, alunos.json, README.md, .gitignore, package.json)

# Faça commit e push
git add .
git commit -m "Initial commit: FTT 2026/1 Dashboard"
git push origin main
```

### Passo 3: Ativar GitHub Pages

1. No repositório, clique em **Settings**
2. Na barra lateral, clique em **Pages**
3. Em "Build and deployment":
   - **Source:** Selecione "Deploy from a branch"
   - **Branch:** Selecione `main` e `/root`
   - Clique em **Save**
4. Aguarde 1-2 minutos
5. Seu site estará em: **`https://SEU_USUARIO.github.io/ftt-seletivo-2026`**

---

## 🎯 Opção 2: Vercel (Mais Rápido)

**Vantagens:**
- Deploy em segundos
- Domínio automático muito bonito
- Integração com GitHub automática
- CDN global rápido

### Passo 1: Conectar GitHub ao Vercel

1. Acesse [vercel.com](https://vercel.com)
2. Clique em **Sign Up** (ou faça login se já tem conta)
3. Escolha **Continue with GitHub**
4. Autorize o Vercel a acessar seus repositórios

### Passo 2: Importar Projeto

1. Clique em **Add New...** → **Project**
2. Procure por `ftt-seletivo-2026` na lista
3. Clique em **Import**
4. Deixe as configurações padrão (já estão corretas)
5. Clique em **Deploy**
6. Aguarde o deploy terminar (geralmente 30 segundos)

### Passo 3: Acessar o Site

- URL padrão: `https://ftt-seletivo-2026.vercel.app`
- Você pode customizar o domínio em **Settings** → **Domains**

---

## 🎨 Opção 3: Netlify (Mais Simples)

**Vantagens:**
- Interface muito intuitiva
- Deploy por drag-and-drop
- Domínio automático
- Suporte excelente

### Passo 1: Fazer Upload Direto

1. Acesse [netlify.com](https://netlify.com)
2. Clique em **Add new site** → **Deploy manually**
3. Arraste a pasta `ftt-seletivo-2026` para a área de upload
4. Aguarde o upload terminar
5. Seu site estará em: `https://[nome-aleatorio].netlify.app`

### Passo 2: Customizar Domínio (Opcional)

1. Clique em **Site settings**
2. Vá para **Domain management**
3. Clique em **Change site name**
4. Digite um nome (ex: `ftt-seletivo-2026`)
5. Seu site estará em: `https://ftt-seletivo-2026.netlify.app`

### Passo 3: Conectar GitHub (Opcional)

Para atualizações automáticas:

1. Clique em **Site settings** → **Build & deploy**
2. Clique em **Link site to Git**
3. Escolha GitHub e autorize
4. Selecione o repositório `ftt-seletivo-2026`
5. Clique em **Deploy site**

Agora, toda vez que você fizer push para GitHub, o site será atualizado automaticamente!

---

## 📊 Comparação das Opções

| Aspecto | GitHub Pages | Vercel | Netlify |
|---------|--------------|--------|---------|
| **Custo** | Gratuito | Gratuito | Gratuito |
| **Facilidade** | Média | Fácil | Muito Fácil |
| **Velocidade** | Rápido | Muito Rápido | Rápido |
| **Domínio** | github.io | vercel.app | netlify.app |
| **Customização** | Média | Alta | Alta |
| **Atualizações** | Manual/Git | Automática | Automática |

**Recomendação:** Se quer simplicidade → **Netlify**. Se quer profissionalismo → **GitHub Pages**. Se quer velocidade → **Vercel**.

---

## 🔄 Atualizar os Dados

Se precisar atualizar a lista de candidatos:

1. Edite o arquivo `alunos.json` com os novos dados
2. Faça commit e push (se usar Git)
3. O site será atualizado automaticamente em segundos

**Estrutura do JSON:**
```json
[
  {
    "id": 1,
    "nome": "Nome do Aluno",
    "curso": "Engenharia de Software",
    "periodo": "6º",
    "campus": "Anápolis",
    "classificacao": 1,
    "score": 125,
    "autoavaliacao": 4,
    "github": "https://github.com/usuario",
    "github_repos": 42,
    "github_repos_content": 41,
    "portfolio": "https://portfolio.com",
    "linkedin": "https://linkedin.com/in/usuario",
    "tecnologias": "Git/Github;HTML/CSS;JavaScript",
    "areas_interesse": "Desenvolvimento Backend;Desenvolvimento Frontend",
    "participou_ftt": true,
    "tem_notebook": "Sim",
    "detalhes": "..."
  }
]
```

---

## 🎨 Customizar o Site

### Mudar Cores

Edite o `index.html` e procure por:
```css
:root {
  --c1: #1a6e3c;      /* Verde - Nível 1 */
  --c2: #4caf50;      /* Verde claro - Nível 2 */
  --c3: #f9c74f;      /* Amarelo - Nível 3 */
  --c4: #f77f00;      /* Laranja - Nível 4 */
  --c5: #d62828;      /* Vermelho - Nível 5 */
  --bg: #0f1117;      /* Fundo escuro */
  --text: #e8eaf6;    /* Texto claro */
}
```

### Mudar Título

Procure por `<title>` e `<h1>` no `index.html` e edite conforme necessário.

### Mudar Descrição

Procure por `<p>` dentro de `<header>` e atualize o texto.

---

## 🐛 Solução de Problemas

### Site não carrega os dados

- Verifique se `alunos.json` está no mesmo diretório que `index.html`
- Verifique o console do navegador (F12) para erros
- Certifique-se de que o JSON é válido (use [jsonlint.com](https://jsonlint.com))

### Gráficos não aparecem

- Verifique a conexão com a internet (Chart.js é carregado via CDN)
- Limpe o cache do navegador (Ctrl+Shift+Delete)
- Tente em outro navegador

### Filtros não funcionam

- Verifique se JavaScript está habilitado
- Abra o console (F12) e procure por erros
- Tente recarregar a página (Ctrl+F5)

---

## 📞 Suporte

Para dúvidas sobre publicação:
- **GitHub Pages:** [docs.github.com/pages](https://docs.github.com/pages)
- **Vercel:** [vercel.com/docs](https://vercel.com/docs)
- **Netlify:** [docs.netlify.com](https://docs.netlify.com)

---

**Pronto! Seu site está no ar! 🎉**
