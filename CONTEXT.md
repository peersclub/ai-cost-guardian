# AI Cost Guardian - Project Context

## Project Overview

**AI Cost Guardian** (also known as AI Credit Tracker) is an enterprise AI usage tracking and cost optimization platform. The project helps companies track, monitor, and optimize their AI API spending across multiple providers including OpenAI, Claude (Anthropic), Gemini (Google), Grok, and Perplexity.

**Repository**: https://github.com/peersclub/AIcostguardian.com.git

---

## Architecture Overview

This repository contains **TWO SEPARATE APPLICATIONS**:

### 1. Marketing Website (Root Level)
- **Location**: `/` (root directory)
- **Framework**: Vite + React + TypeScript
- **UI Library**: shadcn-ui + Tailwind CSS
- **Purpose**: Landing page, marketing content, blogs, legal pages
- **Built with**: Lovable (https://lovable.dev)

### 2. Main Application (Next.js)
- **Location**: `/ai-credit-tracker/`
- **Framework**: Next.js 14 + React + TypeScript
- **UI Library**: shadcn-ui + Tailwind CSS
- **Purpose**: Core dashboard, AI usage tracking, analytics, team management
- **Authentication**: NextAuth.js

### 3. Website Frontend Module
- **Location**: `/website-fe/`
- **Content**: Email service utilities
- **Purpose**: Shared services for email notifications

---

## Technology Stack

### Marketing Website (Root)
```json
{
  "framework": "Vite",
  "language": "TypeScript",
  "ui": "React 18",
  "styling": "Tailwind CSS + shadcn-ui",
  "routing": "React Router DOM",
  "state": "TanStack Query (React Query)",
  "forms": "React Hook Form + Zod"
}
```

**Key Dependencies**:
- `@radix-ui/*` - Headless UI components
- `react-router-dom` - Client-side routing
- `@tanstack/react-query` - Server state management
- `lucide-react` - Icons
- `recharts` - Charts and visualizations

### Next.js Application (`/ai-credit-tracker/`)
```json
{
  "framework": "Next.js 14",
  "language": "TypeScript",
  "ui": "React 18",
  "styling": "Tailwind CSS + shadcn-ui",
  "auth": "NextAuth.js",
  "ai_sdks": [
    "@anthropic-ai/sdk",
    "openai",
    "@google/generative-ai"
  ]
}
```

**Key Dependencies**:
- `next-auth` - Authentication
- `@anthropic-ai/sdk` - Claude API client
- `openai` - OpenAI API client
- `@google/generative-ai` - Gemini API client
- `recharts` - Data visualization

---

## Directory Structure

```
ai-cost-guardian/
├── .git/                           # Git repository
├── .gitignore                      # Git ignore rules
│
├── # MARKETING WEBSITE (Vite/React)
├── src/                            # Marketing website source
│   ├── components/                 # Reusable React components
│   ├── pages/                      # Page components
│   │   ├── Index.tsx              # Landing page
│   │   ├── About.tsx              # About page
│   │   ├── terms-and-conditions.tsx
│   │   ├── privacy-and-policies.tsx
│   │   ├── faqs.tsx
│   │   ├── disclaimers.tsx
│   │   └── blogs/                 # Blog pages
│   │       ├── BlogListPage.tsx
│   │       └── BlogDetailPage.tsx
│   ├── hooks/                     # Custom React hooks
│   ├── lib/                       # Utility libraries
│   ├── types/                     # TypeScript type definitions
│   ├── utils/                     # Utility functions
│   ├── App.tsx                    # Root component with routing
│   ├── main.tsx                   # Entry point
│   └── index.css                  # Global styles
│
├── public/                         # Static assets (images, meta)
│   ├── images/
│   ├── meta/
│   └── waitlist/
│
├── # MAIN APPLICATION (Next.js)
├── ai-credit-tracker/              # Next.js application
│   ├── app/                       # Next.js App Router
│   │   ├── page.tsx              # Homepage (marketing hero)
│   │   ├── layout.tsx            # Root layout
│   │   ├── globals.css           # Global styles
│   │   │
│   │   ├── # Pages
│   │   ├── dashboard/            # Main dashboard
│   │   ├── usage/                # Usage analytics
│   │   ├── alerts/               # Alert management
│   │   ├── team/                 # Team management
│   │   ├── settings/             # User settings
│   │   ├── billing/              # Billing and subscriptions
│   │   ├── upgrade/              # Upgrade flow
│   │   ├── integrations/         # API integrations
│   │   │
│   │   ├── # Auth Pages
│   │   ├── login/                # Login page
│   │   ├── login-demo/           # Demo login
│   │   ├── signup/               # Registration
│   │   ├── onboarding/           # User onboarding
│   │   ├── auth/                 # Auth pages
│   │   │
│   │   ├── # Marketing Pages
│   │   ├── about/                # About
│   │   ├── features/             # Features
│   │   ├── pricing/              # Pricing
│   │   ├── enterprise/           # Enterprise plan
│   │   ├── agencies/             # For agencies
│   │   ├── startups/             # For startups
│   │   ├── resources/            # Resources
│   │   ├── security/             # Security info
│   │   │
│   │   ├── # Testing
│   │   ├── test/                 # Test pages
│   │   ├── settings-test/        # Settings test
│   │   │
│   │   └── api/                  # API Routes
│   │       ├── auth/[...nextauth]/route.ts  # NextAuth
│   │       ├── alerts/           # Alert APIs
│   │       │   ├── notifications/route.ts
│   │       │   ├── rules/route.ts
│   │       │   └── active/route.ts
│   │       ├── team/             # Team management APIs
│   │       │   ├── members/route.ts
│   │       │   └── stats/route.ts
│   │       ├── subscription/     # Subscription APIs
│   │       │   ├── upgrade/route.ts
│   │       │   └── status/route.ts
│   │       ├── claude/           # Claude API integration
│   │       │   ├── test/route.ts
│   │       │   └── usage/route.ts
│   │       ├── claude-admin/     # Claude Admin API
│   │       │   ├── test/route.ts
│   │       │   ├── usage/route.ts
│   │       │   ├── version/route.ts
│   │       │   ├── api-keys/route.ts
│   │       │   ├── users/route.ts
│   │       │   ├── organization/route.ts
│   │       │   └── billing/route.ts
│   │       ├── gemini/           # Gemini API integration
│   │       │   ├── test/route.ts
│   │       │   └── usage/route.ts
│   │       └── perplexity/       # Perplexity API integration
│   │           └── test/route.ts
│   │
│   ├── components/               # React components
│   │   ├── AuthWrapper.tsx
│   │   ├── LoginRequired.tsx
│   │   ├── Navigation.tsx
│   │   ├── SessionProvider.tsx
│   │   └── ui/                  # shadcn-ui components
│   │
│   ├── lib/                     # Library code
│   │   ├── auth-config.ts       # NextAuth configuration
│   │   ├── usage-tracker.ts     # AI usage tracking
│   │   ├── subscription.ts      # Subscription management
│   │   ├── api-key-store.ts     # API key management
│   │   ├── utils.ts             # Utilities
│   │   │
│   │   ├── # AI Provider Clients
│   │   ├── claude-client.ts     # Claude API client
│   │   ├── claude-admin-client.ts  # Claude Admin API
│   │   ├── openai-client.ts     # OpenAI client
│   │   ├── gemini-client.ts     # Gemini client
│   │   └── grok-client.ts       # Grok client
│   │
│   ├── types/                   # TypeScript types
│   ├── middleware.ts            # Next.js middleware
│   ├── package.json             # Dependencies
│   ├── next.config.js           # Next.js config
│   ├── tailwind.config.js       # Tailwind config
│   ├── tsconfig.json            # TypeScript config
│   │
│   └── # Documentation
│       ├── AUTHENTICATION_SETUP.md
│       └── CLAUDE_API_INTEGRATION.md
│
├── # SHARED SERVICES
├── website-fe/                   # Website frontend services
│   └── emailService.ts          # Email utilities
│
├── # ROOT CONFIG FILES
├── package.json                 # Root package.json (Vite app)
├── package-lock.json
├── bun.lockb                    # Bun lock file
├── vite.config.ts              # Vite configuration
├── tsconfig.json               # TypeScript config
├── tsconfig.app.json
├── tsconfig.node.json
├── tailwind.config.ts          # Tailwind config
├── postcss.config.js           # PostCSS config
├── eslint.config.js            # ESLint config
├── components.json             # shadcn-ui config
├── index.html                  # HTML entry point
│
├── # DOCUMENTATION
├── README.md                   # Lovable project readme
├── EMAIL_SETUP.md             # Email configuration guide
├── BACKEND_EMAIL_SETUP.md     # Backend email setup
│
└── # SCRIPTS
    ├── start-server.sh         # Server startup script
    ├── test-email.js           # Email testing script
    └── test-waitlist.js        # Waitlist testing script
```

---

## Core Features

### 1. AI Usage Tracking
**Location**: `ai-credit-tracker/lib/usage-tracker.ts`

Tracks usage across multiple AI providers:
- **Supported Providers**: Claude, OpenAI, Gemini, Grok, Perplexity
- **Metrics Tracked**:
  - Total API calls
  - Input/output tokens
  - Real-time cost calculations
  - Model-specific breakdowns
  - Time-based analytics

**Data Storage**: Currently in-memory (demo mode) with sample data generation

### 2. AI Provider Integrations

#### Claude (Anthropic)
- **Client**: `ai-credit-tracker/lib/claude-client.ts`
- **Models Supported**:
  - Claude 3.5 Sonnet ($3/$15 per M tokens)
  - Claude 3.5 Haiku ($0.80/$4 per M tokens)
  - Claude 3 Opus ($15/$75 per M tokens)
- **Features**: Real-time usage tracking, cost calculation, API testing

#### Claude Admin API
- **Client**: `ai-credit-tracker/lib/claude-admin-client.ts`
- **Features**: Organization management, user management, API key management

#### OpenAI
- **Client**: `ai-credit-tracker/lib/openai-client.ts`
- **SDK**: `openai` npm package

#### Gemini (Google)
- **Client**: `ai-credit-tracker/lib/gemini-client.ts`
- **SDK**: `@google/generative-ai`

#### Grok
- **Client**: `ai-credit-tracker/lib/grok-client.ts`

### 3. Dashboard
**Location**: `ai-credit-tracker/app/dashboard/`

Features:
- Real-time Claude usage dashboard
- Live/pause mode with auto-refresh
- API status indicators
- Usage overview cards (calls, tokens, costs)
- Time-based usage breakdown
- Model-specific analytics
- Interactive API testing interface

### 4. Usage Analytics
**Location**: `ai-credit-tracker/app/usage/`

Multi-tab interface:
- **Overview**: Summary statistics and daily trends
- **Models**: Compare usage across AI models
- **History**: Recent API calls with details
- **Insights**: Cost optimization tips and usage patterns

Time range filtering: 1 day, 7 days, 30 days

### 5. Alerts & Notifications
**Location**: `ai-credit-tracker/app/alerts/`

API Routes:
- `/api/alerts/notifications` - Notification management
- `/api/alerts/rules` - Alert rule configuration
- `/api/alerts/active` - Active alerts

### 6. Team Management
**Location**: `ai-credit-tracker/app/team/`

API Routes:
- `/api/team/members` - Team member management
- `/api/team/stats` - Team usage statistics

Features:
- User limits
- Role-based access
- Team usage insights

### 7. Subscription & Billing
**Locations**:
- `ai-credit-tracker/app/billing/`
- `ai-credit-tracker/app/upgrade/`
- `ai-credit-tracker/lib/subscription.ts`

API Routes:
- `/api/subscription/upgrade` - Upgrade subscription
- `/api/subscription/status` - Check subscription status

### 8. Authentication
**Framework**: NextAuth.js
**Config**: `ai-credit-tracker/lib/auth-config.ts`
**API Route**: `ai-credit-tracker/app/api/auth/[...nextauth]/route.ts`

Components:
- `AuthWrapper.tsx` - Authentication wrapper
- `LoginRequired.tsx` - Protected route wrapper
- `SessionProvider.tsx` - Session context provider

Pages:
- `/login` - Login page
- `/login-demo` - Demo login
- `/signup` - User registration
- `/onboarding` - New user onboarding

### 9. Integrations
**Location**: `ai-credit-tracker/app/integrations/`

Manage API integrations with:
- OpenAI
- Claude (Anthropic)
- Gemini (Google)
- Grok
- Perplexity

### 10. Settings
**Location**: `ai-credit-tracker/app/settings/`

User configuration:
- API key management
- Notification preferences
- Usage limits
- Account settings

---

## API Routes Reference

### Authentication
- `POST /api/auth/[...nextauth]` - NextAuth endpoints

### Alerts
- `GET /api/alerts/notifications` - Get notifications
- `POST /api/alerts/notifications` - Create notification
- `GET /api/alerts/rules` - Get alert rules
- `POST /api/alerts/rules` - Create alert rule
- `GET /api/alerts/active` - Get active alerts

### Team
- `GET /api/team/members` - List team members
- `POST /api/team/members` - Add team member
- `GET /api/team/stats` - Team usage statistics

### Subscription
- `POST /api/subscription/upgrade` - Upgrade plan
- `GET /api/subscription/status` - Check status

### Claude
- `POST /api/claude/test` - Test Claude API
- `GET /api/claude/usage` - Get usage statistics

### Claude Admin
- `POST /api/claude-admin/test` - Test Admin API
- `GET /api/claude-admin/usage` - Usage stats
- `GET /api/claude-admin/version` - SDK version
- `GET /api/claude-admin/api-keys` - List API keys
- `GET /api/claude-admin/users` - List users
- `GET /api/claude-admin/organization` - Org details
- `GET /api/claude-admin/billing` - Billing info

### Gemini
- `POST /api/gemini/test` - Test Gemini API
- `GET /api/gemini/usage` - Usage statistics

### Perplexity
- `POST /api/perplexity/test` - Test Perplexity API

---

## Key Files

### Configuration Files
- `/package.json` - Vite app dependencies
- `/ai-credit-tracker/package.json` - Next.js app dependencies
- `/vite.config.ts` - Vite configuration
- `/ai-credit-tracker/next.config.js` - Next.js configuration
- `/tailwind.config.ts` - Tailwind CSS configuration
- `/components.json` - shadcn-ui configuration
- `/eslint.config.js` - ESLint rules

### Entry Points
- `/src/main.tsx` - Vite app entry
- `/src/App.tsx` - React app with routing
- `/ai-credit-tracker/app/layout.tsx` - Next.js root layout
- `/ai-credit-tracker/app/page.tsx` - Next.js homepage
- `/index.html` - HTML template

### Core Libraries
- `/ai-credit-tracker/lib/usage-tracker.ts` - Central usage tracking
- `/ai-credit-tracker/lib/claude-client.ts` - Claude SDK wrapper
- `/ai-credit-tracker/lib/openai-client.ts` - OpenAI SDK wrapper
- `/ai-credit-tracker/lib/gemini-client.ts` - Gemini SDK wrapper
- `/ai-credit-tracker/lib/auth-config.ts` - NextAuth configuration
- `/ai-credit-tracker/lib/subscription.ts` - Subscription logic
- `/ai-credit-tracker/lib/api-key-store.ts` - API key management

### Documentation
- `/README.md` - Lovable project info
- `/ai-credit-tracker/CLAUDE_API_INTEGRATION.md` - Claude integration guide
- `/ai-credit-tracker/AUTHENTICATION_SETUP.md` - Auth setup guide
- `/EMAIL_SETUP.md` - Email configuration
- `/BACKEND_EMAIL_SETUP.md` - Backend email setup

### Utilities
- `/start-server.sh` - Server startup script
- `/test-email.js` - Email testing utility
- `/test-waitlist.js` - Waitlist testing utility
- `/website-fe/emailService.ts` - Email service module

---

## Development Workflow

### Running the Marketing Website
```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

### Running the Next.js Application
```bash
# Navigate to Next.js app
cd ai-credit-tracker

# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Start production server
npm start
```

---

## Environment Variables

### Next.js Application (`.env.local`)
```bash
# AI Provider API Keys
ANTHROPIC_API_KEY="sk-ant-api03-..."
OPENAI_API_KEY="sk-..."
GOOGLE_API_KEY="..."

# NextAuth
NEXTAUTH_URL="http://localhost:3000"
NEXTAUTH_SECRET="..."

# Database (if configured)
DATABASE_URL="..."
```

---

## Deployment

### Marketing Website
- Platform: Lovable
- URL: https://lovable.dev/projects/152bfe01-6f71-4a2c-8732-5680810e7b1a
- Deployment: Automatic via Lovable

### Next.js Application
- Platform: TBD (Vercel recommended)
- Build command: `cd ai-credit-tracker && npm run build`
- Output directory: `ai-credit-tracker/.next`

---

## Git Branches

**Current Branch**: `claude/aicostguardian-setup-011CUpBfdZYNBcKZonLtHPWV`

**Branch Naming Convention**: `claude/<project>-<task>-<session-id>`

---

## Key Integrations & Services

### 1. Lovable
- Low-code platform for the marketing website
- Auto-commits changes to this repository
- Project URL: https://lovable.dev/projects/152bfe01-6f71-4a2c-8732-5680810e7b1a

### 2. NextAuth.js
- Authentication framework
- Supports multiple providers
- Session-based user isolation

### 3. shadcn-ui
- Component library based on Radix UI
- Tailwind CSS styling
- Used in both applications

### 4. AI Provider SDKs
- **Anthropic SDK**: `@anthropic-ai/sdk`
- **OpenAI SDK**: `openai`
- **Google Generative AI**: `@google/generative-ai`

---

## Cost Optimization Features

### Tracked Metrics
- Total API calls per provider
- Input/output token usage
- Real-time cost calculations
- Model-specific cost breakdowns
- Daily/weekly/monthly trends

### Optimization Tools
- Model comparison (cost vs performance)
- Usage pattern analysis
- Cost optimization recommendations
- Budget alerts (planned)
- Spending limit enforcement (planned)

### Sample Pricing Data

#### Claude (Anthropic)
| Model | Input | Output |
|-------|-------|--------|
| Claude 3.5 Sonnet | $3/M tokens | $15/M tokens |
| Claude 3.5 Haiku | $0.80/M tokens | $4/M tokens |
| Claude 3 Opus | $15/M tokens | $75/M tokens |

---

## Testing

### Email Testing
```bash
node test-email.js
```

### Waitlist Testing
```bash
node test-waitlist.js
```

### API Testing
- Built-in testing interfaces in dashboard
- Test endpoints: `/api/*/test`

---

## Future Enhancements

### Planned Features
1. **Database Integration**: Move from in-memory to persistent storage (PostgreSQL/MongoDB)
2. **Budget Alerts**: Automated spending alerts via email/Slack
3. **Export Features**: CSV/PDF export for usage reports
4. **Advanced Visualizations**: Enhanced charts and graphs
5. **Multi-organization Support**: Manage multiple organizations
6. **API Rate Limiting**: Prevent excessive usage
7. **Webhook Integration**: Real-time notifications
8. **SSO Integration**: Enterprise authentication

### Technical Improvements
- Database schema design
- Caching layer (Redis)
- Background job processing
- Comprehensive test suite
- CI/CD pipeline
- Performance monitoring
- Error tracking (Sentry)

---

## Support & Resources

### Documentation
- See `/ai-credit-tracker/CLAUDE_API_INTEGRATION.md` for Claude integration details
- See `/ai-credit-tracker/AUTHENTICATION_SETUP.md` for auth configuration
- See `/EMAIL_SETUP.md` for email configuration

### External Resources
- [Next.js Documentation](https://nextjs.org/docs)
- [Lovable Documentation](https://docs.lovable.dev)
- [Anthropic Claude API](https://docs.anthropic.com)
- [OpenAI API](https://platform.openai.com/docs)
- [Google Gemini API](https://ai.google.dev/docs)

---

## Project Status

**Status**: Active Development
**Version**: 0.1.0 (Next.js app), 0.0.0 (Vite app)
**Last Updated**: 2025-11-05

### Recent Changes
- Initial commit with complete codebase
- Full Claude API integration
- Multi-provider support
- Dashboard and analytics pages
- Authentication setup

### Active Development Areas
- Testing and refinement
- Database integration planning
- Production deployment preparation
- Additional AI provider integrations

---

## Notes

- The project uses **in-memory storage** for usage data (demo mode)
- Sample data is generated for demonstration purposes
- Production deployment requires database setup
- API keys must be configured in environment variables
- Both applications share UI components via shadcn-ui
- The marketing website can be edited via Lovable platform
- The Next.js app is the primary application for tracking

---

**Last Updated**: 2025-11-05
**Maintained by**: PeersClub Team
