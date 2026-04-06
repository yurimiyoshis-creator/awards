# 🚀 Guia Completo: Deploy no GitHub + Vercel

## Passo 1: Preparar o repositório GitHub

### 1.1 Criar repositório no GitHub

1. Acesse [github.com](https://github.com)
2. Faça login na sua conta
3. Clique no **+** (canto superior direito) → **New repository**
4. Preencha:
   - **Repository name**: `awards-calendar-2026`
   - **Description**: `📅 Calendário de Prêmios Criativos 2026`
   - **Public** (importante para Vercel encontrar)
   - ✓ Não inicialize com README (já temos um)
5. Clique em **Create repository**

### 1.2 Fazer upload dos arquivos

**Opção A: Pela interface web (mais fácil)**

1. Na página do repositório, clique em **Add file** → **Upload files**
2. Arraste estes 4 arquivos:
   - `index.html`
   - `README.md`
   - `vercel.json`
   - `.gitignore`
3. Clique em **Commit changes**

**Opção B: Pela linha de comando (mais profissional)**

```bash
# Navegue até a pasta do projeto
cd /caminho/para/seu/projeto

# Inicialize o git
git init

# Adicione todos os arquivos
git add .

# Crie o primeiro commit
git commit -m "Initial commit: Awards Calendar 2026"

# Renomeie a branch para 'main' (se necessário)
git branch -M main

# Adicione o repositório remoto (substitua USUARIO pela sua conta GitHub)
git remote add origin https://github.com/USUARIO/awards-calendar-2026.git

# Envie para o GitHub
git push -u origin main
```

---

## Passo 2: Deploy no Vercel

### 2.1 Conectar Vercel com GitHub

1. Acesse [vercel.com](https://vercel.com)
2. Clique em **Sign in** → **Continue with GitHub**
3. Autorize Vercel no GitHub

### 2.2 Criar projeto no Vercel

1. Na dashboard do Vercel, clique em **Add New...** → **Project**
2. Selecione **Import Git Repository**
3. Cole a URL do seu repositório:
   ```
   https://github.com/USUARIO/awards-calendar-2026
   ```
4. Clique em **Continue**

### 2.3 Configurar o projeto

Na página de configuração:

- **Project Name**: `awards-calendar-2026` (ou seu nome preferido)
- **Framework**: `Other` (porque é HTML puro)
- **Root Directory**: `./` (deixe em branco)
- **Build Command**: deixe vazio (já configurado em vercel.json)
- **Output Directory**: deixe vazio

5. Clique em **Deploy**

### ✅ Pronto!

Seu site estará disponível em:
```
https://awards-calendar-2026.vercel.app
```

Ou em um domínio customizado (você pode configurar depois).

---

## Passo 3: Customizar seu domínio (opcional)

### 3.1 Domínio gratuito com Vercel

Se você tiver um domínio próprio:

1. Na dashboard do Vercel, vá ao seu projeto
2. Clique em **Settings** → **Domains**
3. Adicione seu domínio
4. Siga as instruções para apontar os registros DNS

### 3.2 Domínio .vercel.app (padrão)

Já vem automaticamente e funciona perfeitamente para uso interno/profissional.

---

## Passo 4: Depois do Deploy

### 4.1 Fazer atualizações

Qualquer mudança que você fazer nos arquivos e fazer push para o GitHub, o Vercel faz deploy **automaticamente** em segundos.

```bash
# Editar algum arquivo localmente, depois:
git add .
git commit -m "Descrição da mudança"
git push
# 🚀 Vercel detecta e faz deploy automaticamente!
```

### 4.2 Adicionar novos prêmios

1. Edite o arquivo `index.html` localmente
2. Procure por `<div class="award-card"...`
3. Copie um bloco inteiro e modifique:
   - Nome do prêmio
   - Data de inscrição
   - Dias restantes
   - URL do site
4. Salve, faça commit e push:

```bash
git add index.html
git commit -m "Add: Novo prêmio XYZ"
git push
```

---

## Estrutura final de arquivos

```
awards-calendar-2026/
├── index.html           # Seu calendário (31KB)
├── README.md            # Documentação
├── vercel.json          # Configurações Vercel
└── .gitignore           # O que ignorar no git
```

---

## Troubleshooting

### Problema: "Repositório não encontrado"
- ✓ Certifique-se de que é público (não privado)
- ✓ Copie a URL HTTPS, não SSH

### Problema: Vercel não detecta repositório
- ✓ Aguarde 30 segundos e recarregue
- ✓ Verifique se a connection no GitHub está ativa (Settings → Applications)

### Problema: Página branca no Vercel
- ✓ Verifique o console (F12 → Console)
- ✓ Confirme que `index.html` está na raiz do repositório
- ✓ Verifique o Build Log no Vercel (Settings → Build & Development)

### Problema: Dark mode não funciona
- ✓ Abra DevTools (F12)
- ✓ Verifique se há erros no Console
- ✓ Teste em navegação privada

---

## Dicas extras

### 🔄 Sincronizar com Vercel

Se você editar pelo GitHub web direto:

```bash
# Na sua máquina, puxe as últimas mudanças
git pull origin main
```

### 📱 Testar em mobile

1. No Vercel, você vê um QR code na página do projeto
2. Escaneia com seu telefone
3. Testa o site em mobile

### 🔒 Segurança

- Vercel gera HTTPS automaticamente (🔒 seguro)
- Cache otimizado em CDN global
- Headers de segurança já configurados no `vercel.json`

### 📊 Analytics

Você pode ativar no Vercel (Settings → Analytics) para ver:
- Visitantes
- Performance
- Países que acessam

---

## Próximos passos

1. ✅ Deploy feito? Parabéns! 🎉
2. Compartilhe o link: `https://awards-calendar-2026.vercel.app`
3. Use em apresentações internas da Approach
4. Adicione novos prêmios conforme aparecem
5. Considere fazer um tweet/LinkedIn com o link

---

## Suporte

Se tiver dúvidas:

**GitHub**: [github.com/help](https://github.com/help)
**Vercel**: [vercel.com/docs](https://vercel.com/docs)
**HTML/CSS/JS**: [MDN Web Docs](https://developer.mozilla.org)

---

**Criado para maximizar a participação da Approach em prêmios criativos de 2026**
