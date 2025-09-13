# Typing Speed Test Application

## Overview

This is a modern typing speed test application built with React and Express. The application allows users to test their typing speed and accuracy across different difficulty levels (easy, medium, hard). It features a clean, responsive interface with real-time statistics tracking, dark mode support, and comprehensive UI components built with shadcn/ui and Radix UI primitives.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript, using Vite as the build tool and development server
- **Routing**: Wouter for client-side routing (lightweight alternative to React Router)
- **State Management**: React hooks for local state management with TanStack Query for server state
- **UI Components**: shadcn/ui component library built on top of Radix UI primitives
- **Styling**: Tailwind CSS with CSS custom properties for theming, including dark mode support
- **Type Safety**: Full TypeScript implementation with strict type checking

### Backend Architecture
- **Runtime**: Node.js with Express.js framework
- **Language**: TypeScript with ES modules
- **API Design**: RESTful API structure with `/api` prefix for all endpoints
- **Middleware**: Custom logging middleware for API requests with response time tracking
- **Development**: Hot module replacement and runtime error handling via Vite plugins

### Data Storage Solutions
- **Primary Database**: PostgreSQL with Drizzle ORM for type-safe database operations
- **Database Provider**: Neon Database (serverless PostgreSQL)
- **Development Storage**: In-memory storage implementation for rapid development
- **Schema Management**: Drizzle migrations with automatic schema generation from TypeScript types
- **Type Safety**: Zod schemas for runtime validation integrated with Drizzle

### Component Architecture
- **Design System**: Modular component architecture with consistent theming
- **Accessibility**: Radix UI primitives ensure WCAG compliance out of the box
- **Responsive Design**: Mobile-first approach with Tailwind's responsive utilities
- **Theme System**: CSS custom properties supporting light and dark modes
- **Typography**: Multiple font families including Fira Code for monospace text display

### Application Features
- **Typing Test Engine**: Real-time character tracking with immediate visual feedback
- **Difficulty Levels**: Three preset difficulty levels with curated text samples
- **Statistics Tracking**: WPM calculation, accuracy percentage, error counting, and time tracking
- **Local Persistence**: Browser localStorage for user preferences and best scores
- **Real-time Feedback**: Character-level highlighting (correct, incorrect, current position)
- **Results Modal**: Comprehensive test completion summary with detailed metrics

## External Dependencies

### UI and Styling
- **shadcn/ui**: Complete UI component library with consistent design tokens
- **Radix UI**: Headless UI primitives for accessibility and behavior
- **Tailwind CSS**: Utility-first CSS framework with custom configuration
- **class-variance-authority**: Type-safe variant styling for components
- **Lucide React**: Consistent icon library with tree-shaking support

### Database and ORM
- **Drizzle ORM**: Type-safe PostgreSQL ORM with excellent TypeScript integration
- **Neon Database**: Serverless PostgreSQL with automatic scaling
- **Drizzle Kit**: Database migrations and schema management tools
- **Zod**: Runtime type validation and schema definition

### Development Tools
- **Vite**: Fast build tool with HMR and optimized production builds
- **TypeScript**: Static type checking with strict configuration
- **ESBuild**: Fast JavaScript bundler for server-side code
- **PostCSS**: CSS processing with Tailwind CSS integration

### State Management
- **TanStack Query**: Server state management with caching and synchronization
- **React Hook Form**: Form state management with validation support
- **Wouter**: Minimal routing library for single-page applications

### Development Environment
- **Replit Integration**: Custom Vite plugins for Replit development environment
- **Runtime Error Overlay**: Development error handling and debugging tools
- **Cartographer**: Development tooling for Replit environment