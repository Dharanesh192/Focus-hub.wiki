This document outlines the architecture, configuration requirements, and troubleshooting steps related to Google Cloud OAuth Consent Screen branding when building an application using **Vercel** for hosting and **Supabase** for backend authentication.

---

<img src="https://github.com/Dharanesh192/Focus-hub/blob/main/Wiki%20image/Branding%20image" width="400" alt="Branding page">

## Overview of the Problem

When configuring the **OAuth Consent Screen** (Branding section) in Google Cloud Console, developers often observe two related behaviors:

1. **The Supabase Callback Domain (`*.supabase.co`) is listed under Authorized Domains.**
2. **Google Cloud rejects verification for the Vercel app URL (`*.vercel.app`) with the error:**
   > *"The website of your home page URL ... is not registered to you."*

This document clarifies why both domains exist in the setup and why public hosting domains face verification limitations.

---

## Why the Supabase URL Appears in Google Cloud

Supabase manages user authentication, session tokens, and provider redirects. When a user clicks **"Sign in with Google"**, the flow operates as follows:

```
[User Browser]
      │
      ▼ (1. Clicks Sign In)
[Frontend: focus-hub-psi.vercel.app]
      │
      ▼ (2. Redirects to Supabase Auth endpoint)
[Supabase Auth Service: <project-id>.supabase.co/auth/v1/callback]
      │
      ▼ (3. Supabase delegates to Google OAuth)
[Google OAuth Accounts Server]
      │
      ▼ (4. User approves consent screen)
[Redirect back to Supabase: <project-id>.supabase.co/auth/v1/callback]
      │
      ▼ (5. Exchange code for session token & return to app)
[Frontend: focus-hub-psi.vercel.app]
```

### Why `<project-id>.supabase.co` Must Be an Authorized Domain

* **OAuth Client Security:** Google Cloud strictly prohibits OAuth redirects to unregistered hostnames. 
* **Backend Delegation:** Because Supabase handles the token exchange at `https://<project-id>.supabase.co/auth/v1/callback`, Google requires `<project-id>.supabase.co` to be explicitly declared under **Authorized Domains** and **Authorized Redirect URIs**.
* Without this entry, Google OAuth throws a `redirect_uri_mismatch` (Error 400).

---

## Why `*.vercel.app` Fails Branding Verification

### Public Suffix List (PSL) Restrictions

* **Domain Ownership Scope:** `vercel.app` is an entry on the [Public Suffix List](https://publicsuffix.org/). It is a shared infrastructure domain owned and administered by Vercel Inc., not by individual tenant accounts.
* **Apex Domain Requirement:** Google Cloud’s Branding Verification evaluates ownership at the **Apex (top-level private)** domain level.
* **Search Console Mismatch:** While Google Search Console permits individual URL Prefix verification (e.g., `https://focus-hub-psi.vercel.app/`), Google Cloud's automated verification engine refuses to grant brand ownership of a shared public suffix to individual developers.

---

## Solutions for this

### Strategy A: Testing Mode (Development / Academic / Internal Use)

If this project is not intended for wide commercial release, bypass Google Branding Verification:

1. Open **Google Cloud Console** > **APIs & Services** > **OAuth consent screen**.
2. Keep the **Publishing status** set to **Testing**.
3. Under **Test users**, add all developer and tester email addresses (supports up to 100 users).
4. **Remove custom logos:** Avoid uploading an App Logo in the branding tab, as uploading a custom image forces an automatic verification audit.

### Strategy B: Custom Domain (Production Deployment)

To obtain official verification approval and display custom branding publicly without warning banners:

1. **Procure a custom domain:** (e.g., `focushub.dev` or `focushub.app`).
2. **Assign the domain in Vercel:** Add the domain in Vercel Project Settings > Domains.
3. **Verify ownership in Search Console:** Add the custom domain as a **Domain Property** in Google Search Console using DNS TXT records.
4. **Update Google Cloud Console:**
   * Set **Application Home Page** to `https://focushub.dev`.
   * Add `focushub.dev` to **Authorized Domains**.
   * Retain `<project-id>.supabase.co` under Authorized Domains for auth routing.
5. **Update Supabase URL Configuration:**
   * In the Supabase Dashboard, set the **Site URL** and **Redirect URLs** to match the new custom domain (`https://focushub.dev/**`).
6. Submit the consent screen for Google Verification.