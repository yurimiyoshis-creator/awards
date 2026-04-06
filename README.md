# 📅 Calendário de Prêmios Criativos 2026

Um calendário interativo completo com 24+ prêmios globais, regionais e brasileiros de criatividade, PR, publicidade e inovação. Desenvolvido para agências criativas, departamentos de comunicação e profissionais da área criativa.

## ✨ Funcionalidades

- **Filtros dinâmicos**: Todos, Abertos agora, Prazos urgentes, Brasil, Global
- **Busca em tempo real**: Digite o nome do prêmio para filtrar
- **Dark mode**: Suporte automático a tema escuro/claro
- **Responsive**: Funciona perfeitamente em desktop, tablet e mobile
- **0 dependências**: HTML/CSS/JS puro, sem frameworks externos
- **Rápido**: Carregamento instantâneo, otimizado para Vercel

## 🚀 Como fazer deploy no Vercel

### Opção 1: Direto do Vercel (Recomendado)

1. **Crie um repositório no GitHub**
   ```bash
   git init
   git add .
   git commit -m "Initial commit: Awards Calendar 2026"
   git branch -M main
   git remote add origin https://github.com/SEU_USUARIO/awards-calendar-2026.git
   git push -u origin main
   ```

2. **Acesse [vercel.com](https://vercel.com)**
   - Faça login com GitHub
   - Clique em "New Project"
   - Selecione seu repositório
   - Configure:
     - **Framework**: Other (HTML/CSS/JS)
     - **Root Directory**: ./
   - Clique em "Deploy"

3. **Pronto!** Seu site estará live em `https://awards-calendar-2026.vercel.app` (ou seu domínio customizado)

### Opção 2: Pela linha de comando

1. **Instale o Vercel CLI**
   ```bash
   npm i -g vercel
   ```

2. **Deploy direto**
   ```bash
   vercel
   ```

3. **Siga as instruções**
   - Selecione a pasta do projeto
   - Confirme as configurações
   - Pronto!

## 📁 Estrutura do projeto

```
awards-calendar-2026/
├── index.html           # Arquivo principal (HTML/CSS/JS)
├── README.md            # Este arquivo
└── vercel.json          # Configurações do Vercel (opcional)
```

## 🔧 Configurações do Vercel (vercel.json)

Já incluído no repositório. Caso queira customizar:

```json
{
  "buildCommand": "",
  "outputDirectory": ".",
  "framework": "html"
}
```

## 📱 Browsers suportados

- Chrome/Chromium 90+
- Firefox 88+
- Safari 14+
- Edge 90+
- Mobile browsers (iOS Safari, Chrome Mobile)

## 🎨 Personalização

### Adicionar novo prêmio

Copie este bloco e ajuste:

```html
<div class="award-card" data-category="global" data-status="open">
  <div class="award-header">
    <div class="award-name">Nome do Prêmio</div>
    <div class="badges">
      <span class="badge badge-open">Aberto</span>
      <span class="badge badge-category">Categoria</span>
    </div>
  </div>
  <div class="info-row">
    <label class="label">Inscrições</label>
    <div class="value">Até XX de mês</div>
    <div class="countdown open">✓ XX dias restantes</div>
  </div>
  <div class="info-row">
    <label class="label">Cerimônia</label>
    <div class="value">Mês de 2026</div>
  </div>
  <div class="link-btn">
    <a href="https://exemplo.com" target="_blank" rel="noopener">exemplo.com</a>
  </div>
</div>
```

### Alterar cores

Edite as variáveis CSS no `<style>`:

```css
:root {
  --color-info: #0066cc;        /* Azul (links, botões ativos) */
  --color-success: #10b981;     /* Verde (aberto) */
  --color-warning: #f59e0b;     /* Amarelo (próximo) */
  --color-danger: #ef4444;      /* Vermelho (urgente/encerrado) */
}
```

## 🌙 Dark mode

Automático! Respeita as preferências do sistema operacional do usuário.

## 📊 Dados inclusos

**Prêmios globais (13)**
- Cannes Lions, The One Show, Clio Awards, D&AD, SABRE Awards, El Ojo, Epica, New York Festivals, Webby Awards, The Drum, Adeevee, PR Awards Asia-Pacific, Global SABRE

**Prêmios brasileiros (11)**
- Jatobá PR, Lion Awards Brasil, Prêmio Brasil Criativo, Prêmio Valor Inovação Brasil, FENAD, Prêmio Colunistas, Prêmio Brasileiro de Design, Prêmio Nacional de Inovação, Cassies/Effie Latin America

## ✅ Checklist pré-deploy

- [ ] `index.html` no repositório
- [ ] Repositório criado no GitHub
- [ ] Vercel conectado ao GitHub
- [ ] Deploy realizado

## 🔗 Links úteis

- [Vercel Docs](https://vercel.com/docs)
- [GitHub Pages vs Vercel](https://vercel.com/guides/github-pages)
- [Custom domains no Vercel](https://vercel.com/docs/concepts/projects/domains)

## 📝 Atualizações futuras

- [ ] API com dados em JSON
- [ ] Filtro por data específica
- [ ] Exportar calendario para iCal
- [ ] Notificações de prazos via email
- [ ] Integração com Google Calendar

## 📄 Licença

Livre para uso pessoal e comercial.

---

**Desenvolvido com ❤️ para agências criativas brasileiras**
