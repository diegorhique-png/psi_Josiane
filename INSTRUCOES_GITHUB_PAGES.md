# Instruções para Hospedar o Site no GitHub Pages

Este documento contém instruções passo a passo para hospedar o site de Josiane Vargas no GitHub Pages.

## Pré-requisitos

1. Uma conta no GitHub (crie uma em https://github.com/signup se ainda não tiver)
2. Git instalado no seu computador (baixe em https://git-scm.com/downloads)

## Passos para Hospedar o Site

### 1. Criar um Novo Repositório no GitHub

1. Acesse sua conta no GitHub e clique no botão "+" no canto superior direito
2. Selecione "New repository"
3. Nomeie o repositório como `josiane-site` (ou outro nome de sua preferência)
4. Deixe o repositório como "Public"
5. Não inicialize o repositório com README, .gitignore ou licença
6. Clique em "Create repository"

### 2. Enviar os Arquivos para o GitHub

Abra o terminal (ou prompt de comando) e execute os seguintes comandos:

```bash
# Navegue até a pasta do projeto
cd caminho/para/josiane-site

# Caso ainda não tenha inicializado o Git (já foi feito neste projeto)
# git init
# git add .
# git commit -m "Versão inicial do site"

# Adicione o repositório remoto (substitua 'seu-usuario' pelo seu nome de usuário do GitHub)
git remote add origin https://github.com/seu-usuario/josiane-site.git

# Envie os arquivos para o GitHub
git push -u origin main
```

### 3. Configurar o GitHub Pages

1. No GitHub, acesse o repositório que você acabou de criar
2. Clique na aba "Settings" (Configurações)
3. Role para baixo até a seção "GitHub Pages"
4. Em "Source", selecione a branch "main"
5. Clique em "Save"

### 4. Configurar Domínio Personalizado (Opcional)

Se você possui um domínio personalizado (como josianevargas.com.br):

1. No seu provedor de domínio, crie um registro CNAME apontando para `seu-usuario.github.io`
2. No GitHub, na mesma seção "GitHub Pages", insira seu domínio personalizado no campo "Custom domain"
3. Clique em "Save"
4. Marque a opção "Enforce HTTPS" para garantir que o site seja acessado de forma segura

### 5. Acessar o Site

Após alguns minutos, seu site estará disponível em:

- `https://seu-usuario.github.io/josiane-site/` (sem domínio personalizado)
- `https://josianevargas.com.br/` (com domínio personalizado)

## Atualizando o Site

Para fazer atualizações no site:

1. Faça as alterações necessárias nos arquivos
2. Execute os seguintes comandos:

```bash
git add .
git commit -m "Descrição das alterações"
git push
```

O GitHub Pages atualizará automaticamente o site em alguns minutos.

## Suporte

Se precisar de ajuda, consulte a [documentação oficial do GitHub Pages](https://docs.github.com/pt/pages) ou entre em contato com um desenvolvedor web.
