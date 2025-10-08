# Cybaem Tech - Corporate Website

## Overview
This is the official corporate website for Cybaem Tech, a technology solutions company. The website is built with React, TypeScript, and Vite, featuring a modern UI with Tailwind CSS and shadcn/ui components.

## Project Structure
- **Frontend**: React 18 + TypeScript + Vite
- **UI Framework**: Tailwind CSS + shadcn/ui components
- **Routing**: React Router DOM
- **Forms**: React Hook Form with Zod validation
- **State Management**: TanStack Query (React Query)

## Recent Changes (October 3, 2025)
- **Project Import Complete**: Successfully imported and configured fresh GitHub clone in Replit environment
- **Dependencies**: Installed all npm dependencies (475 packages)
- **Environment Setup**: 
  - Vite configuration verified with proper settings: host 0.0.0.0, port 5000, allowedHosts: true for Replit proxy
  - Frontend workflow configured and running successfully
  - Development server verified working with Vite HMR
- **Deployment Configuration**: 
  - Deployment target: autoscale (stateless web application)
  - Build command: `npm run build`
  - Run command: `npx vite preview --host 0.0.0.0 --port 5000`
- **Testing**: Website verified loading correctly through Replit proxy - homepage displays with full navigation, hero section, certifications badges, and all UI elements functional
- **Backend Note**: contact-backend.js file exists for email functionality but is optional - requires SMTP environment variables if used
- **UI/UX Improvements**:
  - Reduced vertical spacing across all home page sections by ~40% for more compact, professional layout
  - Added new "Services We Provide" carousel section with 4-card layout and navigation
  - All section titles redesigned with consistent styling (split white/primary color, blue underline)
  - Carousel features: displays 4 service cards per view, moves 4 cards at a time, includes navigation arrows and slide indicators

## Development Setup
The project runs on port 5000 in development mode. The Vite dev server is configured to work with Replit's proxy system.

### Commands
- `npm run dev` - Start development server on port 5000
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint

## Key Features
- Multi-page application with routing
- Interactive service carousel showcasing 8 core services with 4-card carousel navigation
- Contact form with captcha validation
- Blog section
- Service pages (Cloud Solutions, Cybersecurity, AI/Data Analytics, etc.)
- Industries section
- Careers and company information pages
- SEO optimized with React Helmet
- Responsive design with modern card animations and hover effects

## Technical Details
- The contact form currently submits to an external PHP endpoint at cybaemtech.com
- Backend contact service (contact-backend.js) available but not currently used - configured with environment variables for security
- Uses Google Analytics integration
- Implements React Helmet for SEO
- Features animated backgrounds and modern UI components
- Dark theme with gradient backgrounds

## Deployment
The project is configured for Replit deployment using:
- Build command: `npm run build`
- Run command: `npx vite preview --host 0.0.0.0 --port 5000`
- Deployment target: autoscale (stateless web application)
