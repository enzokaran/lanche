# 🍔 SnapBurger — Delivery App

Site moderno de delivery com React + Vite + TailwindCSS + Mercado Pago PIX + WhatsApp.

## 🚀 Rodar Localmente

```bash
# 1. Entre na pasta
cd snapburger

# 2. Instale dependências
npm install

# 3. Configure variáveis de ambiente
cp .env.example .env.local
# Edite .env.local com seus tokens

# 4. Inicie o servidor
npm run dev
```

Acesse http://localhost:5173

## 📦 Deploy na Vercel

```bash
# Instale a CLI da Vercel
npm i -g vercel

# Faça login
vercel login

# Deploy
vercel --prod
```

### Variáveis de Ambiente no Vercel
No painel da Vercel: Settings → Environment Variables

| Variável | Valor |
|----------|-------|
| `MP_ACCESS_TOKEN` | Seu token do Mercado Pago (servidor) |
| `VITE_MP_ACCESS_TOKEN` | Mesmo token (frontend, opcional) |

## ⚙️ Configurações Obrigatórias

### 1. Número do WhatsApp (src/data/menu.js)
```js
export const WHATSAPP_NUMBER = '5548999999999' // DDI + DDD + número
```

### 2. Chave PIX (src/utils/helpers.js)
```js
const key = 'seu@pix.com' // Sua chave PIX
const merchant = 'SEU NOME'
const city = 'SUA CIDADE'
```

### 3. Token Mercado Pago
- Acesse: https://www.mercadopago.com.br/developers/panel/app
- Crie um aplicativo
- Copie o Access Token de **Produção**
- Cole em `.env.local` e nas variáveis do Vercel

## 🔌 Fluxo de Pagamento

```
Cliente → Cardápio → Carrinho → PIX Gerado
         ↓
    Pagamento PIX
         ↓
   Confirma no App
         ↓
   Abre WhatsApp com:
   - Itens do pedido
   - Valor total
   - Localização GPS
   - Comprovante (opcional)
```

## 📁 Estrutura

```
src/
├── components/
│   ├── Navbar.jsx          # Barra de navegação
│   ├── MenuCard.jsx        # Card do produto
│   ├── ItemModal.jsx       # Modal de detalhes
│   ├── CartSidebar.jsx     # Carrinho lateral
│   └── Toast.jsx           # Notificações
├── pages/
│   ├── HomePage.jsx        # Cardápio principal
│   ├── CheckoutPage.jsx    # Pagamento PIX
│   └── SuccessPage.jsx     # Confirmação + WhatsApp
├── hooks/
│   └── useCart.js          # Estado global (Zustand)
├── data/
│   └── menu.js             # Produtos e configurações
└── utils/
    └── helpers.js          # PIX, WhatsApp, GPS
api/
├── create-payment.js       # Edge fn: Mercado Pago
└── payment-webhook.js      # Webhook de confirmação
```

## 🛠 Tecnologias

- **React 18** + **Vite 5**
- **TailwindCSS 3**
- **Zustand** (gerenciamento de estado)
- **QRCode.js** (geração de QR Code PIX)
- **Mercado Pago API** (pagamentos)
- **WhatsApp API** (wa.me)
- **Geolocation API** (localização do cliente)

## 💳 Mercado Pago — Modo de Teste

Para testar pagamentos sem cobrar de verdade:
1. Use o token que começa com `TEST-`
2. Use cartões de teste: https://www.mercadopago.com.br/developers/pt/docs/checkout-api/integration-test/test-cards
3. PIX em sandbox: simulado automaticamente

## 📱 PWA (Opcional)

Para instalar como app no celular, adicione ao `index.html`:
```html
<link rel="manifest" href="/manifest.json">
<meta name="theme-color" content="#FF3B2F">
```

---

Desenvolvido com ❤️ | SnapBurger Delivery
