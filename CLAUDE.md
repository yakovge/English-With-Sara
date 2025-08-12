# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is the **English Program in Yerucham** website - a bilingual (Hebrew/English) educational platform serving parents, educators, and community members. The project is transitioning from an NCM business portfolio template to a dedicated English education program website.

### Key Audiences
- **Parents**: Seeking program information and educational resources
- **Educators**: Managing daily operations through protected dashboard
- **Community**: Learning about involvement opportunities
- **Administrators**: Overseeing program operations and reporting

## Development Commands

```bash
# Install dependencies
npm install

# Run development server with Turbopack (fast refresh)
npm run dev

# Build for production
npm run build

# Start production server
npm run start

# Run linting
npm run lint
```

## Architecture

### Technology Stack
- **Framework**: Next.js 15.3.1 with App Router
- **Authentication**: Clerk (Google OAuth + Email/Password)
- **Database**: MongoDB Atlas with Mongoose ODM
- **Styling**: TailwindCSS v4 + shadcn/ui components
- **Charts**: Recharts-based visualization components
- **Theme**: next-themes for dark/light mode
- **Fonts**: Google Outfit font

### Project Structure
```
src/
├── app/                    # Next.js App Router pages
│   ├── dashboard/         # Protected educator dashboard
│   ├── sign-in/          # Clerk authentication pages
│   └── sign-up/
├── components/
│   ├── charts/           # Area, Bar, Line, Pie chart components
│   ├── ui/               # shadcn/ui components
│   ├── header.tsx        # Main navigation with mobile drawer
│   └── theme-toggle.tsx  # Dark/light mode switcher
├── lib/
│   ├── dbConnect.ts      # MongoDB connection with caching
│   └── utils.ts          # Helper utilities (cn function)
└── middleware.ts         # Clerk auth middleware for route protection
```

### Authentication Flow
- **Middleware**: `src/middleware.ts` protects routes using Clerk
- **Public Routes**: Homepage, sign-in, sign-up, API test endpoints
- **Protected Routes**: All `/dashboard/*` paths require authentication
- **User Data**: Access via `@clerk/nextjs/server` helpers (`auth()`, `currentUser()`)

### Database Configuration
- **Connection**: MongoDB Atlas via `MONGODB_URI` environment variable
- **Caching**: Global mongoose connection cache prevents multiple connections
- **Models**: To be implemented for Users, Students, TimeTracking, Assessments, etc.

### Bilingual Implementation (Planned)
- **Languages**: Hebrew (default, RTL) and English (LTR)
- **i18n**: To be implemented with language toggle component
- **Content**: Dual-language support for all public pages

## Key Implementation Details

### Environment Variables Required
```env
# Clerk Authentication
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL=/dashboard
NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL=/dashboard

# MongoDB Atlas
MONGODB_URI=
MONGODB_DB_NAME=
```

### Component Patterns

#### Server Components with Auth
```typescript
import { auth, currentUser } from "@clerk/nextjs/server";

export default async function Page() {
  const session = await auth();
  const user = await currentUser();
  // Use user data in server component
}
```

#### Client Components with Hydration Safety
```typescript
"use client"
import { useState, useEffect } from "react"

export function Component() {
  const [mounted, setMounted] = useState(false)
  
  useEffect(() => {
    setMounted(true)
  }, [])
  
  if (!mounted) {
    return <StaticVersion />  // Prevents hydration mismatches
  }
  
  return <InteractiveVersion />
}
```

### Styling Conventions
- **Utility Classes**: TailwindCSS utilities preferred
- **Component Variants**: Using `class-variance-authority` (cva)
- **Theme Colors**: CSS variables in `globals.css` for consistency
- **Glassmorphism**: Background blur effects with transparency

## Current Status & Transition

### From NCM Portfolio → English Program
The codebase is transitioning from a business portfolio to an educational platform:
- Dashboard currently shows business metrics (to be replaced with educational data)
- YUV.AI branding to be replaced with English Program branding
- Yuval Avidani bio section to be replaced with program information

### Implemented Features
- ✅ Next.js setup with TypeScript
- ✅ Clerk authentication integration
- ✅ MongoDB connection setup
- ✅ TailwindCSS v4 with shadcn/ui
- ✅ Responsive header with mobile drawer
- ✅ Dark/light theme toggle
- ✅ Chart components (Area, Bar, Line, Pie)
- ✅ Protected route middleware

### Pending Implementation
- ⏳ Bilingual (Hebrew/English) support with RTL
- ⏳ Public pages (About, Team, Programs, Impact, Resources)
- ⏳ Educator dashboard features:
  - Time tracking system
  - Student management
  - Assessment tools
  - Budget/materials requests
  - Calendar management
  - Reporting system
- ⏳ MongoDB schemas and models
- ⏳ Content management for dual languages

## Important Notes

### Mobile-First Design
- Components use responsive breakpoints (sm, md, lg)
- Mobile drawer navigation implemented in header
- Charts are responsive with custom mobile configurations

### Performance Considerations
- Using Turbopack for faster development builds (`--turbopack` flag)
- MongoDB connection caching to prevent connection exhaustion
- Image optimization with Next.js Image component (picsum.photos configured)

### Security
- All routes except public pages require authentication via Clerk
- MongoDB connection uses secure Atlas cluster
- Environment variables for sensitive configuration
- Role-based access control planned for educator features