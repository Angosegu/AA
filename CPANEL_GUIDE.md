# GUIA DE INSTALAÇÃO E CONFIGURAÇÃO NO CPANEL (COM FIREBASE ONLINE)

Este guia detalha como alojar a aplicação **AMADJE ERP / VBSP** no seu servidor de alojamento web **cPanel** com sincronização em tempo real na base de dados online **Firebase Firestore**.

---

## CONCEITO E SINCRONIZAÇÃO AUTOMÁTICA COM FIREBASE

A aplicação está totalmente configurada para se ligar **diretamente à base de dados online Firebase Firestore**:
- **Hospedagem Estática Simples (public_html)**: Quando envia apenas a pasta `dist/` para a sua hospedagem cPanel, o navegador conecta-se diretamente ao **Firebase Firestore em tempo real**. Todos os artigos, faturas, vendas e movimentos registados no cPanel vão **automaticamente para a base de dados online do Firebase**.
- **Backup Local**: Se por algum motivo a internet falhar, os dados são mantidos em `localStorage` e sincronizados assim que a ligação regressar.

---

## PASSO A PASSO PARA PUBLICAR NO CPANEL

### Passo 1: Gerar os ficheiros de produção (Build)
1. No seu ambiente ou computador local, execute:
   ```bash
   npm run build
   ```
2. Será gerada a pasta `dist/` contendo o ficheiro `index.html`, a pasta `assets/` e todos os módulos necessários com as credenciais do Firebase integradas.

### Passo 2: Enviar a pasta `dist/` para o cPanel
1. Aceda ao seu **cPanel** -> **Gestor de Ficheiros** (File Manager).
2. Abra a pasta `public_html` (ou a pasta do seu subdomínio, ex: `erp.oseudominio.com`).
3. Carregue todos os ficheiros de dentro da pasta `dist/` para a pasta `public_html`.
4. Certifique-se de que o ficheiro `.htaccess` (fornecido na raiz do projeto) está presente na pasta `public_html`.

### Conteúdo do `.htaccess` para SPA (já incluído no projeto):
```apache
<IfModule mod_rewrite.c>
  RewriteEngine On
  RewriteBase /

  # Permissão para CORS
  Header set Access-Control-Allow-Origin "*"
  Header set Access-Control-Allow-Methods "GET, POST, PUT, DELETE, OPTIONS"
  Header set Access-Control-Allow-Headers "Content-Type, Authorization, X-Requested-With"

  # Suporte a rotas SPA (Single Page Application)
  RewriteCond %{REQUEST_FILENAME} !-f
  RewriteCond %{REQUEST_FILENAME} !-d
  RewriteRule ^ index.html [L]
</IfModule>

Options -Indexes
```

---

## VERIFICAÇÃO E CONFIRMAÇÃO

Ao abrir o seu site hospedado no cPanel:
1. Verifique o indicador no topo superior do ERP: estará marcado como **Online & Sincronizado**.
2. Qualquer novo produto, movimento de stock ou fatura emitida no seu site cPanel é instantaneamente guardado e lido na coleção `state` da sua base de dados **Firebase Firestore** (`stately-camp-9sjh2`).

