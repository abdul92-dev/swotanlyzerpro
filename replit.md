# SWOT Analysis Tool

## Overview

This is a comprehensive SWOT (Strengths, Weaknesses, Opportunities, Threats) analysis web application designed to help businesses and individuals perform strategic planning. The application is built as a full-stack TypeScript project with a React frontend and Express backend, featuring a modern, responsive design and Danish localization. Users can input their strategic factors across the four SWOT categories and receive generated strategic recommendations based on the TOWS (Threats, Opportunities, Weaknesses, Strengths) framework.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript running in a Vite development environment
- **UI Framework**: Shadcn/ui component library with Radix UI primitives for accessibility
- **Styling**: Tailwind CSS with custom CSS variables for theming and responsive design
- **State Management**: React hooks for local state, TanStack Query for server state management
- **Routing**: Wouter for lightweight client-side routing
- **Form Handling**: React Hook Form with Zod validation through @hookform/resolvers
- **Icons**: Inline SVG components for SWOT category representations

### Backend Architecture
- **Runtime**: Node.js with Express.js framework
- **Language**: TypeScript with ES modules
- **Development Server**: Custom Vite integration for hot module replacement in development
- **API Structure**: RESTful API with prefix routing under `/api`
- **Error Handling**: Centralized error middleware with status code and message handling

### Component Architecture
- **Design System**: Component-driven architecture using Shadcn/ui
- **SWOT Components**: Specialized components for form input (`SWOTForm`) and results display (`SWOTResults`)
- **Business Logic**: Separated into utility functions for SWOT analysis and TOWS strategy generation
- **Responsive Design**: Mobile-first approach with Bootstrap-style grid system

### Data Processing
- **Input Validation**: Client-side validation ensuring all SWOT fields are populated
- **Strategy Generation**: Algorithmic generation of strategic recommendations using TOWS matrix methodology
- **Text Processing**: Input parsing from newline-separated text into structured arrays
- **Localization**: Danish language implementation for UI text and generated strategies

## External Dependencies

### Core Technologies
- **React Ecosystem**: React 18, React DOM, React Hook Form, TanStack Query
- **UI Components**: Radix UI component primitives, Lucide React icons
- **Styling**: Tailwind CSS, class-variance-authority for component variants
- **Build Tools**: Vite, esbuild for production builds
- **TypeScript**: Full TypeScript implementation with strict type checking

### Database Integration
- **ORM**: Drizzle ORM with PostgreSQL dialect
- **Database Provider**: Neon Database serverless PostgreSQL
- **Schema Management**: Drizzle Kit for migrations and schema management
- **Connection**: @neondatabase/serverless for database connectivity

### Development Tools
- **Linting**: Built-in TypeScript compiler checks
- **Hot Reload**: Vite HMR with React Fast Refresh
- **Path Aliases**: TypeScript path mapping for clean imports
- **Development Banner**: Replit development environment integration

### Session Management
- **Session Store**: connect-pg-simple for PostgreSQL session storage
- **User Schema**: Basic user authentication schema with username/password

### Utility Libraries
- **Date Handling**: date-fns for date manipulation
- **Class Management**: clsx for conditional class names
- **Validation**: Zod schema validation with Drizzle integration
- **Carousel**: embla-carousel-react for potential image carousels