# Competitor Ad Intelligence Dashboard

A complete system for tracking competitor Facebook ads using Puppeteer scraping, with real-time dashboard and alerts.

## 🚀 Features

### Phase 1 - Core Features ✅
- **Puppeteer Scraper** - Direct Facebook Ad Library scraping
- **Real-time Dashboard** - React frontend with live data
- **Smart Detection** - Hash-based new variant detection
- **Brand Tracking** - Multi-brand monitoring
- **Scheduled Scraping** - Automated daily/hourly runs
- **Cloud Deployment** - Vercel + Railway

### Phase 2 - Advanced Features
- **Cross-platform** - Google, TikTok, LinkedIn ads
- **AI Analysis** - Creative strategy insights
- **Spend Estimation** - Competitor budget analysis
- **Trend Analysis** - Historical data patterns

## 🏗️ Architecture

```
Frontend (Vercel)     Backend (Railway)      Database (PostgreSQL)
     ↓                      ↓                        ↓
React Dashboard  →  Puppeteer Scraper  →  Ad Storage & Hashing
     ↓                      ↓                        ↓
Real-time UI      →  API Endpoints     →  New Variant Detection
```

## 🚀 Quick Deploy

### 1. Backend (Railway)
```bash
cd backend
npm install
npm run prisma:generate
npm run prisma:migrate
npm start
```

### 2. Frontend (Vercel)
```bash
cd frontend
npm install
npm run build
# Deploy to Vercel
```

### 3. Start Scraping
```bash
cd backend
npm run scrape
```

## 📊 Dashboard Features

- **Brand Summary** - Total ads, new variants, trends
- **Ad Gallery** - Filterable ad display with previews
- **Comparisons** - Brand vs brand, period vs period
- **Alerts** - Slack/email notifications for new ads

## 🔧 Configuration

### Environment Variables
```env
DATABASE_URL="postgresql://..."
SLACK_WEBHOOK_URL="https://hooks.slack.com/..."
SMTP_HOST="smtp.gmail.com"
SMTP_USER="your-email@gmail.com"
SMTP_PASS="your-app-password"
```

### Brand Setup
Add brands to track in the database:
```sql
INSERT INTO "Brand" (name, isTracked) VALUES 
('Zerodha', true),
('Upstox', true),
('Angel One', true);
```

## 🎯 Usage

1. **Deploy to Cloud** - Vercel + Railway
2. **Add Brands** - Configure tracking targets
3. **Start Scraping** - Automated data collection
4. **Monitor Dashboard** - Real-time insights
5. **Set Alerts** - Get notified of new ads

## 📈 Benefits

- **No API Limits** - Direct scraping, unlimited data
- **Real-time Updates** - Live competitor monitoring
- **Cost Effective** - Free tier deployments
- **Scalable** - Handle multiple brands
- **Intelligent** - Smart duplicate detection

## 🛠️ Tech Stack

- **Frontend**: React + Vite + Tailwind CSS
- **Backend**: Node.js + Express + TypeScript
- **Scraping**: Puppeteer + Facebook Ad Library
- **Database**: PostgreSQL + Prisma ORM
- **Deployment**: Vercel + Railway
- **Monitoring**: Scheduled cron jobs

## 📝 License

MIT License - Feel free to use and modify!