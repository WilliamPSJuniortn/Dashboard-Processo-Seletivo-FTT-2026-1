# FTT 2026/1 — Dashboard Processo Seletivo

Dashboard interativo para visualização e análise da classificação de candidatos do Processo Seletivo 2026/1 da Fábrica de Tecnologias Turing.

## 📊 Características

- **Classificação automática** de 118 candidatos em 5 níveis (1 = Muito Experiente, 5 = Sem Experiência)
- **Gráficos interativos** com distribuição por nível, curso e presença digital
- **Tabela filtrada e ordenável** com busca por nome, nível, curso, período e presença no GitHub
- **Modal de detalhes** com informações completas de cada candidato
- **Design moderno e responsivo** com tema escuro profissional
- **100% estático** — funciona sem servidor, apenas com HTML, CSS e JavaScript

## 🚀 Como Publicar

### Opção 1: GitHub Pages (Recomendado - Gratuito e Permanente)

1. **Crie um repositório no GitHub:**
   - Acesse [github.com/new](https://github.com/new)
   - Nome: `ftt-seletivo-2026` (ou outro nome de sua preferência)
   - Descrição: "Dashboard Processo Seletivo FTT 2026/1"
   - Deixe como público
   - Clique em "Create repository"

2. **Faça upload dos arquivos:**
   ```bash
   cd ftt-seletivo-2026
   git init
   git add .
   git commit -m "Initial commit: FTT 2026/1 Dashboard"
   git branch -M main
   git remote add origin https://github.com/SEU_USUARIO/ftt-seletivo-2026.git
   git push -u origin main
   ```

3. **Ative GitHub Pages:**
   - Vá para Settings → Pages
   - Em "Source", selecione "Deploy from a branch"
   - Escolha a branch `main` e a pasta `/root`
   - Clique em "Save"
   - Seu site estará disponível em: `https://SEU_USUARIO.github.io/ftt-seletivo-2026`

### Opção 2: Vercel (Gratuito e Muito Rápido)

1. Acesse [vercel.com](https://vercel.com)
2. Clique em "New Project"
3. Conecte seu repositório GitHub (ou faça upload direto)
4. Clique em "Deploy"
5. Seu site estará pronto em minutos com URL como: `https://ftt-seletivo-2026.vercel.app`

### Opção 3: Netlify (Gratuito e Fácil)

1. Acesse [netlify.com](https://netlify.com)
2. Clique em "Add new site" → "Deploy manually"
3. Arraste a pasta `ftt-seletivo-2026` para fazer upload
4. Seu site estará pronto em: `https://ftt-seletivo-2026.netlify.app`

## 📁 Estrutura de Arquivos

```
ftt-seletivo-2026/
├── index.html          # Página principal (HTML + CSS + JavaScript)
├── alunos.json         # Dados dos candidatos em JSON
├── README.md           # Este arquivo
└── .gitignore          # (Opcional) Arquivo para Git
```

## 🔧 Modificações Futuras

Se precisar atualizar os dados dos candidatos:

1. Atualize o arquivo `alunos.json` com os novos dados
2. Faça commit e push (se estiver usando Git)
3. O site será atualizado automaticamente em segundos

## 📊 Critérios de Classificação

| Nível | Descrição | Critérios |
|-------|-----------|-----------|
| **1** | Muito Experiente | GitHub ativo com projetos + portfólio hospedado + LinkedIn |
| **2** | Experiente | GitHub com projetos + LinkedIn ou portfólio básico |
| **3** | Intermediário | GitHub básico ou várias tecnologias + LinkedIn |
| **4** | Iniciante c/ Presença | Tem GitHub ou LinkedIn, mas pouco conteúdo |
| **5** | Sem Experiência | Sem GitHub, sem portfólio, sem LinkedIn |

## 🎨 Customização

### Cores
Edite as variáveis CSS no início do `index.html`:
```css
:root {
  --c1: #1a6e3c;      /* Cor nível 1 */
  --c2: #4caf50;      /* Cor nível 2 */
  --c3: #f9c74f;      /* Cor nível 3 */
  --c4: #f77f00;      /* Cor nível 4 */
  --c5: #d62828;      /* Cor nível 5 */
  --bg: #0f1117;      /* Fundo */
  --text: #e8eaf6;    /* Texto */
}
```

### Título e Descrição
Edite o `<title>` e o conteúdo do `<header>` no `index.html`.

## 📱 Compatibilidade

- ✅ Chrome, Firefox, Safari, Edge (últimas versões)
- ✅ Mobile (responsivo)
- ✅ Sem dependências externas (apenas Chart.js via CDN)

## 📝 Licença

Este projeto é fornecido como está para uso interno da Fábrica de Tecnologias Turing.

---

**Dúvidas?** Entre em contato com a equipe de seleção da FTT.
