# ExecutiveAI Pro - Replit Configuration

## Overview
ExecutiveAI Pro is a full-stack Business Management SaaS Platform designed to centralize and automate key business operations. It offers an integrated suite of tools including an executive dashboard, advanced workspace features, and critical third-party integrations to streamline management and communication. Key capabilities include real-time metrics, WhatsApp Business integration, biometric authentication, Google Calendar synchronization, banking integration, PWA support with push notifications, and a professional Canva-style label designer with thermal printer support. The platform is built with a multi-tenant architecture, ensuring secure and efficient operation for multiple organizations. Its business vision is to provide a comprehensive, automated solution for modern businesses, enhancing efficiency and market competitiveness.

## User Preferences
Language preference: Portuguese (Brazilian) for UI messages and console logs

## System Architecture
The application features a full-stack architecture with a clear separation between frontend and backend, built for multi-tenancy and high isolation.

### UI/UX Decisions
-   **Frontend Frameworks:** React 18 with TypeScript and Vite.
-   **Styling:** Tailwind CSS, Radix UI, and Shadcn/ui for a modern, responsive, and professional user interface.
-   **User Experience:** Supports PWA installation, push notifications, and biometric authentication. UI adapts for mobile and desktop.
-   **Label Designer:** A Canva-style interface using Fabric.js for creating labels with text, images, barcodes, and QR codes. Supports multiple label sizes, templates, PDF generation, and universal browser-based printing.

### Technical Implementations
-   **Backend Framework:** Express.js with TypeScript.
-   **Database:** Supabase PostgreSQL, managed with Drizzle ORM.
-   **Authentication:** JWT and session-based, designed for multi-tenant isolation.
-   **Multi-Tenant Isolation:** Complete data and configuration separation between tenants with explicit `tenantId` filtering.
-   **Form System:** Multi-page wizard for public forms with page-level validation and progress tracking.
-   **CPF Compliance Consultant System:** Utilizes a dual Supabase setup for workspace data and a global, multi-tenant CPF compliance cache, with intelligent cache reuse for BigDataCorp API, LGPD-compliant encryption, and automatic cost tracking. Includes PDF download functionality for compliance reports with secure tenant isolation.
-   **CPF Compliance → WhatsApp Label Sync:** Automatic polling system monitors CPF compliance status changes in Supabase Master and updates WhatsApp lead labels (e.g., "CPF aprovado", "CPF reprovado").
-   **Core Features:** Robust authentication, database connectivity, background job queues, rate limiting, and file upload support.
-   **Printing System:** 100% browser-based printing for any printer via PDFKit + bwip-js for server-side PDF generation with embedded barcodes/QR codes.
-   **Revendedora Feature Export System:** Comprehensive export configuration for the revendedora feature module, including all admin, reseller, and public pages, hooks, components, services, contexts, and layouts.

### System Design Choices
-   **Deployment Environment:** Node.js 20 on Replit.
-   **Development Workflow:** `npm run dev` for development, `npm run build` for production, `npm start` to run the production server.
-   **Database Management:** Drizzle ORM for schema synchronization (`npm run db:push`).
-   **State Management & Routing:** React Query (TanStack) for data fetching, React Router DOM for primary routes, and Wouter for sub-application routing.
-   **Configuration Storage:** Supabase credentials can be stored in the database, a local file (`data/supabase-config.json`), or environment variables, with a defined priority for retrieval.

## External Dependencies
-   **Supabase PostgreSQL:** Main database and authentication service.
-   **Evolution API:** For WhatsApp Business integration.
-   **BigDataCorp API:** For Brazilian CPF compliance and judicial process queries (optional, configurable via UI).
-   **Google Calendar API:** For synchronizing calendar events (optional, configurable via UI).
-   **Pluggy Banking:** Integrates with over 200 Brazilian banks (optional, configurable via UI).
-   **Redis (e.g., Upstash):** Recommended for caching (currently using in-memory cache, optional, configurable via UI).
-   **Sentry:** For error monitoring and reporting (optional, configurable via UI).
-   **Resend:** For email delivery services (optional, configurable via UI).
-   **Fabric.js:** Used for the Canva-style label designer.
-   **PDFKit + bwip-js:** For server-side PDF generation with barcodes/QR codes for printing.
-   **Tailwind CSS, Radix UI, Shadcn/ui:** Frontend styling and UI components.
-   **React Query (TanStack), React Router DOM, Wouter:** Frontend state management and routing.

## Recent Changes (December 2025)

### Replit Environment Setup (December 3, 2025 - Fresh GitHub Import)
-   **Status:** Successfully configured for Replit environment
-   **Node.js Version:** 20.19.3
-   **Dependencies:** All npm packages installed (991 packages)
-   **Environment Variables:** JWT_SECRET auto-generated and configured
-   **Workflow:** Single workflow "Start application" running on port 5000 with Vite HMR
-   **Frontend:** React app successfully loading with login page
-   **Backend:** Express server running with Vite middleware integration

### Database Configuration
-   **Status:** ✅ PostgreSQL database created and configured (63 tables)
-   **Supabase:** ✅ Connected with 12 tables (workspace, forms, products, etc.)
-   **Kanban Hybrid Data Fetching:** When local leads table is empty, API automatically fetches from Supabase form_submissions and transforms to lead format for immediate display

### Vite Configuration
-   **Host:** 0.0.0.0 (configured for Replit)
-   **Port:** 5000 (mapped to webview)
-   **Allowed Hosts:** all (enables Replit proxy/iframe)
-   **HMR:** Configured with Replit domain support
-   **Status:** ✅ Working correctly

### Optional Integrations (Configurable Later)
-   **Supabase:** Not configured (optional - configure via UI at /configuracoes)
-   **Redis:** Not configured (using in-memory cache as fallback)
-   **WhatsApp/Evolution API:** Not configured (optional)
-   **Google Calendar:** Not configured (optional)
-   **Pluggy Banking:** Not configured (optional)

### Default Login Credentials
-   **Email:** admin@example.com
-   **Password:** Will be auto-generated on first startup (check server logs)
-   **Note:** Change these in production via environment variables