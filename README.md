# MP-Fin - Canadian Portfolio Management

A comprehensive, self-hosted portfolio management platform optimized for Canadian investors with support for TSX/TSXV exchanges, Canadian tax accounts (RRSP, TFSA, RESP), and CRA tax reporting requirements.

## Features

### 📊 Portfolio Tracking

- Multi-asset support (stocks, ETFs, bonds, cryptocurrencies)
- TSX/TSXV Canadian exchange support with .TO/.V suffix
- Multi-account management (RRSP, TFSA, RESP, LIRA, RRIF, non-registered)
- Real-time price updates with CAD/USD conversion
- Transaction history with CSV import

### 💰 Financial Planning

- RRSP and TFSA contribution room tracking
- Goal setting and monitoring
- Net worth dashboard
- Cash flow management

### 📈 Performance Analytics

- Portfolio metrics and returns
- Asset and sector allocation
- Benchmark comparison (S&P/TSX Composite, S&P 500)
- Risk metrics (volatility, Sharpe ratio)

### 🧾 Tax Reporting

- Adjusted Cost Base (ACB) tracking
- Capital gains/losses with 50% inclusion rate
- Dividend income (eligible vs non-eligible) with gross-up calculations
- T3/T5 slip tracking
- Foreign income reporting (T1135)
- 30-day superficial loss rule tracking

### 💵 Currency Management

- CAD and USD tracking
- Bank of Canada exchange rates
- Foreign withholding tax (15% on US dividends)
- Norbert's Gambit tracking

## Tech Stack

- **Backend**: Node.js with Express
- **Frontend**: React with TypeScript and Vite
- **Database**: PostgreSQL
- **Cache**: Redis
- **Containerization**: Docker

## Getting Started

### Prerequisites

- Node.js 20+
- PostgreSQL 16+
- Redis 7+
- Docker (optional)

### Installation

1. **Clone the repository**

   ```bash
   git clone <repository-url>
   cd mp-fin
   ```

2. **Set up environment variables**

   ```bash
   cp .env.example .env
   # Edit .env with your configuration
   ```

3. **Using Docker (Recommended)**

   ```bash
   docker-compose up -d
   ```

4. **Manual Setup**

   **Backend:**

   ```bash
   cd backend
   npm install

   # Set up database
   psql -U postgres -f ../database/schema/init.sql
   psql -U postgres -f ../database/schema/views.sql

   # Start backend
   npm run dev
   ```

   **Frontend:**

   ```bash
   cd frontend
   npm install
   npm run dev
   ```

### Access the Application

- Frontend: http://localhost:3000
- Backend API: http://localhost:3001
- Health Check: http://localhost:3001/health

## Project Structure

```
mp-fin/
├── backend/              # Node.js Express API
│   ├── src/
│   │   ├── api/         # API route handlers
│   │   ├── config/      # Database and Redis config
│   │   └── server.js    # Main server file
│   └── package.json
├── frontend/            # React TypeScript app
│   ├── src/
│   │   ├── components/  # React components
│   │   ├── pages/       # Page components
│   │   ├── services/    # API client
│   │   └── types/       # TypeScript definitions
│   └── package.json
├── database/
│   └── schema/          # PostgreSQL schema and views
├── docker-compose.yml   # Docker orchestration
└── .env                 # Environment variables
```

## API Endpoints

### Accounts

- `GET /api/accounts` - List all accounts
- `POST /api/accounts` - Create account
- `PUT /api/accounts/:id` - Update account
- `DELETE /api/accounts/:id` - Delete account

### Transactions

- `GET /api/transactions` - List transactions
- `POST /api/transactions` - Add transaction
- `PUT /api/transactions/:id` - Update transaction

### Portfolio

- `GET /api/portfolio/summary` - Portfolio summary
- `GET /api/portfolio/allocation` - Asset allocation
- `GET /api/portfolio/allocation/sector` - Sector allocation

### Reports

- `GET /api/reports/tax/:year` - Tax report for year
- `GET /api/reports/acb/:symbol` - ACB report for symbol

### Dividends

- `GET /api/dividends` - List dividends
- `GET /api/dividends/summary` - Dividend summary
- `POST /api/dividends` - Add dividend

## Database Schema

Key tables:

- `accounts` - Brokerage and bank accounts
- `assets` - Tradable securities (stocks, ETFs, etc.)
- `transactions` - Buy/sell/dividend transactions
- `positions` - Current holdings with ACB
- `prices` - Historical price data
- `dividends` - Dividend payments with tax classification
- `fx_rates` - CAD/USD exchange rates
- `contribution_rooms` - RRSP/TFSA limits

## Canadian Tax Features

- **ACB Tracking**: Automatically calculates adjusted cost base per security per account
- **Superficial Loss Rule**: Tracks 30-day rule for capital losses
- **Dividend Classification**: Separates eligible and non-eligible dividends with gross-up (38% for eligible)
- **Withholding Tax**: Tracks 15% US withholding tax (exempt in RRSP, applies in TFSA)
- **Contribution Rooms**: Monitors RRSP ($31,560 for 2024) and TFSA ($7,000 for 2025) limits
- **Capital Gains**: Applies 50% inclusion rate for tax calculations

## Development

### Backend Development

```bash
cd backend
npm run dev  # Start with nodemon
npm test     # Run tests
```

### Frontend Development

```bash
cd frontend
npm run dev      # Start dev server
npm run build    # Build for production
npm run lint     # Run ESLint
```

### Database Migrations

```bash
cd backend
npm run migrate
```

## Contributing

This is a personal project, but suggestions and contributions are welcome.

## License

MIT

## Support

For issues and questions, please open an issue on GitHub.

---

**Note**: This tool is for personal use. Always consult with a qualified accountant or tax professional for tax advice.
