# TelePrime AI Lead Hunter

AI-powered SaaS application for lead hunting, CRM management, and sales automation.

## Features

- 🔍 **AI Lead Finder**: Search and discover leads by country, city, industry, keywords, company size, revenue, and technology
- 💼 **CRM Management**: Track leads through multiple stages (New, Qualified, Contacted, Replied, Meeting, Proposal, Negotiation, Won, Lost)
- 🤖 **AI-Powered Features**:
  - Cold email generation
  - LinkedIn message generation
  - Company research
  - Lead scoring
  - Follow-up automation
  - Meeting summaries
  - Proposal writing
- 📊 **Analytics Dashboard**: Real-time sales metrics, conversion rates, and performance insights
- 📧 **Email Integration**: Resend email service for reliable email delivery
- 💳 **Payment Processing**: Stripe integration for subscription management
- 🔐 **Security**: JWT authentication, RBAC, rate limiting, input validation
- 🎯 **Automation**: Follow-up reminders, task scheduling, campaign automation

## Tech Stack

### Frontend
- Next.js 15
- React 18
- TypeScript
- TailwindCSS
- shadcn/ui
- Framer Motion
- Recharts
- TanStack Table

### Backend
- FastAPI (Python)
- PostgreSQL
- Prisma ORM

### Authentication
- Clerk Authentication

### Infrastructure
- Vercel (Frontend)
- Railway (Backend)
- Supabase (File Storage)

## Getting Started

### Prerequisites
- Node.js 18+
- Python 3.9+
- PostgreSQL
- Redis (optional, for caching)

### Installation

1. Clone the repository
```bash
git clone https://github.com/Talal324/teleprime-ai-lead-hunter.git
cd teleprime-ai-lead-hunter
```

2. Install frontend dependencies
```bash
npm install
```

3. Install backend dependencies
```bash
cd backend
pip install -r requirements.txt
```

4. Set up environment variables
```bash
cp .env.example .env.local
# Edit .env.local with your configuration
```

5. Set up database
```bash
npx prisma db push
```

6. Run frontend
```bash
npm run dev
```

7. Run backend
```bash
cd backend
python main.py
```

The application will be available at `http://localhost:3000`

## Project Structure

```
teleprime-ai-lead-hunter/
├── app/                          # Next.js app directory
│   ├── (auth)/                  # Authentication pages
│   ├── (dashboard)/             # Dashboard pages
│   ├── (marketing)/             # Marketing pages
│   ├── api/                     # API routes
│   └── layout.tsx
├── components/                   # React components
│   ├── ui/                      # shadcn/ui components
│   ├── layout/                  # Layout components
│   ├── features/                # Feature components
│   └── common/                  # Common components
├── lib/                         # Utility functions
│   ├── api.ts                  # API client
│   ├── auth.ts                 # Auth utilities
│   ├── validation.ts           # Validation schemas
│   └── utils.ts                # General utilities
├── hooks/                       # React hooks
├── types/                       # TypeScript types
├── public/                      # Static assets
├── backend/                     # FastAPI backend
│   ├── app/
│   │   ├── main.py            # FastAPI app
│   │   ├── models/            # Database models
│   │   ├── schemas/           # Pydantic schemas
│   │   ├── routes/            # API routes
│   │   ├── services/          # Business logic
│   │   ├── middleware/        # Middleware
│   │   └── utils/             # Utilities
│   ├── requirements.txt
│   └── .env.example
├── prisma/
│   └── schema.prisma           # Database schema
├── tests/                       # Tests
├── docs/                        # Documentation
├── .env.example
├── next.config.js
├── tailwind.config.ts
├── tsconfig.json
├── package.json
└── README.md
```

## API Documentation

API documentation is available at `http://localhost:8000/docs` when running the backend.

## Database Schema

See `prisma/schema.prisma` for the complete database schema.

## Contributing

Please read our contributing guidelines before submitting PRs.

## License

MIT

## Support

For support, email support@teleprime.ai or open an issue on GitHub.
