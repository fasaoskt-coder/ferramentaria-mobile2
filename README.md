# Ferramentaria Inteligente — Vale

Aplicativo web de controle de ferramentaria, empréstimos e QR Codes desenvolvido para uso interno na Vale.

## 📦 Estrutura do Projeto
- `index.html` → Aplicativo completo pronto para uso (interface, lógica e armazenamento local).
- `README.md` → Este arquivo de instruções.

## 🚀 Como Publicar

### 1. Acesso direto (teste local)
1. Baixe os arquivos `index.html` e `README.md`.
2. Clique duas vezes em `index.html` ou abra em qualquer navegador moderno (Google Chrome, Edge, etc).
3. O app funciona **totalmente offline** usando **LocalStorage**.

### 2. Publicação em SharePoint
1. Acesse o site SharePoint do setor (ex.: Ferramentaria / Segurança / Produção).
2. Vá em **Configurações → Conteúdo do Site → Páginas do Site → Novo → Página**.
3. Selecione o modo **Editar em HTML**.
4. Cole todo o conteúdo do arquivo `index.html`.
5. Salve e publique.

### 3. Publicação via Clappia / Intranet
1. No app Clappia, adicione um bloco **Webview / HTML embed**.
2. Cole o conteúdo de `index.html` dentro do campo de HTML.
3. Publique o app normalmente.

### 4. Hospedagem opcional (GitHub Pages, Vercel, etc.)
- Suba apenas os arquivos `index.html` e `README.md`.
- O app não requer backend nem banco de dados, apenas um navegador.

## 🔑 Acesso Inicial
O administrador padrão é criado automaticamente na primeira execução:
```
E-mail: rafael.souza10@vale.com
Senha:  Vale@2025
```
> Esses dados podem ser alterados após o primeiro login.

## ⚙️ Recursos Principais
- Login e cadastro local
- Controle de empréstimos e devoluções
- Impressão de QR Codes
- Scanner de QR via câmera
- Exportação e importação de JSON
- Painel de administração e logs

## 🛠️ Suporte
Para dúvidas ou melhorias, entre em contato com o responsável técnico do projeto interno da Vale.

© Vale — Uso interno.
