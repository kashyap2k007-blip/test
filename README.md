
## Project Overview

This platform is a comprehensive, privacy-first, and professionally designed infrastructure for managing and providing access to medical and dental college admissions data across India. It integrates official data sources such as NMC, MCC, and DCI, delivering accurate seat allocation information, detailed college profiles, and advanced search and comparison tools.

## Features

- Core platform built with Next.js 14 and TypeScript
- Tailwind CSS styling with custom medical and dental themes
- Progressive Web App (PWA) with offline capabilities
- Responsive design optimized for mobile devices
- Universal search engine with autocomplete, fuzzy matching, and multi-filter support
- Professional UI with medical-grade color coding and accessibility compliance
- Detailed college profile views, including seat matrix, fees, bond policies, and recognition status
- Side-by-side college comparison tool with export options
- Analytical dashboards powered by Chart.js
- Secure admin suite with Google OAuth, drag-and-drop data upload, and a rigorous validation workflow
- Data privacy and security adhering to GDPR and DPDP Act standards
- Performance optimized with image compression, code splitting, and CDN deployment

## Tech Stack

- Next.js 14 with App Router
- TypeScript
- Tailwind CSS
- React Query
- Zustand for state management
- Chart.js for visualizations
- Anime.js for animations
- NextAuth.js for authentication
- Prisma ORM with PostgreSQL

## Getting Started

### Prerequisites

- Node.js v18 or above
- PostgreSQL database

### Installation

1. Clone the repository
2. Install dependencies:
   ```bash
   npm install
   ```
3. Set up environment variables (copy `.env.example` to `.env` and configure)
4. Run Prisma migrations and seed sample data:
   ```bash
   npx prisma migrate dev
   npx prisma db seed
   ```
5. Start the development server:
   ```bash
   npm run dev
   ```

Open [http://localhost:3000](http://localhost:3000) to view it in the browser.

## Admin Suite Usage

- Access the admin panel via `/admin-portal-secure-2025`
- Authenticate with Google OAuth
- Upload Excel/CSV/PDF files for medical and dental college data
- Use the validation queue to review and approve new data submissions
- Manage existing college records and seat allocations
- Monitor system health and audit logs

## Testing

- Unit tests with Jest and React Testing Library
- Integration and E2E tests with Cypress
- Performance audits with Lighthouse CI

Run tests via:

```bash
npm run test
```

## Deployment

- Continuous deployment set up with GitHub Actions
- Hosted on Vercel with global CDN
- Environment-specific configurations

## Contributing

Contributions are welcome! Please submit pull requests or open issues for enhancements and bug fixes.

## License

MIT License

## Contact

For any inquiries, please contact the project maintainer.

''' 

