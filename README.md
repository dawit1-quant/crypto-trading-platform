# AI Cryptocurrency Trading Platform

A production-grade, enterprise-level automated cryptocurrency trading platform for Binance Spot and Futures with AI-powered decision making, risk management, and real-time dashboard.

## Features

### Trading
- ✅ Binance Spot Trading
- ✅ Binance Futures Trading (up to 3x leverage)
- ✅ Paper Trading (default, with slippage/fee simulation)
- ✅ Live Trading (with multi-factor authentication)
- ✅ Long & Short Positions
- ✅ Market, Limit, Stop, and OCO Orders

### AI & Quantitative Analysis
- ✅ XGBoost Price Prediction Model
- ✅ LSTM Neural Network
- ✅ Transformer Model
- ✅ Ensemble Model Voting
- ✅ Reinforcement Learning (PPO) for trading decisions
- ✅ Market Scanner Agent (breakouts, momentum, volatility)
- ✅ News & Sentiment Analysis Agent
- ✅ Risk Approval Agent

### Risk Management
- ✅ Risk per trade: 1%
- ✅ Maximum daily loss: 3%
- ✅ Maximum drawdown: 10%
- ✅ Maximum open positions: 5
- ✅ Mandatory stop loss on all trades
- ✅ Emergency trading halt button

### Notifications
- ✅ WhatsApp Business API integration
- ✅ Gmail with OAuth2
- ✅ Trade alerts
- ✅ Daily/Weekly reports
- ✅ Security alerts
- ✅ Emergency notifications

### Dashboard
- ✅ Responsive design (mobile, tablet, desktop)
- ✅ Real-time WebSocket updates
- ✅ Portfolio analytics
- ✅ Trade history
- ✅ AI decision transparency
- ✅ Risk monitoring

### Security
- ✅ Email + Password authentication
- ✅ WhatsApp OTP verification
- ✅ JWT authentication
- ✅ Argon2 password hashing
- ✅ Session management
- ✅ Device tracking
- ✅ Login history & audit logs
- ✅ Rate limiting
- ✅ Authorized user allowlist

### Infrastructure
- ✅ Docker & Docker Compose
- ✅ PostgreSQL database
- ✅ Redis caching
- ✅ FastAPI backend
- ✅ React frontend
- ✅ Nginx reverse proxy
- ✅ GitHub Actions CI/CD
- ✅ VPS deployment ready

## Tech Stack

### Backend
- Python 3.12
- FastAPI
- PostgreSQL with SQLAlchemy ORM
- Alembic for migrations
- Redis for caching & task queue

### AI/ML
- XGBoost
- TensorFlow
- PyTorch
- Stable-Baselines3 (PPO)
- scikit-learn

### Trading
- Binance API (ccxt)
- OHLCV data ingestion
- Real-time market data

### Frontend
- React 18
- TypeScript
- Responsive CSS
- WebSocket client

### Infrastructure
- Docker & Docker Compose
- Nginx
- GitHub Actions
- PostgreSQL
- Redis

## Quick Start

### Prerequisites
- Docker & Docker Compose
- Python 3.12 (for local development)
- Node.js 18+ (for frontend development)

### Setup

1. Clone the repository:
```bash
git clone https://github.com/dawit1-quant/crypto-trading-platform.git
cd crypto-trading-platform
```

2. Create environment file:
```bash
cp .env.example .env
# Edit .env with your credentials
```

3. Start with Docker Compose:
```bash
docker-compose up -d
```

4. Access the dashboard:
```
http://localhost:3000
```

5. First-time setup wizard will guide you through:
   - Admin account creation
   - Binance API configuration
   - WhatsApp Business setup
   - Gmail configuration
   - Risk settings

## Project Structure

```
crypto-trading-platform/
├── backend/
│   ├── app/
│   │   ├── api/
│   │   ├── models/
│   │   ├── schemas/
│   │   ├── database/
│   │   ├── services/
│   │   ├── agents/
│   │   ├── models_ai/
│   │   └── utils/
│   ├── migrations/
│   ├── tests/
│   ├── requirements.txt
│   └── Dockerfile
├── frontend/
│   ├── src/
│   │   ├── pages/
│   │   ├── components/
│   │   ├── hooks/
│   │   └── styles/
│   ├── package.json
│   └── Dockerfile
├── docker-compose.yml
├── .env.example
└── README.md
```

## Documentation

- [Backend API Documentation](./backend/README.md)
- [Frontend Documentation](./frontend/README.md)
- [Database Schema](./docs/DATABASE.md)
- [Deployment Guide](./docs/DEPLOYMENT.md)
- [Security Guide](./docs/SECURITY.md)

## Development

### Backend Development
```bash
cd backend
pip install -r requirements.txt
python -m uvicorn app.main:app --reload
```

### Frontend Development
```bash
cd frontend
npm install
npm start
```

## Trading Workflow

1. **Market Scanning**: Continuous market analysis for opportunities
2. **Signal Generation**: AI models generate trading signals
3. **Risk Approval**: Multi-agent approval (80% confidence threshold)
4. **Order Execution**: Market, Limit, Stop, OCO orders
5. **Position Monitoring**: Real-time P&L tracking
6. **Risk Management**: Stop loss, take profit, position sizing
7. **Notifications**: Trade alerts via WhatsApp & Gmail

## Default Configuration

- **Paper Trading**: Enabled by default with $10,000 starting balance
- **Leverage**: 3x maximum (Futures only)
- **Risk per Trade**: 1%
- **Daily Loss Limit**: 3%
- **Drawdown Limit**: 10%
- **Max Open Positions**: 5
- **Minimum Confidence**: 80%

## Authorized Users

Initial authorized users:
- dawitmessi2@gmail.com
- adriandawit22@gmail.com

Additional users can be added through the admin panel.

## Default WhatsApp Notification

Default notification number: +254700535191 (configurable)

## Security Features

- Argon2 password hashing
- JWT authentication with refresh tokens
- WhatsApp OTP verification
- Session management with device tracking
- Complete audit logging
- Rate limiting on API endpoints
- Account lockout after failed attempts
- Encrypted credential storage
- Never-exposed secrets in logs

## Deployment

### VPS Deployment
```bash
# SSH into your VPS
ssh root@your-vps-ip

# Clone repository
git clone https://github.com/dawit1-quant/crypto-trading-platform.git
cd crypto-trading-platform

# Configure environment
nano .env

# Start with Docker Compose
docker-compose -f docker-compose.prod.yml up -d

# Configure Nginx
sudo cp nginx/crypto-trading.conf /etc/nginx/sites-available/
sudo ln -s /etc/nginx/sites-available/crypto-trading.conf /etc/nginx/sites-enabled/
sudo systemctl restart nginx
```

## License

Proprietary - All Rights Reserved

## Support

For issues, questions, or contributions, please open an issue on GitHub.

---

**Status**: Phase 1 - Project Setup (In Progress)
