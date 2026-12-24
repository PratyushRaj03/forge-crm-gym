# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability in **FORGE CRM**, please report it privately via GitHub Security Advisories (`https://github.com/PratyushRaj03/forge-crm-gym/security/advisories/new`) or contact `@PratyushRaj03` directly rather than opening a public issue with exploit details.

## Security Architecture Highlights

- **Strict Multi-Tenant Isolation**: All gym records live under `gyms/{gymId}/*` and are verified against `users/{uid}` and `gyms/{gymId}/staff/{uid}` in both `firestore.rules` and server Route Handlers (`src/lib/security/api-guard.ts`).
- **Role-Based Access Control (RBAC)**: Supports `owner`, `admin`, `trainer` (restricted to assigned members only), `receptionist`, `accountant`, and `viewer`.
- **Immutable Ledger & Audit Logs**: `payments` and `auditLogs` collections disallow `update` and `delete` operations in Firestore rules.
- **Credential Hygiene**: Firebase Admin SDK credentials (`FIREBASE_ADMIN_*`) are strictly server-only and excluded from all release archives.
