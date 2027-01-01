# Awesome-Authentication-Authorization

## Top Authentication & Authorization Ecosystem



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



## Sector Overview & Market Dynamics

The global Identity and Access Management (IAM) and Authorization market is estimated at **$20B+ in 2026–2027**, driven by cloud-native architectures, zero-trust security mandates, passwordless/passkey adoption, and AI agent identity governance. The sector is **moderately fragmented**: enterprise workforce IAM is concentrated among hyperscalers and incumbents (Microsoft Entra ID, Okta, Ping Identity), while developer-first CIAM and fine-grained authorization (ReBAC/ABAC/Policy-as-Code) remain highly competitive with specialized SaaS and open-source challengers.

## SaaS/Hosted Platforms

| Platform | Description | Starting Price | Free Tier Limit | Company Size |
| :--- | :--- | :--- | :--- | :--- |
| **[Microsoft Entra ID](https://microsoft.com)** | Cloud-native enterprise IAM offering Conditional Access, phishing-resistant MFA, SAML/OIDC federation, and identity governance. | `$7/user/mo` (P1) | Unlimited basic directory & SSO; External ID includes 50,000 MAUs free | `$3T+ market cap` |
| **[Okta Authentication & Authorization](https://okta.com)** | Enterprise identity cloud providing Universal Directory, SSO, Adaptive MFA, WebAuthn, and centralized OAuth 2.0/OIDC servers. | `$6/user/mo` (`$1,500/yr` min) | 30-day free trial (up to 100 users, no permanent free tier) | `$2.6B+ ARR` |
| **[Ping Identity (PingOne)](https://pingidentity.com)** | Enterprise identity security platform delivering customer and workforce IAM, risk-based auth, and dynamic authorization. | `$1.45/user/mo` (`$50k/yr` cloud min) | Time-bound free trial upon request (no permanent free tier) | `$2.8B valuation` |
| **[Auth0 (Okta)](https://auth0.com)** | Developer-focused auth platform offering Universal Login, social/enterprise connections, Actions, RBAC, and Auth0 FGA. | `$35/mo` (Essentials) | Up to 25,000 MAUs, 1 enterprise connection, 1–2 days log retention | `$200M+ ARR` |
| **[Stytch](https://stytch.com)** | API-first auth and fraud-prevention platform specializing in passwordless flows, passkeys, B2B multi-tenancy, and device fingerprinting. | `$99/mo` (Growth) | Up to 10,000 MAUs, 5 SSO/SCIM connections, 10,000 device fingerprints | `$1B valuation` |
| **[WorkOS](https://workos.com)** | Enterprise-readiness platform providing unified APIs for SAML/OIDC Enterprise SSO, SCIM Directory Sync, and AuthKit. | `$125/mo` per SSO/SCIM connection | Up to 1,000,000 MAUs free on AuthKit; free staging/test IdP | `$500M+ valuation` |
| **[Clerk](https://clerk.com)** | Developer-first auth and user management platform featuring pre-built UI components, B2B organizations, and passkey support. | `$25/mo` (Pro) | Up to 50,000 Monthly Retained Users (MRUs) per app, 100 orgs | `$100M+ valuation` |
| **[Descope](https://descope.com)** | Drag-and-drop auth platform enabling no-code/low-code login workflows, SSO, MFA, passkeys, and RBAC/FGA enforcement. | `$249/mo` (Pro) | Up to 7,500 MAUs, 10 active tenants, 3 SSO connections | `$53M+ raised` |
| **[Permit.io](https://permit.io)** | Full-stack permissions-as-a-service built on OPA and Cedar enabling visual RBAC, ABAC, and ReBAC policy modeling. | `$99/mo` (Pro) | Up to 1,000 Monthly Active Identities, 20 tenants, 3 environments | `$16M+ raised` |
| **[Cerbos Hub](https://cerbos.dev)** | Managed control plane for open-source Cerbos providing centralized policy distribution, CI/CD testing, and audit trails. | `$99/mo` (Team) | Up to 100 Monthly Active Principals, 1 workspace, 2 PDPs | `$12M+ raised` |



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
