# Tender Staffing MVP

A lean B2B platform that helps small companies bidding for government tenders quickly find and reserve freelancers to staff their bids.

**This is NOT a freelance marketplace and NOT a tender discovery tool.**

## Core Value Proposition

Turn a tender link into a bid-ready team within 48–72 hours through manual concierge matching.

## Quick Start

```bash
# Install dependencies
npm install

# Set up the database
npm run db:push

# Seed with demo data
npm run db:seed

# Start the development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

## Demo Accounts

| Role | Email | Password |
|------|-------|----------|
| Admin | admin@tenderstaffing.com | admin123 |
| Company 1 | contact@techbid.de | demo123 |
| Company 2 | info@nordicconsulting.se | demo123 |

## Architecture

### Tech Stack

- **Framework:** Next.js 14 (App Router)
- **Database:** SQLite via Prisma (easy to switch to Postgres)
- **Auth:** NextAuth.js with credentials (email/password)
- **Styling:** Tailwind CSS

### Data Models

```
User
├── id, email, name, companyName
├── role (COMPANY | ADMIN)
└── passwordHash

TenderRequest
├── tenderUrl, country, bidDeadline
├── rolesNeeded (JSON array)
├── estimatedDuration, securityClearance, notes
├── status (REQUESTED → IN_PROGRESS → MATCHED → COMMITTED)
└── companyId → User

FreelancerProfile
├── name, email, roles (JSON), skills
├── publicSectorExp, availableFrom/Until
├── dailyRateMin/Max, location, languages
├── adminNotes, isActive
└── (no User account - invite-only, responds via email token)

TenderAssignment
├── tenderId, freelancerId, roleName
├── proposedRate, commitmentStatus
├── commitmentToken, tokenExpires
└── responseNote, respondedAt
```

### Status Flow

```
REQUESTED       → Company submitted, awaiting admin review
IN_PROGRESS     → Admin is matching freelancers
MATCHED         → All roles have assigned freelancers
PENDING_COMMIT  → Waiting for freelancer commitment responses
COMMITTED       → All freelancers confirmed
PARTIALLY_COMMITTED → Some committed, some declined
CANCELLED       → Tender cancelled or expired
```

## User Flows

### Company Flow
1. Sign in with email/password
2. Submit tender request with URL, deadline, roles needed
3. View request status and assigned freelancers
4. See commitment confirmations

### Admin Flow
1. Sign in with email/password
2. View all tender requests on dashboard
3. Browse freelancer pool
4. Assign freelancers to tender roles
5. Monitor commitment responses
6. Manually update tender status

### Freelancer Flow (No Account)
1. Receive commitment token URL (logged to console in demo)
2. Click unique link to view opportunity details
3. Accept or decline with optional note
4. Response recorded, tender status updated

## API Routes

### Tenders
- `GET /api/tenders` - List tenders (filtered by role)
- `POST /api/tenders` - Create tender request (company)
- `GET /api/tenders/[id]` - Get tender details
- `PATCH /api/tenders/[id]` - Update status (admin)
- `DELETE /api/tenders/[id]` - Cancel tender

### Freelancers (Admin only)
- `GET /api/freelancers` - List all freelancers
- `POST /api/freelancers` - Add freelancer
- `GET /api/freelancers/[id]` - Get freelancer details
- `PATCH /api/freelancers/[id]` - Update freelancer
- `DELETE /api/freelancers/[id]` - Deactivate freelancer

### Assignments (Admin only)
- `GET /api/assignments` - List assignments
- `POST /api/assignments` - Create assignment (logs email to console)
- `DELETE /api/assignments/[id]` - Remove assignment

### Commitment (Public - token-based)
- `GET /api/commitment/[token]` - Get assignment details
- `POST /api/commitment/[token]` - Submit response

## Environment Variables

```env
# Database
DATABASE_URL="file:./dev.db"

# NextAuth
NEXTAUTH_SECRET="generate-with-openssl-rand-base64-32"
NEXTAUTH_URL="http://localhost:3000"

# App
APP_URL="http://localhost:3000"
```

## MVP Tradeoffs (Intentional)

### What We Built
- Simple email/password authentication with demo accounts
- Manual matching by human admin (concierge model)
- Token-based freelancer commitment (no account needed)
- Simple status tracking
- Console-logged emails for demo

### What We Didn't Build (Post-MVP)
- Email delivery (Resend/SendGrid integration)
- Automated matching / AI recommendations
- Freelancer self-registration
- In-app messaging / chat
- Payments / escrow / invoicing
- Ratings and reviews
- Tender scraping / aggregation
- Public freelancer search

## Post-MVP TODOs

When ready to scale:

1. **Email Integration**
   - Add Resend/SendGrid for commitment emails
   - Email templates management

2. **Freelancer Onboarding**
   - Self-registration with vetting workflow
   - Profile verification

3. **Enhanced Matching**
   - Search/filter by skills, availability, rate
   - AI-assisted recommendations

4. **Communication**
   - In-app messaging
   - Notification preferences

5. **Contracts & Payments**
   - Digital contract signing
   - Payment processing

6. **Scale Infrastructure**
   - Switch SQLite → Postgres
   - Add caching (Redis)

## Project Structure

```
tender-staffing-mvp/
├── app/
│   ├── (company)/          # Company-only pages
│   │   └── tenders/
│   ├── admin/              # Admin dashboard
│   │   ├── tenders/
│   │   └── freelancers/
│   ├── api/                # API routes
│   │   ├── auth/
│   │   ├── tenders/
│   │   ├── freelancers/
│   │   ├── assignments/
│   │   └── commitment/
│   ├── auth/               # Auth pages
│   ├── commitment/         # Freelancer response page
│   └── page.tsx            # Home (company dashboard)
├── components/             # Shared components
├── lib/                    # Utilities
├── prisma/
│   ├── schema.prisma
│   └── seed.ts
└── types/
```

## License

Proprietary - All rights reserved
