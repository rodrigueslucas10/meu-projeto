# 🚀 Instruções para Publicar no GitHub

## Passo 1: Criar Repositório no GitHub

1. Acesse [GitHub](https://github.com)
2. Faça login na sua conta
3. Clique no botão **"+"** no canto superior direito
4. Selecione **"New repository"**
5. Preencha os dados:
   - **Repository name**: `sistema-rh-vagas` (ou o nome que preferir)
   - **Description**: "Sistema de Solicitação de Vagas com Análise de ROI"
   - Marque: ✅ **Public** (ou Private se preferir)
   - Marque: ✅ **Add a README file** (opcional, pois já temos um)
6. Clique em **"Create repository"**

## Passo 2: Preparar os Arquivos

Você tem 4 arquivos para fazer upload:

1. **index.html** - Arquivo principal do sistema
2. **sistema-rh-vagas.html** - Cópia do arquivo principal
3. **README.md** - Documentação completa
4. **.gitignore** - Configuração do Git

## Passo 3: Upload via Interface Web (Mais Fácil)

### Opção A: Upload Direto

1. No seu novo repositório, clique em **"Add file"** → **"Upload files"**
2. Arraste os 4 arquivos para a área de upload
3. Adicione uma mensagem de commit: "Initial commit - Sistema de RH"
4. Clique em **"Commit changes"**

### Opção B: Via GitHub Desktop

1. Baixe e instale o [GitHub Desktop](https://desktop.github.com/)
2. Clone o repositório criado
3. Copie os 4 arquivos para a pasta do repositório
4. No GitHub Desktop, escreva uma mensagem de commit
5. Clique em **"Commit to main"**
6. Clique em **"Push origin"**

### Opção C: Via Git Command Line

```bash
# Clone o repositório
git clone https://github.com/SEU-USUARIO/sistema-rh-vagas.git
cd sistema-rh-vagas

# Adicione os arquivos
# (copie os 4 arquivos para esta pasta primeiro)

# Adicione ao Git
git add .

# Faça o commit
git commit -m "Initial commit - Sistema de RH com análise de ROI"

# Envie para o GitHub
git push origin main
```

## Passo 4: Ativar GitHub Pages

1. No seu repositório, clique em **"Settings"** (Configurações)
2. No menu lateral esquerdo, clique em **"Pages"**
3. Em **"Source"**, selecione **"Deploy from a branch"**
4. Em **"Branch"**, selecione **"main"** e pasta **"/ (root)"**
5. Clique em **"Save"**
6. Aguarde alguns minutos

## Passo 5: Acessar o Sistema

Após alguns minutos, seu sistema estará disponível em:

```
https://SEU-USUARIO.github.io/sistema-rh-vagas/
```

Substitua `SEU-USUARIO` pelo seu nome de usuário do GitHub.

## 📝 Exemplo Completo

Se seu usuário é `joaosilva` e o repositório é `sistema-rh-vagas`:

**URL do Repositório:**
```
https://github.com/joaosilva/sistema-rh-vagas
```

**URL do Sistema (GitHub Pages):**
```
https://joaosilva.github.io/sistema-rh-vagas/
```

## 🔄 Atualizações Futuras

Para atualizar o sistema:

1. Edite os arquivos localmente
2. Faça upload das alterações (ou use Git)
3. GitHub Pages atualiza automaticamente em alguns minutos

## ✅ Checklist

- [ ] Repositório criado no GitHub
- [ ] Arquivos enviados (index.html, sistema-rh-vagas.html, README.md, .gitignore)
- [ ] GitHub Pages ativado
- [ ] Sistema acessível via URL
- [ ] README.md visualizado corretamente
- [ ] Testado em navegador

## 🎯 Dicas

1. **Nome do arquivo**: Use `index.html` como arquivo principal para que abra automaticamente
2. **README.md**: Será exibido automaticamente na página do repositório
3. **Atualizações**: Qualquer alteração nos arquivos será refletida no site em alguns minutos
4. **Compartilhamento**: Compartilhe a URL do GitHub Pages com sua equipe

## 🆘 Problemas Comuns

### Página 404 após ativar GitHub Pages
- **Solução**: Aguarde 5-10 minutos. O GitHub Pages leva um tempo para processar

### Página não carrega corretamente
- **Solução**: Verifique se o arquivo se chama `index.html` (com minúsculas)

### Alterações não aparecem
- **Solução**: 
  - Limpe o cache do navegador (Ctrl+F5)
  - Aguarde alguns minutos para o GitHub Pages atualizar
  - Verifique se fez commit e push corretamente

## 📱 Compartilhamento

Depois de publicado, você pode:
- Compartilhar o link direto com sua equipe
- Incorporar em intranet corporativa
- Adicionar aos favoritos do navegador
- Criar QR Code para acesso rápido

## 🔒 Repositório Privado

Se você criou um repositório **privado**:
- GitHub Pages ainda funciona
- Apenas pessoas com acesso ao repositório podem ver o código
- Mas o site publicado é **público**
- Para site privado, considere outras opções de hospedagem

---

**Pronto! 🎉 Seu sistema de RH está no ar!**
