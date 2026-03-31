# WealthWatch

## What This Is

WealthWatch is a full-stack budget manager website built with Angular for the frontend, Node.js for the backend, and Supabase for database and authentication. The application enables users to securely manage their finances through a comprehensive dashboard featuring interactive visualizations of income and expenses.

## Core Value

Users can securely track income and expenses with real-time visualizations to make informed financial decisions.

## Requirements

### Validated

<!-- Shipped and confirmed valuable. -->

(None yet — ship to validate)

### Active

<!-- Current scope. Building toward these. -->

- [ ] Secure login/register flow using Supabase Auth with Row Level Security (RLS)
- [ ] Monthly income and recurring expense tracking (rent, groceries, fuel)
- [ ] Dedicated section for miscellaneous entries (gifts, one-off repairs)
- [ ] Dashboard with net balance calculation (income minus expenses)
- [ ] Interactive doughnut chart for expense categorization
- [ ] Bar chart for year-to-date income vs expense trends
- [ ] Database schema with profiles, categories, and transactions tables
- [ ] Comprehensive documentation for deployment and setup
- [ ] Advanced budgeting with rollover calculations
- [ ] Export to CSV/PDF for tax/accounting
- [ ] Bill reminder emails
- [ ] Mobile-responsive design

### Out of Scope

<!-- Explicit boundaries. Includes reasoning to prevent re-adding. -->

- Real-time data synchronization - on-demand refresh is sufficient
- Complex transaction categorization - standard categories only
- Full social login - email/password authentication only
- Push notifications - email reminders only
- Customizable dashboard widgets - predefined charts only
- Phone authentication - not needed for this application

## Context

- Full-stack application using modern web technologies
- Supabase for database and authentication
- Angular Signals for reactive state management
- Chart.js or similar library for data visualization
- Need for comprehensive documentation for setup and deployment
- Security-focused implementation with RLS on all tables

## Constraints

- **Tech Stack**: Angular frontend, Node.js backend, Supabase database/auth
- **Security**: Row Level Security (RLS) required on all tables
- **Documentation**: Comprehensive setup guides required
- **Deployment**: Frontend to Vercel, backend to VPS/containerized service
- **Mobile**: Must be mobile-responsive

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Supabase Auth with RLS | Security requirement for financial data | ✓ Good |
| Standard transaction categorization | Balance between simplicity and functionality | ✓ Good |
| Email/password auth only | Simpler implementation with adequate security | ✓ Good |
| On-demand data refresh | Reduces complexity while meeting user needs | ✓ Good |

---
*Last updated: 2026-03-31 after initialization*