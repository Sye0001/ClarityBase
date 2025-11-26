# Clarity Base

The verified agent-only database that helps Australian real estate professionals identify scammers and time-wasters before they strike.

## Features

- 🔒 **Verified Agents Only** - Australian real estate license verification
- 📱 **SMS Search** - Text a name, get instant reports on your phone
- 👥 **Team Collaboration** - Share insights with your agency
- 📊 **Analytics Dashboard** - Track trends and protect your business
- 🔐 **Secure & Private** - Anonymous reporting with 2FA protection

## Quick Start

### For Users

1. Visit [claritybase.com](https://claritybase.com)
2. Sign up with your Australian real estate license number
3. Get verified automatically (valid licenses only)
4. Start searching and reporting contacts

### For Developers

#### Prerequisites

- Node.js 18+
- Supabase account
- Stripe account (for payments)
- Twilio account (for SMS feature)

#### Environment Variables

Copy `.env.example` to `.env.local` and fill in your credentials:

\`\`\`bash
cp .env.example .env.local
\`\`\`

Required variables:
- `SUPABASE_URL` - Your Supabase project URL
- `SUPABASE_ANON_KEY` - Supabase anonymous key
- `SUPABASE_SERVICE_ROLE_KEY` - Supabase service role key
- `STRIPE_SECRET_KEY` - Stripe secret key
- `STRIPE_PUBLISHABLE_KEY` - Stripe publishable key
- `TWILIO_ACCOUNT_SID` - Twilio account SID
- `TWILIO_AUTH_TOKEN` - Twilio auth token
- `TWILIO_PHONE_NUMBER` - Your Twilio phone number

#### Installation

\`\`\`bash
# Install dependencies
npm install

# Run database migrations
# SQL files are in /scripts folder
# Run them in order in your Supabase SQL editor

# Start development server
npm run dev
\`\`\`

Visit [http://localhost:3000](http://localhost:3000)

#### Deployment

Deploy to Vercel with one click:

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new)

Or manually:

\`\`\`bash
vercel --prod
\`\`\`

## Documentation

- [SMS Setup Guide](./SMS_SETUP_GUIDE.md) - Configure SMS search feature
- [Production Deployment](./DEPLOYMENT_GUIDE.md) - Go-live checklist
- [Stripe Configuration](./STRIPE_SETUP_GUIDE.md) - Payment setup
- [Features Overview](./FEATURES.md) - Complete feature list

## Tech Stack

- **Framework**: Next.js 14 (App Router)
- **Database**: Supabase (PostgreSQL)
- **Authentication**: Supabase Auth with 2FA
- **Payments**: Stripe
- **SMS**: Twilio
- **Storage**: Vercel Blob
- **Email**: Resend
- **Styling**: Tailwind CSS v4
- **UI Components**: Radix UI + shadcn/ui
- **Hosting**: Vercel

## Project Structure

\`\`\`
├── app/
│   ├── actions/          # Server actions
│   ├── api/              # API routes
│   ├── auth/             # Authentication pages
│   ├── dashboard/        # Main dashboard
│   ├── settings/         # Settings pages
│   └── ...
├── components/           # React components
│   ├── ui/              # UI components
│   └── ...
├── lib/                 # Utilities and configs
├── scripts/             # Database migrations
└── public/              # Static assets
\`\`\`

## Security

- Row-Level Security (RLS) enabled on all tables
- Two-factor authentication (2FA) support
- Encrypted environment variables
- HTTPS-only in production
- Regular security audits

## Contributing

We welcome contributions! Please:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## License

Proprietary - All rights reserved

## Support

- Email: support@claritybase.com
- Website: [claritybase.com](https://claritybase.com)

## Acknowledgments

Built with ❤️ for Australian real estate professionals

Special thanks to:
- Vercel for hosting and deployment
- Supabase for database and auth
- Stripe for payment processing
- Twilio for SMS functionality
# ClarityBase
