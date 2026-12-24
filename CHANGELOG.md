# Changelog

All notable milestones in **FORGE CRM — Gym Management SaaS** are documented below.

## [2.0.0] — Commercial Landing Site, Security Hardening & Default Dark Workspace
### Added
- **Official Product Landing Site (`/`)**: Commercial landing storefront with interactive workspace showcase, 7-module previews, onboarding enquiry flow, and direct **Create an Account** (`/login?mode=signup`) + **Explore Live Demo** (`/login`) entry points into the CRM.
- **6-Role RBAC System**: `owner`, `admin`, `trainer` (assigned-member scoped), `receptionist`, `accountant`, and `viewer` enforced in UI guards, Next.js API routes, and Cloud Firestore security rules.
- **Authentication & Session Hardening**: 8+ character password policy + strength meter, enumeration-safe password resets, progressive brute-force cooldowns, configurable inactivity auto-logout, **Log Out All Devices** (`revokeRefreshTokens`), email verification banner, Firebase Identity Platform TOTP MFA, and immutable `auditLogs`.
- **Dark-First Workspace Theme & Custom Context Menu**: Default Dark Mode (`#0B0D0F` / `#111418` / `#C6FF00`) with Light Mode toggle and RBAC-filtered right-click context menu.
- **Security Headers & Automated Assertions**: CSP, HSTS, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, `Permissions-Policy`, and `scripts/security-tests.ts`.

## [1.5.0] — Editorial Technical CRM Redesign
### Changed
- Adopted **Manrope** + **IBM Plex Mono** typography across Dashboard, Member Directory, Plans, Billing Ledger, Trainers, Attendance, Reports, and Settings with mobile-responsive cards.

## [1.0.0] — Initial Multi-Tenant Gym CRM Release
### Added
- Next.js App Router + TypeScript multi-tenant Gym CRM (`gyms/{gymId}/*`) with Firebase Auth, Cloud Firestore, and isolated local Demo Mode (`68` seeded Indian member profiles).
