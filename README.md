# Awesome-Authentication-Authorization

# Top Authentication & Authorization Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Identity Providers (IdP), OAuth 2.1 / OIDC / SAML / Passkeys (WebAuthn), Fine-Grained Authorization (RBAC/ABAC/ReBAC) & Policy-as-Code*  
**Last updated: January 2027**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Authentication & Authorization**. These tools handle user and machine identity verification (SSO, MFA, Passkeys/WebAuthn, OAuth 2.1, OIDC, SAML) alongside fine-grained access control engines (RBAC, ABAC, and Zanzibar-style ReBAC) across modern web apps, mobile clients, microservices, and AI agents.

**Examples** include Okta Authentication & Authorization, Auth0, Clerk, Stytch, Descope, WorkOS, Permit.io, Cerbos, Microsoft Entra ID, and Ping Identity (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, full-featured Identity Providers (IAM), headless authentication stacks, policy decision engines (OPA, Cerbos, OpenFGA, SpiceDB, Cedar), and framework-native auth libraries — ideal for security engineers, IAM architects, full-stack developers, and platform teams.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Okta Authentication & Authorization](https://okta.com)**  
  Enterprise identity cloud providing Universal Directory, Single Sign-On (SSO), Adaptive MFA, passwordless WebAuthn, and centralized OAuth 2.0/OIDC authorization servers.

- **[Auth0 (Okta)](https://auth0.com)**  
  Developer-focused authentication and authorization platform offering drop-in Universal Login, social/enterprise connections, Actions extensibility, RBAC, and Auth0 Fine-Grained Authorization (FGA).

- **[Clerk](https://clerk.com)**  
  Modern developer-first authentication and user management platform featuring pre-built UI components, multi-tenant B2B organizations, session management, and passkey support.

- **[Stytch](https://stytch.com)**  
  API-first authentication and fraud-prevention platform specializing in passwordless flows, passkeys, B2B multi-tenancy, session management, and device fingerprinting.

- **[Descope](https://descope.com)**  
  Drag-and-drop authentication and user management platform enabling no-code/low-code login workflows, SSO, MFA, passkeys, and RBAC/FGA enforcement.

- **[WorkOS](https://workos.com)**  
  Enterprise-readiness platform providing unified APIs for SAML/OIDC Enterprise SSO, SCIM Directory Sync, Admin Portal onboarding, and AuthKit user management.

- **[Permit.io](https://permit.io)**  
  Full-stack permissions-as-a-service platform built on OPA and Cedar enabling visual RBAC, ABAC, and ReBAC policy modeling, approval flows, and low-latency authorization checks.

- **[Cerbos Hub](https://cerbos.dev)**  
  Managed control plane for open-source Cerbos providing centralized policy distribution, CI/CD policy testing, audit trails, and decoupled authorization across microservices.

- **[Microsoft Entra ID](https://microsoft.com)**  
  Cloud-native enterprise identity and access management service offering Conditional Access, phishing-resistant MFA, SAML/OIDC federation, and identity governance.

- **[Ping Identity (PingOne)](https://pingidentity.com)**  
  Enterprise identity security platform delivering customer and workforce IAM, risk-based authentication, OAuth/OIDC/SAML federation, and dynamic authorization.

## Open-Source GitHub Projects

- **[Keycloak](https://github.com)**  
  CNCF open-source Identity and Access Management (IAM) server offering SSO, OAuth 2.0, OpenID Connect, SAML 2.0, Passkeys/WebAuthn, user federation, and fine-grained authorization services.

- **[Ory Stack (Kratos, Hydra & Keto)](https://github.com)**  
  Cloud-native, headless open-source identity suite uniting user identity & self-service flows (Kratos), OpenID-certified OAuth 2.1/OIDC (Hydra), and Zanzibar-style ReBAC permissions (Keto).

- **[Authentik](https://github.com)**  
  Self-hosted, open-source identity provider supporting OAuth2/OIDC, SAML, LDAP, RADIUS, forward-auth proxying, WebAuthn, and visual policy/stage flows.

- **[ZITADEL](https://github.com)**  
  Turnkey, cloud-native open-source identity infrastructure written in Go featuring multi-tenancy, B2B organizations, OIDC/OAuth2/SAML, passkeys, and immutable audit trails.

- **[SuperTokens](https://github.com)**  
  Open-source authentication solution and Auth0/Clerk alternative offering customizable login UIs, secure session management, MFA, multi-tenancy, and social/enterprise SSO.

- **[Better Auth](https://github.com)**  
  Comprehensive, framework-agnostic TypeScript authentication and authorization framework supporting sessions, 2FA, passkeys, multi-tenant organizations, and RBAC plugins.

- **[Auth.js (formerly NextAuth.js)](https://github.com)**  
  Popular open-source authentication library for modern web frameworks (Next.js, SvelteKit, Express, SolidStart) supporting OAuth, OIDC, passkeys, and database sessions.

- **[Open Policy Agent (OPA)](https://github.com)**  
  CNCF graduated general-purpose policy-as-code engine (Rego) enabling decoupled, context-aware RBAC and ABAC authorization decisions across APIs, gateways, and Kubernetes.

- **[Cerbos (Open-Source)](https://github.com)**  
  Stateless, self-hosted Policy Decision Point (PDP) allowing teams to author human-readable YAML authorization policies (RBAC/ABAC) decoupled from application code.

- **[OpenFGA](https://github.com)**  
  CNCF-incubating, Zanzibar-inspired fine-grained authorization engine combining Relationship-Based Access Control (ReBAC) and ABAC for high-speed permission checks.

- **[SpiceDB](https://github.com)**  
  Open-source, horizontally scalable permissions database modeled on Google Zanzibar for computing real-time, relationship-driven access control across complex resource hierarchies.

- **[Casbin](https://github.com)**  
  Versatile open-source authorization library supporting ACL, RBAC, ABAC, and ReBAC models across Go, Java, Node.js, Python, Rust, and .NET applications.

- **[Cedar Policy (AWS)](https://github.com)**  
  Open-source, formally verifiable authorization policy language and evaluation engine built for expressive, fast, and auditable RBAC and ABAC decisions.

- **[Logto](https://github.com)**  
  Open-source Auth0/Clerk alternative offering OIDC/OAuth2, multi-tenant B2B organizations, RBAC, social/enterprise SSO, and customizable sign-in experiences.

- **[Authelia](https://github.com)**  
  Lightweight, self-hosted authentication and authorization server providing OpenID Connect 1.0 provider capabilities, 2FA/WebAuthn, and granular access rules for reverse proxies.

- **[Casdoor](https://github.com)**  
  UI-first open-source Identity and Access Management (IAM) / Single Sign-On (SSO) platform supporting OAuth 2.0, OIDC, SAML, CAS, LDAP, WebAuthn, and Casbin RBAC.

### Additional Strong Open-Source Options

- **[Pomerium](https://github.com)** for an identity-aware access proxy enforcing continuous OIDC authentication and context-aware authorization for internal apps.
- **[Dex (CNCF)](https://github.com)** for a federated OpenID Connect provider acting as a lightweight portal to upstream LDAP, SAML, and GitHub/Google identities.
- **[Permit.io OPAL](https://github.com)** for real-time policy and data administration synchronizing distributed OPA and Cedar engines in production.
- **[Hankos](https://github.com)** for an open-source, passkey-first authentication and user management backend built around WebAuthn/FIDO2.
- **[Passport.js](https://github.com)** for modular, unobtrusive authentication middleware in Node.js supporting 500+ authentication strategies.

**Frameworks for building custom systems**: Combine **Keycloak**, **ZITADEL**, or **Better Auth** (authentication, SSO & Passkeys) with **OpenFGA** or **SpiceDB** (ReBAC fine-grained permissions), **Open Policy Agent (OPA)** or **Cerbos** (RBAC/ABAC policy-as-code), and **Pomerium** (zero-trust proxy enforcement) for a complete open-source authentication and authorization stack.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Authentication and authorization systems are critical security boundaries; always enforce phishing-resistant MFA (WebAuthn/Passkeys), short-lived tokens, strict tenant isolation, and server-side permission checks on every resource request.
- Self-hosted open-source solutions require proper TLS termination, signing-key rotation, database backups, and continuous security patching.

---

**Made for security engineers, IAM architects, full-stack developers, and open-source builders.**  
Let's make identity verification and access control more open, standardized, and zero-trust.
