# Trading AI Analysis Platform

An AI-powered trading analysis application with support for Forex, Metals, Crypto, and Stocks markets. Features dual AI provider support (Anthropic Claude + OpenAI GPT), vector memory system with Pinecone, and real-time market data integration.

## ✨ Features

🔐 User authentication and session management  
🤖 Dual AI provider support (Anthropic Claude + OpenAI GPT)  
🧠 Vector memory system with Pinecone for context-aware responses  
📊 Real-time market data (Forex, Metals, Crypto, Stocks)  
💬 AI conversation system with streaming responses and RAG  
📝 Trading journal with search and tagging  
📚 Strategies, tools, and playbooks management  
📖 Pre-built ICT and Scalping knowledge base  
🎯 Toast notifications and error boundaries  
⚡ Rate limiting and input validation  
🎨 Professional UI with loading/empty states  

## 🛠 Tech Stack

**Frontend:** Next.js 16.1.1 + React 19.2.3 + TypeScript 5  
**Styling:** Tailwind CSS 4  
**Database:** SQLite (dev) / PostgreSQL (prod) with Prisma 5.22.0  
**Authentication:** NextAuth.js 4.24.13  
**AI:** Anthropic Claude + OpenAI GPT  
**Vector DB:** Pinecone 6.1.3 for embeddings and semantic search  
**Embeddings:** OpenAI text-embedding-3-small  
**Market Data:** Polygon API with 60s caching  
**Charts:** TradingView Lightweight Charts 5.1.0  
**Validation:** Zod 4.3.5  

## 🚀 Getting Started

### Prerequisites
- Node.js 20+
- npm or yarn
- API keys for: Anthropic, OpenAI, Pinecone, Polygon

### Installation

1. Clone the repository
```bash
git clone https://github.com/DemasJ2k/Ctrading.git
cd Ctrading/trading-ai
```

2. Install dependencies
```bash
npm install
```

3. Set up environment variables
```bash
cp .env.example .env
# Fill in your API keys and secrets
```

4. Initialize the database
```bash
npx prisma generate
npx prisma db push
```

5. Run the development server
```bash
npm run dev
```

Visit `http://localhost:3002`

## 📁 Project Structure

```
trading-ai/
├── prisma/schema.prisma       # Database schema (8 models)
├── src/
│   ├── app/
│   │   ├── (auth)/            # Login/Register pages
│   │   ├── (dashboard)/       # Protected dashboard pages
│   │   └── api/               # 23 API routes
│   ├── components/            # React components
│   │   ├── ui/                # Reusable UI components
│   │   ├── providers/         # Context providers
│   │   ├── chat/              # Chat components
│   │   ├── charts/            # Chart components
│   │   ├── journal/           # Journal components
│   │   ├── knowledge/         # Knowledge base components
│   │   ├── strategies/        # Strategy components
│   │   ├── tools/             # Tool components
│   │   └── playbooks/         # Playbook components
│   └── lib/
│       ├── ai/                # AI provider integrations
│       ├── memory/            # Vector memory & RAG
│       ├── market/            # Polygon API client
│       ├── rate-limit.ts      # Rate limiting
│       └── validation.ts      # Input validation
```

## 🔑 Environment Variables

See `.env.example` in the trading-ai directory for all required environment variables.

## 📊 Implementation Status

✅ **Phase 1:** Project Setup & Authentication  
✅ **Phase 2:** Core Layout & Navigation  
✅ **Phase 3:** AI Integration (Dual Providers)  
✅ **Phase 4:** Vector Memory System (Pinecone)  
✅ **Phase 5:** Market Data & Charts  
✅ **Phase 6:** Journal System  
✅ **Phase 7:** Strategies, Tools & Playbooks  
✅ **Phase 8:** Knowledge Base  
✅ **Phase 9:** Polish & Optimization  

**All 9 phases complete!** 🎉

## 🏗 Build Status

```
✓ Compiled successfully
✓ 30 routes (23 API + 7 pages)
✓ 0 TypeScript errors
✓ Production-ready
```

## 🔒 Security Features

- Rate limiting (5-100 req/min)
- Input validation with Zod
- XSS prevention
- Password hashing with bcrypt
- Session-based authentication
- Protected API routes

## 📝 License

MIT

## 👨‍💻 Author

DemasJ2k

---

For detailed implementation documentation, see [TRADING_AI_IMPLEMENTATION_PLAN.md](TRADING_AI_IMPLEMENTATION_PLAN.md)
