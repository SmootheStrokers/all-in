# Autonomous AI Company (AAC)
## Fully Automated AI SaaS Platform

A multi-agent system that autonomously builds, deploys, markets, and scales a profitable SaaS product with zero human intervention.

## Architecture

### Core Agents
1. **ProductAgent** - Full-stack engineering and product development
2. **BrandAgent** - Visual identity, logos, UI/UX themes
3. **ContentAgent** - Video, image, and copy generation
4. **AdsAgent** - Paid advertising campaigns and funnels
5. **SocialAgent** - Multi-platform social media automation
6. **EmailAgent** - Email marketing and outreach
7. **SEOAgent** - Content SEO and backlink building
8. **SalesAgent** - CRM and sales automation
9. **SupportAgent** - Automated customer support
10. **AnalyticsAgent** - Data analysis and insights
11. **OpsAgent** - Infrastructure and deployment
12. **FinanceAgent** - Pricing and revenue optimization
13. **GrowthAgent** - Market expansion and feature ideation
14. **ScraperAgent** - Competitive intelligence and data collection

## Technology Stack

- **Backend**: Node.js 18+, Express.js, TypeScript
  - Primary API server: `src/api/server.ts` (Express)
  - ⚠️ **Note**: Python FastAPI backend exists in `backend/` but is **legacy/unused** (see `backend/README.md`)
- **Frontend**: Next.js 14 (App Router), React 18, Tailwind CSS
- **Database**: PostgreSQL 15
- **Cache/Queue**: Redis 7, BullMQ
- **AI/ML**: OpenAI GPT-4, Anthropic Claude, Stable Diffusion (Replicate), TTS
- **Payment**: Stripe
- **Infrastructure**: Docker, Docker Compose
- **Monitoring/Logging**: Winston, Prometheus (planned)

## Quick Start

Get the AAC platform running in **< 10 minutes**. For detailed instructions, see [DEPLOYMENT_GUIDE.md](./DEPLOYMENT_GUIDE.md).

### Prerequisites

