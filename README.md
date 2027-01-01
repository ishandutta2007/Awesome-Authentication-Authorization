<p align="center">
  <img src="assets/banner.svg" alt="Awesome Authentication and Authorization - Curated IAM, OAuth 2.1, Passkeys, and Fine-Grained Access Control" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🔐 Awesome Authentication & Authorization

## 🚀 Top Authentication & Authorization Ecosystem (IAM, OAuth 2.1, Passkeys & RBAC/ReBAC)



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Identity Providers (IdP), OAuth 2.1 / OIDC / SAML / Passkeys (WebAuthn), Fine-Grained Authorization (RBAC/ABAC/ReBAC) & Policy-as-Code*  

**Last updated: January 2027**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Authentication & Authorization**. These tools handle user and machine identity verification (SSO, MFA, Passkeys/WebAuthn, OAuth 2.1, OIDC, SAML) alongside fine-grained access control engines (RBAC, ABAC, and Zanzibar-style ReBAC) across modern web apps, mobile clients, microservices, and AI agents.



**Examples** include Okta Authentication & Authorization, Auth0, Clerk, Stytch, Descope, WorkOS, Permit.io, Cerbos, Microsoft Entra ID, and Ping Identity (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, full-featured Identity Providers (IAM), headless authentication stacks, policy decision engines (OPA, Cerbos, OpenFGA, SpiceDB, Cedar), and framework-native auth libraries — ideal for security engineers, IAM architects, full-stack developers, and platform teams.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📋 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#%EF%B8%8F-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#%EF%B8%8F-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#%EF%B8%8F-disclaimer)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global Identity and Access Management (IAM) and Authorization market is estimated at **$20B+ in 2026–2027**, driven by cloud-native architectures, zero-trust security mandates, passwordless/passkey adoption, and AI agent identity governance. The sector is **moderately fragmented**: enterprise workforce IAM is concentrated among hyperscalers and incumbents (Microsoft Entra ID, Okta, Ping Identity), while developer-first CIAM and fine-grained authorization (ReBAC/ABAC/Policy-as-Code) remain highly competitive with specialized SaaS and open-source challengers.

## ☁️ SaaS / Hosted Platforms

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



## 🛠️ Open-Source GitHub Projects

- **[Keycloak](https://github.com/keycloak/keycloak)** [![GitHub stars](https://img.shields.io/github/stars/keycloak/keycloak?style=social&color=white)](https://github.com/keycloak/keycloak/stargazers)  
  CNCF open-source Identity and Access Management (IAM) server offering SSO, OAuth 2.0, OpenID Connect, SAML 2.0, Passkeys/WebAuthn, user federation, and fine-grained authorization services.

- **[Better Auth](https://github.com/better-auth/better-auth)** [![GitHub stars](https://img.shields.io/github/stars/better-auth/better-auth?style=social&color=white)](https://github.com/better-auth/better-auth/stargazers)  
  Comprehensive, framework-agnostic TypeScript authentication and authorization framework supporting sessions, 2FA, passkeys, multi-tenant organizations, and RBAC plugins.

- **[Authelia](https://github.com/authelia/authelia)** [![GitHub stars](https://img.shields.io/github/stars/authelia/authelia?style=social&color=white)](https://github.com/authelia/authelia/stargazers)  
  Lightweight, self-hosted authentication and authorization server providing OpenID Connect 1.0 provider capabilities, 2FA/WebAuthn, and granular access rules for reverse proxies.

- **[Auth.js (formerly NextAuth.js)](https://github.com/nextauthjs/next-auth)** [![GitHub stars](https://img.shields.io/github/stars/nextauthjs/next-auth?style=social&color=white)](https://github.com/nextauthjs/next-auth/stargazers)  
  Popular open-source authentication library for modern web frameworks (Next.js, SvelteKit, Express, SolidStart) supporting OAuth, OIDC, passkeys, and database sessions.

- **[Authentik](https://github.com/goauthentik/authentik)** [![GitHub stars](https://img.shields.io/github/stars/goauthentik/authentik?style=social&color=white)](https://github.com/goauthentik/authentik/stargazers)  
  Self-hosted, open-source identity provider supporting OAuth2/OIDC, SAML, LDAP, RADIUS, forward-auth proxying, WebAuthn, and visual policy/stage flows.

- **[Passport.js](https://github.com/jaredhanson/passport)** [![GitHub stars](https://img.shields.io/github/stars/jaredhanson/passport?style=social&color=white)](https://github.com/jaredhanson/passport/stargazers)  
  Modular, unobtrusive authentication middleware for Node.js supporting 500+ authentication strategies including OAuth, OIDC, SAML, and local credentials.

- **[Casbin](https://github.com/casbin/casbin)** [![GitHub stars](https://img.shields.io/github/stars/casbin/casbin?style=social&color=white)](https://github.com/casbin/casbin/stargazers)  
  Versatile open-source authorization library supporting ACL, RBAC, ABAC, and ReBAC models across Go, Java, Node.js, Python, Rust, and .NET applications.

- **[ZITADEL](https://github.com/zitadel/zitadel)** [![GitHub stars](https://img.shields.io/github/stars/zitadel/zitadel?style=social&color=white)](https://github.com/zitadel/zitadel/stargazers)  
  Turnkey, cloud-native open-source identity infrastructure written in Go featuring multi-tenancy, B2B organizations, OIDC/OAuth2/SAML, passkeys, and immutable audit trails.

- **[SuperTokens](https://github.com/supertokens/supertokens-core)** [![GitHub stars](https://img.shields.io/github/stars/supertokens/supertokens-core?style=social&color=white)](https://github.com/supertokens/supertokens-core/stargazers)  
  Open-source authentication solution and Auth0/Clerk alternative offering customizable login UIs, secure session management, MFA, multi-tenancy, and social/enterprise SSO.

- **[Casdoor](https://github.com/casdoor/casdoor)** [![GitHub stars](https://img.shields.io/github/stars/casdoor/casdoor?style=social&color=white)](https://github.com/casdoor/casdoor/stargazers)  
  UI-first open-source Identity and Access Management (IAM) / Single Sign-On (SSO) platform supporting OAuth 2.0, OIDC, SAML, CAS, LDAP, WebAuthn, and Casbin RBAC.

- **[Logto](https://github.com/logto-io/logto)** [![GitHub stars](https://img.shields.io/github/stars/logto-io/logto?style=social&color=white)](https://github.com/logto-io/logto/stargazers)  
  Open-source Auth0/Clerk alternative offering OIDC/OAuth2, multi-tenant B2B organizations, RBAC, social/enterprise SSO, and customizable sign-in experiences.

- **[Ory Stack (Kratos, Hydra & Keto)](https://github.com/ory/kratos)** [![GitHub stars](https://img.shields.io/github/stars/ory/kratos?style=social&color=white)](https://github.com/ory/kratos/stargazers)  
  Cloud-native, headless open-source identity suite uniting user identity & self-service flows (Kratos), OpenID-certified OAuth 2.1/OIDC (Hydra), and Zanzibar-style ReBAC permissions (Keto).

- **[Open Policy Agent (OPA)](https://github.com/open-policy-agent/opa)** [![GitHub stars](https://img.shields.io/github/stars/open-policy-agent/opa?style=social&color=white)](https://github.com/open-policy-agent/opa/stargazers)  
  CNCF graduated general-purpose policy-as-code engine (Rego) enabling decoupled, context-aware RBAC and ABAC authorization decisions across APIs, gateways, and Kubernetes.

- **[Pocket ID](https://github.com/pocket-id/pocket-id)** [![GitHub stars](https://img.shields.io/github/stars/pocket-id/pocket-id?style=social&color=white)](https://github.com/pocket-id/pocket-id/stargazers)  
  Simple, lightweight OIDC provider that allows users to authenticate with passkeys (WebAuthn/FIDO2) without passwords.

- **[Dex (CNCF)](https://github.com/dexidp/dex)** [![GitHub stars](https://img.shields.io/github/stars/dexidp/dex?style=social&color=white)](https://github.com/dexidp/dex/stargazers)  
  Federated OpenID Connect provider acting as a lightweight portal to upstream LDAP, SAML, and GitHub/Google identities.

- **[Hanko](https://github.com/teamhanko/hanko)** [![GitHub stars](https://img.shields.io/github/stars/teamhanko/hanko?style=social&color=white)](https://github.com/teamhanko/hanko/stargazers)  
  Open-source, passkey-first authentication and user management backend built around WebAuthn/FIDO2.

- **[SpiceDB](https://github.com/authzed/spicedb)** [![GitHub stars](https://img.shields.io/github/stars/authzed/spicedb?style=social&color=white)](https://github.com/authzed/spicedb/stargazers)  
  Open-source, horizontally scalable permissions database modeled on Google Zanzibar for computing real-time, relationship-driven access control across complex resource hierarchies.

- **[OpenFGA](https://github.com/openfga/openfga)** [![GitHub stars](https://img.shields.io/github/stars/openfga/openfga?style=social&color=white)](https://github.com/openfga/openfga/stargazers)  
  CNCF-incubating, Zanzibar-inspired fine-grained authorization engine combining Relationship-Based Access Control (ReBAC) and ABAC for high-speed permission checks.

- **[Permit.io OPAL](https://github.com/permitio/opal)** [![GitHub stars](https://img.shields.io/github/stars/permitio/opal?style=social&color=white)](https://github.com/permitio/opal/stargazers)  
  Real-time policy and data administration layer synchronizing distributed OPA and Cedar engines in production.

- **[Pomerium](https://github.com/pomerium/pomerium)** [![GitHub stars](https://img.shields.io/github/stars/pomerium/pomerium?style=social&color=white)](https://github.com/pomerium/pomerium/stargazers)  
  Identity-aware access proxy enforcing continuous OIDC authentication and context-aware authorization for internal apps.

- **[Cerbos (Open-Source)](https://github.com/cerbos/cerbos)** [![GitHub stars](https://img.shields.io/github/stars/cerbos/cerbos?style=social&color=white)](https://github.com/cerbos/cerbos/stargazers)  
  Stateless, self-hosted Policy Decision Point (PDP) allowing teams to author human-readable YAML authorization policies (RBAC/ABAC) decoupled from application code.

- **[Cedar Policy (AWS)](https://github.com/cedar-policy/cedar)** [![GitHub stars](https://img.shields.io/github/stars/cedar-policy/cedar?style=social&color=white)](https://github.com/cedar-policy/cedar/stargazers)  
  Open-source, formally verifiable authorization policy language and evaluation engine built for expressive, fast, and auditable RBAC and ABAC decisions.



**Frameworks for building custom systems**: Combine **Keycloak**, **ZITADEL**, or **Better Auth** (authentication, SSO & Passkeys) with **OpenFGA** or **SpiceDB** (ReBAC fine-grained permissions), **Open Policy Agent (OPA)** or **Cerbos** (RBAC/ABAC policy-as-code), and **Pomerium** (zero-trust proxy enforcement) for a complete open-source authentication and authorization stack.



## 🤝 How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## ⚠️ Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- Authentication and authorization systems are critical security boundaries; always enforce phishing-resistant MFA (WebAuthn/Passkeys), short-lived tokens, strict tenant isolation, and server-side permission checks on every resource request.

- Self-hosted open-source solutions require proper TLS termination, signing-key rotation, database backups, and continuous security patching.



---



**Made for security engineers, IAM architects, full-stack developers, and open-source builders.**  

Let's make identity verification and access control more open, standardized, and zero-trust.

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Authentication-Authorization&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Authentication-Authorization&type=date&legend=top-left)

## 💖 Support

Thank you for exploring and using this curated Authentication & Authorization resource! If you find it helpful, please consider giving it a **star ⭐**, **forking 🍴**, and **sharing 📢** it with your team.

[![Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4-pink?style=for-the-badge&logo=github-sponsors)](https://github.com/sponsors/ishandutta2007) — **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**
