# SoftwarePar - Full-Stack Software Development Platform

## Overview
SoftwarePar is a comprehensive software development platform designed for the Argentine market, specializing in custom software development services. It provides a complete business solution for managing software projects, encompassing client interaction, development, multi-stage payment processing via MercadoPago, and continuous support. The platform supports administrators, partners, and clients, aiming to streamline project delivery, enhance efficiency, and improve client satisfaction through robust financial and communication tools.

## User Preferences
Preferred communication style: Simple, everyday language.

## System Architecture

### UI/UX Decisions
The frontend is built with React 18, TypeScript, shadcn/ui, Radix UI, and Tailwind CSS for a modern, responsive interface. It utilizes Wouter for routing and Framer Motion for animations, emphasizing a modular component structure and real-time user feedback via WebSockets.

### Technical Implementations
The frontend uses TanStack Query for server state management. The backend is an Express.js and TypeScript RESTful API with JWT-based authentication, role-based access control (RBAC), and bcryptjs for password hashing. API routes are organized by feature domain, with middleware for authentication, authorization, and Zod schema validation. Real-time notifications are handled via WebSockets.

### Feature Specifications
- **Project Management**: Includes project creation, status tracking, progress updates, and dynamic currency handling.
- **Payment System**: Multi-stage MercadoPago integration, automatic payment link generation, webhook handling, partner commission calculation, and manual payment verification.
- **Communication**: Email (Gmail SMTP), WhatsApp (Twilio API), and real-time WebSocket notifications.
- **Partner Program**: Referral system with unique codes and configurable commission rates.
- **Budget Negotiation**: Structured flow for proposing, accepting, rejecting, and countering project price proposals.
- **Invoicing**: Automatic generation of legal Paraguayan RESIMPLE invoices (boleta RESIMPLE) with PDF generation.
- **Electronic Invoicing (SIFEN)**: Comprehensive implementation for Paraguay's SIFEN system (v150 standard) including XML generation, digital signing (PFX certificates), SOAP Web Service communication, QR code generation, and storage of relevant SIFEN data.
- **FacturaSend Integration**: Alternative electronic invoicing via FacturaSend.com.py API, with dynamic geographic catalog fetching.

### System Design Choices
PostgreSQL is the primary database, accessed via Drizzle ORM for type-safe operations. Database migrations are managed with Drizzle Kit, and Neon's serverless PostgreSQL driver is used for connections. Authentication uses JWT tokens stored in localStorage, enforcing RBAC across user roles. The system uses WebSocket connections for real-time updates, supporting both UI notifications and data update events for automatic frontend cache invalidation.

## External Dependencies

-   **Database**: PostgreSQL (via Neon serverless)
-   **ORM**: Drizzle ORM
-   **Payment Gateway**: MercadoPago
-   **Email Service**: Gmail SMTP
-   **SMS/Messaging API**: Twilio (for WhatsApp)
-   **Frontend Framework**: React
-   **Build Tool**: Vite
-   **UI Library**: shadcn/ui, Radix UI
-   **Styling**: Tailwind CSS
-   **State Management**: TanStack Query
-   **Animations**: Framer Motion
-   **Routing**: Wouter
-   **Backend Framework**: Express.js
-   **Validation**: Zod
-   **Authentication**: JWT, bcryptjs
-   **Electronic Invoicing**: FacturaSend.com.py API