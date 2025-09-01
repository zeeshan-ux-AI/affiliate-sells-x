# Overview

This is a modern full-stack affiliate product management application built with React, Express, TypeScript, and Drizzle ORM. The application allows users to browse featured products with region-specific affiliate links, while providing admin functionality for managing the product catalog. The system uses a clean separation between client and server code, with shared TypeScript schemas for type safety across the full stack.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **React SPA**: Single-page application using React 18 with TypeScript
- **Routing**: Client-side routing with Wouter library for lightweight navigation
- **State Management**: TanStack Query (React Query) for server state management and caching
- **UI Framework**: Shadcn/ui components built on Radix UI primitives with Tailwind CSS for styling
- **Form Handling**: React Hook Form with Zod validation for type-safe form management
- **Build Tool**: Vite for fast development and optimized production builds

## Backend Architecture
- **Express Server**: RESTful API server with TypeScript
- **Session Management**: Express sessions with MemoryStore for admin authentication
- **Database Layer**: Drizzle ORM with PostgreSQL schema definitions (currently using in-memory storage with migration path to PostgreSQL)
- **API Structure**: Modular route handlers with middleware for authentication and logging
- **Error Handling**: Centralized error handling middleware with proper HTTP status codes

## Data Storage
- **Current Implementation**: In-memory storage using JavaScript Map for development/demo purposes
- **Production Ready**: Drizzle ORM schema configured for PostgreSQL with Neon database integration
- **Schema Design**: Products table with JSONB field for country-specific affiliate links
- **Type Safety**: Shared TypeScript interfaces and Zod schemas between client and server

## Authentication & Authorization
- **Admin Authentication**: Simple password-based authentication with session storage
- **Session Security**: HTTP-only cookies with configurable security settings
- **Route Protection**: Middleware-based authentication checks for admin routes
- **Client-side Guards**: React Query integration for authentication state management

## External Dependencies
- **UI Components**: Radix UI for accessible, unstyled component primitives
- **Styling**: Tailwind CSS with custom design system variables
- **Icons**: Bootstrap Icons for consistent iconography
- **Database**: Neon PostgreSQL for production data storage
- **Deployment**: Vercel-optimized configuration with separate static and API builds
- **Development Tools**: Replit integration for cloud-based development environment

The architecture emphasizes type safety, developer experience, and scalability while maintaining simplicity in the core business logic. The modular design allows for easy extension of features like additional authentication providers, database backends, or UI themes.