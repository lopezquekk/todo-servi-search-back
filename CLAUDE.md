# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a NestJS backend application for an appointment booking service. The system allows users to search for and book appointments at different locations and services (medical appointments, beauty services, professional consultations, etc.).

## Business Domain

**Core Purpose**: Enable users to find and book appointments across various service providers and locations.

**Key Features** (planned/to be implemented):
- Service provider registration and management
- Location-based service search
- Appointment scheduling and availability management
- User authentication and profile management
- Service categorization (medical, beauty, professional, etc.)
- Real-time availability updates
- Booking confirmations and notifications

## Technology Stack

- **Framework**: NestJS (Node.js framework)
- **Language**: TypeScript
- **Package Manager**: pnpm
- **Testing**: Jest for unit tests, Supertest for e2e tests
- **Code Quality**: ESLint, Prettier
- **Runtime**: Node.js

## Project Structure

```
app/
├── src/
│   ├── main.ts              # Application entry point
│   ├── app.module.ts        # Root module
│   ├── app.controller.ts    # Root controller
│   ├── app.service.ts       # Root service
│   └── *.spec.ts           # Unit test files
├── test/
│   ├── app.e2e-spec.ts     # End-to-end tests
│   └── jest-e2e.json       # E2E test configuration
├── package.json            # Dependencies and scripts
├── nest-cli.json          # NestJS CLI configuration
└── tsconfig.json          # TypeScript configuration
```

## Development Commands

All commands should be run from the `app/` directory using pnpm:

### Installation
```bash
pnpm install
```

### Development
```bash
pnpm run start:dev    # Development with watch mode
pnpm run start:debug  # Development with debug mode
pnpm run start        # Standard development mode
```

### Production
```bash
pnpm run build       # Build the application
pnpm run start:prod  # Run production build
```

### Testing
```bash
pnpm run test        # Run unit tests
pnpm run test:watch  # Run unit tests in watch mode
pnpm run test:cov    # Run tests with coverage
pnpm run test:e2e    # Run end-to-end tests
pnpm run test:debug  # Debug tests
```

### Code Quality
```bash
pnpm run lint        # Run ESLint with auto-fix
pnpm run format      # Format code with Prettier
```

## Architecture Notes

- **Modular Design**: The application uses NestJS modules to organize code by business domains (users, appointments, services, providers, etc.)
- **Dependency Injection**: Services are injected using NestJS's built-in DI container
- **Decorators**: Controllers use decorators (@Controller, @Get, etc.) for routing
- **Standard Port**: Application runs on port 3000 by default (configurable via PORT env var)

## Expected Domain Models

Based on the appointment booking domain, future modules may include:

- **Users Module**: User authentication, profiles, preferences
- **Services Module**: Service definitions, categories, pricing
- **Providers Module**: Service provider registration, profiles, availability
- **Locations Module**: Geographic locations, addresses, service areas
- **Appointments Module**: Booking logic, scheduling, availability management
- **Notifications Module**: Email/SMS confirmations, reminders
- **Search Module**: Service and location search functionality

## Development Workflow

1. Install dependencies with `pnpm install`
2. Start development server with `pnpm run start:dev`
3. Run tests with `pnpm run test` before committing
4. Use `pnpm run lint` to ensure code quality
5. Run e2e tests with `pnpm run test:e2e` for integration testing

## Key Files

- `main.ts`: Bootstrap function and application entry point
- `app.module.ts`: Root module importing all feature modules
- Individual `*.module.ts` files: Feature-specific modules
- `*.controller.ts`: HTTP request handlers for API endpoints
- `*.service.ts`: Business logic for appointment booking operations
- `*.spec.ts`: Unit tests co-located with source files

## Domain-Specific Considerations

When implementing features, consider:
- **Time zones**: Handle appointment scheduling across different time zones
- **Availability conflicts**: Prevent double-booking of service providers
- **Cancellation policies**: Different services may have different cancellation rules
- **Service duration**: Appointments may have varying durations
- **Recurring appointments**: Some services may require recurring bookings
- **Capacity management**: Some services may handle multiple clients simultaneously