- **Node.js 18+** - [Download](https://nodejs.org/)
- **Docker & Docker Compose** - [Install Docker](https://docs.docker.com/get-docker/)
- **Git** - For cloning the repository

### Step-by-Step Setup

#### 1. Clone Repository

```bash
git clone <repository-url>
cd All_it
```

#### 2. Install Dependencies

```bash
npm install
cd frontend && npm install && cd ..
```

#### 3. Configure Environment

```bash
# Copy environment template
cp .env.example .env

# Edit .env and add your API keys
# Minimum required for basic functionality:
# - DATABASE_URL (defaults to docker-compose postgres)
# - REDIS_URL (defaults to docker-compose redis)
# - OPENAI_API_KEY (required for AI features)
# - STRIPE_SECRET_KEY (required for payments)
# - STRIPE_WEBHOOK_SECRET (required for webhooks)
```

**Quick Test Setup (Minimal):**
```bash
# For testing, you can use these defaults:
DATABASE_URL=postgresql://user:password@localhost:5432/aac_db
REDIS_URL=redis://localhost:6379
OPENAI_API_KEY=sk-your-key-here
STRIPE_SECRET_KEY=sk_test_your-key-here
STRIPE_WEBHOOK_SECRET=whsec_your-secret-here
```

#### 4. Start Infrastructure

```bash
# Start PostgreSQL and Redis
docker-compose up -d postgres redis

# Verify services are running
docker-compose ps
# Should show postgres and redis as "healthy"
```

#### 5. Initialize Database

```bash
# Run database migrations
npm run migrate

# Or if migrate script doesn't work:
npm run build
node -e "require('./dist/shared/database').initDatabase()"
```

#### 6. Build Application

```bash
npm run build
```

#### 7. Start Services

**Option A: Start Everything Together (Recommended for Development)**

```bash
npm run start:all
```

This starts:
- API server on `http://localhost:3000`
- Frontend dev server (usually `http://localhost:3001`)
- Agent orchestrator

**Option B: Start Services Individually**

```bash
# Terminal 1: API Server
npm run start:api

# Terminal 2: Frontend
npm run start:frontend

# Terminal 3: Agent Orchestrator
npm run start:agents

# Terminal 4: Cron Scheduler (optional)
npm run cron:start
```

**Option C: Docker Compose (Production-like)**

```bash
docker-compose up -d
```

This starts all services in containers:
- `api` - API server
- `orchestrator` - Agent orchestrator
- `cron` - Cron scheduler
- `postgres` - Database
- `redis` - Cache/Queue

#### 8. Verify Installation

```bash
# Check API health
curl http://localhost:3000/health

# Check agents
curl http://localhost:3000/api/agents

# Check frontend (if started)
# Open http://localhost:3001 in browser
```

### Common Issues

**Database connection error:**
```bash
# Make sure postgres is running
docker-compose ps postgres

# Check DATABASE_URL in .env matches docker-compose
# Default: postgresql://user:password@localhost:5432/aac_db
```

**Redis connection error:**
```bash
# Make sure redis is running
docker-compose ps redis

# Check REDIS_URL in .env matches docker-compose
# Default: redis://localhost:6379
```

**Port already in use:**
```bash
# Change PORT in .env or stop conflicting service
PORT=3001  # Use different port
```

### Next Steps

- ✅ **System Running?** Check [Architecture at a Glance](#architecture-at-a-glance) below
- 📖 **Want Details?** See [DEPLOYMENT_GUIDE.md](./DEPLOYMENT_GUIDE.md)
- 🧪 **Ready to Code?** See [Development Guide](#development) below
- 🐛 **Having Issues?** Check [Troubleshooting](#troubleshooting) section

---

## Architecture at a Glance

### System Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    AAC Platform Architecture                 │
└─────────────────────────────────────────────────────────────┘

┌──────────────┐      ┌──────────────┐      ┌──────────────┐
│   Frontend   │──────│  API Server  │──────│  PostgreSQL  │
│  (Next.js)  │      │  (Express)   │      │   Database    │
│  Port 3001  │      │  Port 3000   │      │   Port 5432   │
└──────────────┘      └──────┬───────┘      └──────────────┘
                             │
                             │
                    ┌────────┴────────┐
                    │                 │
            ┌───────▼──────┐  ┌───────▼──────┐
            │ Orchestrator │  │  Cron Jobs   │
            │              │  │              │
            │  Manages 14  │  │  Scheduled   │
            │   Agents     │  │  Tasks       │
            └───────┬──────┘  └──────────────┘
                    │
        ┌───────────┼───────────┐
        │           │           │
    ┌───▼───┐  ┌───▼───┐  ┌───▼───┐
    │ Queue │  │ Queue │  │ Queue │
    │(BullMQ│  │(BullMQ│  │(BullMQ│
    └───┬───┘  └───┬───┘  └───┬───┘
        │          │          │
        └──────────┼──────────┘
                   │
            ┌──────▼──────┐
            │    Redis    │
            │  Port 6379  │
            └─────────────┘
```

### Core Components

#### 1. **API Server** (`src/api/server.ts`)
- **Purpose:** RESTful API and webhook handling
- **Port:** 3000 (configurable)
- **Features:**
  - User registration and authentication
  - Stripe webhook processing
  - Content and analytics queries
  - Agent task queuing
  - Health checks
- **Key Endpoints:**
  - `GET /health` - System health check
  - `POST /api/auth/register` - User registration
  - `POST /api/stripe/webhook` - Stripe events
  - `GET /api/content` - Content listing
  - `GET /api/analytics` - Analytics queries
  - `POST /api/agents/:agentId/tasks` - Queue agent task

#### 2. **Orchestrator** (`src/orchestrator/main.ts`)
- **Purpose:** Manages all 14 agents and task processing
- **Responsibilities:**
  - Initializes all agents
  - Sets up BullMQ task workers
  - Routes tasks to appropriate agents
  - Schedules periodic agent runs
  - Monitors agent health
- **Agents Managed:**
  - Product, Brand, Content, Ads, Social, Email, SEO
  - Sales, Support, Analytics, Ops, Finance, Growth, Scraper

#### 3. **Queue System** (`shared/queue.ts`)
- **Technology:** BullMQ (Redis-backed)
- **Queues:**
  - `agent-tasks` - General agent tasks
  - `content-generation` - Content creation
  - `social-posting` - Social media posts
  - `email-sending` - Email delivery
  - `analytics-processing` - Analytics jobs
- **Features:**
  - Job retry with exponential backoff
  - Job scheduling and delays
  - Worker event handlers

#### 4. **Database** (`shared/database.ts`)
- **Technology:** PostgreSQL 15
- **Connection:** Connection pooling (max 20 connections)
- **Features:**
  - Transaction support
  - Query logging
  - Auto-initialization
- **Tables:**
  - `users` - User accounts and subscriptions
  - `content` - Generated content
  - `analytics` - Metrics and events
  - `campaigns` - Marketing campaigns
  - `features` - Feature development
  - `agent_tasks` - Task queue
  - `agent_configs` - Agent configurations

#### 5. **Frontend Dashboard** (`frontend/app/page.tsx`)
- **Technology:** Next.js 14 (App Router), React 18, Tailwind CSS
- **Purpose:** Monitoring and control interface
- **Features:**
  - Agent status display
  - System metrics
  - Content management
  - Analytics visualization

#### 6. **Cron Scheduler** (`src/cron/index.ts`)
- **Technology:** node-cron
- **Scheduled Tasks:**
  - Content generation (every 6 hours)
  - Social posting (every 6 hours)
  - Email campaigns (daily at 9 AM)
  - Analytics reports (hourly)
  - SEO content (daily at 2 AM)
  - Product development (daily at 3 AM)
  - Data cleanup (weekly)

### Data Flow

#### Task Execution Flow

```
API Request → Queue (BullMQ) → Worker → Agent → Database
     ↓              ↓              ↓        ↓         ↓
  Express      Redis Queue    Orchestrator  Task   Update
  Endpoint     (BullMQ)       Worker      Execute  Status
```

#### Content Generation & Posting Flow

```
Cron Trigger → ContentAgent → Generate Content → Queue → SocialAgent → Platform API
     ↓              ↓                ↓              ↓          ↓            ↓
  Schedule      AI Models        Save to DB    BullMQ    Post to API   Published
```

### Key Directories

```
All_it/
├── src/                    # Main source code
│   ├── api/               # API server (Express)
│   ├── orchestrator/      # Agent orchestrator
│   ├── cron/              # Scheduled tasks
│   └── index.ts           # Main entry point
│
├── agents/                # 14 autonomous agents
│   ├── product/           # Product development
│   ├── content/           # Content generation
│   ├── social/            # Social media automation
│   └── ...                # 11 more agents
│
├── shared/                 # Shared utilities
│   ├── agent-base.ts      # BaseAgent class
│   ├── database.ts        # PostgreSQL connection
│   ├── queue.ts           # BullMQ queues
│   ├── logger.ts          # Winston logger
│   ├── errors.ts          # Error classes
│   └── types.ts           # TypeScript types
│
├── tools/                  # Standalone tools
│   ├── ad_generator/      # Ad creative generation
│   ├── image_gen/         # Image generation
│   ├── video_gen/         # Video generation
│   └── post_scheduler/    # Post scheduling
│
├── frontend/               # Next.js frontend
│   └── app/               # App Router pages
│
├── database/               # Database schema
│   └── schema.sql         # SQL schema
│
└── tests/                  # Test files
    └── __tests__/         # Unit tests
```

### Communication Patterns

1. **API → Queue → Agent:** REST API queues tasks, workers process them
2. **Cron → Agent:** Scheduled tasks trigger agent runs
3. **Agent → Database:** Agents read/write data
4. **Agent → External APIs:** Agents call OpenAI, Stripe, social APIs
5. **Agent → Queue:** Agents can queue tasks for other agents

---

## Development

### Running Tests

```bash
# Run all tests
npm test

# Run tests in watch mode
npm run test:watch

# Run tests with coverage
npm run test:coverage
```

### Code Structure

- **Agents:** `agents/*/index.ts` - Each agent extends `BaseAgent`
- **Shared:** `shared/*.ts` - Reusable utilities
- **API:** `src/api/server.ts` - Express routes
- **Orchestrator:** `src/orchestrator/main.ts` - Agent management
- **Types:** `shared/types.ts` - TypeScript interfaces

### Adding a New Agent

1. Create `agents/my-agent/index.ts`
2. Extend `BaseAgent` class
3. Implement `processTask()` method
4. Add to orchestrator's agent list
5. Update agent configs in database

Example:
```typescript
import { BaseAgent } from '../shared/agent-base';
import { AgentTask } from '../shared/types';

export class MyAgent extends BaseAgent {
  constructor() {
    super('my-agent', 'My Agent');
  }

  protected async processTask(task: AgentTask): Promise<any> {
    // Your agent logic here
    return { success: true };
  }
}
```

### Environment Variables

See `.env.example` for all required variables. Key ones:

- `DATABASE_URL` - PostgreSQL connection
- `REDIS_URL` - Redis connection
- `OPENAI_API_KEY` - OpenAI API (required)
- `STRIPE_SECRET_KEY` - Stripe payments (required)
- `LOG_LEVEL` - Logging level (info/debug/error)

#### Instagram Integration (Optional)

**IMPORTANT:** For Next.js frontend, the `.env` file must be in the `frontend/` directory (where `next.config.js` is), not in the project root!

For Instagram posting functionality, create a `.env` file in the `frontend/` directory with:

- `OPENAI_API_KEY` - OpenAI API key (required for image generation)
- `INSTAGRAM_ACCESS_TOKEN` - Instagram Graph API access token (required for Instagram posting)
- `INSTAGRAM_IG_USER_ID` - Instagram Business Account user ID (required for Instagram posting)

**Quick Setup:**
```bash
# Navigate to frontend directory
cd frontend

# Copy the example file
cp .env.example .env

# Edit .env and add your actual API keys
# Then restart your dev server!
```

**How to obtain `INSTAGRAM_IG_USER_ID`:**

1. Ensure your Instagram account is a **Business Account** (Settings > Account > Switch to Professional Account)
2. Link your Instagram Business Account to a **Facebook Page**
3. Create a Facebook App at [Facebook Developers](https://developers.facebook.com/)
4. Add the **Instagram Graph API** product to your app
5. Generate an access token with permissions: `instagram_basic`, `instagram_content_publish`
6. Get your Instagram User ID:
   ```bash
   # First, get your Facebook Page ID
   curl "https://graph.facebook.com/v21.0/me/accounts?access_token=YOUR_ACCESS_TOKEN"
   
   # Then get Instagram Business Account ID
   curl "https://graph.facebook.com/v21.0/{PAGE_ID}?fields=instagram_business_account&access_token=YOUR_ACCESS_TOKEN"
   ```
   The `id` field in the response is your `INSTAGRAM_IG_USER_ID`

**Testing Instagram Post Endpoint:**

```bash
curl -X POST http://localhost:3001/api/social/instagram/post-image \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "Futuristic MyDovo AI receptionist artwork, dark gradient, neon teal, minimal, hi-res",
    "caption": "Your new AI receptionist never misses a call. #mydovo #aireceptionist"
  }'
```

**Note:** The frontend runs on port 3001 by default. Adjust the port if your setup differs.

### Logging

- **Location:** `logs/combined.log` and `logs/error.log`
- **Format:** JSON (Winston)
- **Levels:** error, warn, info, debug
- **Correlation IDs:** Included in all logs for tracing

---

## Troubleshooting

### Services Won't Start

```bash
# Check Docker services
docker-compose ps

# Check logs
docker-compose logs api
docker-compose logs orchestrator

# Restart services
docker-compose restart
```

### Database Issues

```bash
# Test database connection
psql $DATABASE_URL -c "SELECT 1;"

# Reset database (WARNING: deletes all data)
docker-compose down -v
docker-compose up -d postgres
npm run migrate
```

### Queue Issues

```bash
# Test Redis connection
redis-cli -u $REDIS_URL ping

# Check queue status (if monitoring available)
# Or check Redis directly
redis-cli -u $REDIS_URL
> KEYS *
```

### Agent Not Running

```bash
# Check agent status via API
curl http://localhost:3000/api/agents

# Check orchestrator logs
docker-compose logs orchestrator

# Restart orchestrator
docker-compose restart orchestrator
```

---

## Documentation

- **[QUICKSTART.md](./docs/QUICKSTART.md)** - Get started in < 1 hour ⚡
- **[DEPLOYMENT_GUIDE.md](./DEPLOYMENT_GUIDE.md)** - Detailed deployment instructions
- **[AUTOMATION_BLUEPRINT.md](./AUTOMATION_BLUEPRINT.md)** - Complete system architecture
- **[docs/REPO_TRUTH_MAP.md](./docs/REPO_TRUTH_MAP.md)** - Codebase structure and truth map
- **[docs/SOCIAL_INTEGRATIONS.md](./docs/SOCIAL_INTEGRATIONS.md)** - Social media integration status
- **[docs/BACKEND_DECISION.md](./docs/BACKEND_DECISION.md)** - Backend architecture decision

## Contributing

### For New Developers

1. **Read [QUICKSTART.md](./docs/QUICKSTART.md)** - Get running in < 1 hour
2. **Review [Architecture at a Glance](#architecture-at-a-glance)** - Understand the system
3. **Check [docs/REPO_TRUTH_MAP.md](./docs/REPO_TRUTH_MAP.md)** - Understand codebase structure
4. **Run tests:** `npm test` - Verify everything works
5. **Start coding!** - See [Development](#development) section above

### Code Style

- **TypeScript:** Strict mode enabled, prefer types over `any`
- **Logging:** Use Winston logger, not `console.log`
- **Errors:** Use custom error classes from `shared/errors.ts`
- **Tests:** Add tests for new features

## Automation Loops

- **Coding Loop**: Continuous feature development and optimization
- **Marketing Loop**: Automated content creation and distribution
- **Posting Loop**: Scheduled social media publishing
- **Analytics Loop**: Real-time metrics tracking and reporting
- **Optimization Loop**: A/B testing and conversion improvements

## Deployment

```bash
# Build all services
npm run build

# Deploy to production
npm run deploy

# Monitor status
npm run status
```

## License

Proprietary - AAC Internal Use Only
#   a l l - i n  
 