# TipHub – Cross-Chain Creator Tipping Platform

## Overview

TipHub lets creators embed a universal “Tip” button on any website or stream and receive crypto tips from 70+ blockchains. Powered by KiraPay’s cross-chain gateway, TipHub aggregates all tips into one dashboard and settles instantly in the creator’s preferred stablecoin.

## Features

- **Universal Tip Widget**: Embed a widget or link; fans tip with any supported blockchain/token.  
- **Instant Settlement**: KiraPay routes and converts tokens to USDC (or chosen stablecoin) via AAVE.  
- **Creator Dashboard**: Real-time feed of incoming tips, balances, and donor metadata.  
- **Social Overlays**: Live “Tip Wall” for streams and one-click social sharing.  
- **APIs & Webhooks**: REST endpoints to fetch tip events and webhooks for real-time notifications.  

## Environment Setup

1. Create a `.env` file at the project root:
   ```bash
   NEXT_PUBLIC_KIRAPAY_API_KEY=your_kirapay_api_key_here
   ```
2. Replace `your_kirapay_api_key_here` with the key from your KiraPay dashboard.

## Project Structure

```
src/
├── components/
│   ├── TipWidget.tsx         # Embed widget for donating
│   ├── Dashboard.tsx         # Creator dashboard interface
│   ├── Overlay.tsx           # Live tip overlay for streams
│   └── StatusMessage.tsx     # Success/error messages
├── lib/
│   └── kirapay.ts            # KiraPay API integration functions
├── pages/
│   ├── index.tsx             # Landing page with embed demo
│   └── dashboard.tsx         # Creator dashboard
└── types/
    └── tiphub.ts             # TypeScript interfaces
```

## Key API Endpoints

- **POST /link/generate** – Create a tip link  
- **GET /link** – List tip links (paginated)  
- **GET /wallet/transactions** – Fetch tip transactions with filters  
- **Webhooks** – Receive settlement events  

(All requests require `x-api-key` header with your KiraPay API key.)

## Usage Examples

### Generate Tip Link

```typescript
import { createTipLink } from '@/lib/kirapay';

const { data } = await createTipLink({
  currency: 'USDC',
  receiver: '0xCreatorWalletAddress',
  price: 1.0,
  name: 'Support My Stream',
  redirectUrl: 'https://tiphub.app/thank-you'
});
console.log(data.url);
```

### Fetch Transactions

```typescript
import { getTransactions } from '@/lib/kirapay';

const { data } = await getTransactions({
  page: 1,
  limit: 20,
  status: 'COMPLETED'
});
console.log(data.transactions);
```

## Development

1. Install dependencies:  
   ```bash
   npm install
   ```
2. Set up `.env` with your KiraPay API key.  
3. Start dev server:  
   ```bash
   npm run dev
   ```
4. Open [http://localhost:3000](http://localhost:3000).

## Production

1. Build:  
   ```bash
   npm run build
   ```
2. Start:  
   ```bash
   npm start
   ```

## How TipHub Works

1. **Creator Onboarding**: Creator obtains an API key from KiraPay.  
2. **Embed Widget**: Add TipHub widget snippet or link.  
3. **Fan Tips**: Fans choose a blockchain/token; KiraPay handles routing and conversion.  
4. **Settlement**: Tips are settled in stablecoin and recorded in TipHub dashboard.  
5. **Live Overlay**: Webhooks update live stream overlays and send notifications.

## Support

For KiraPay API details, visit [KiraPay Docs](https://docs.kira-pay.com) or contact support.

## License

MIT
