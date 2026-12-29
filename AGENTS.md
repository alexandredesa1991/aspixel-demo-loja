# aspixel-demo-loja — Regras Locais do Repositório

> Template oficial do pacote **Loja Virtual / E-commerce** (a partir de R$ 2.190). Regras globais vêm do plugin `aspixel`.

- **Stack:** Zero-build (HTML5 + CSS3 + Vanilla JS em `index.html`, `styles.css`, `content.js`, `app.js`). Não introduzir bundler neste template base.
- **Padrão de dados:** Manter catálogo, variantes, cupons, frete e dados da loja centralizados em `window.LOJA_DATA` (`content.js`).
- **Como demo pública:** Manter `.demo-ribbon` apontando para `https://aspixel.com.br/#precos` e os 3 simuladores de checkout (Pix -5%, Cartão 3x, WhatsApp) funcionais.
- **Ao derivar para um cliente real (`/criar-site`):** Remover `.demo-ribbon`, substituir todos os produtos/fotos/WhatsApp, configurar os checkouts reais contratados (Pix, Mercado Pago, Stripe, Asaas, Yampi ou WhatsApp), adicionar JSON-LD e publicar em **Cloudflare Pages** após `/qa-entrega`.
- **Preço em público:** só o valor inicial, com “a partir de”.
