# OptiWrite — AI-Powered Content Optimization & Publishing Platform

> **A full-stack SaaS platform that takes a piece of content from "first draft" to "published and search-optimized" — generation, humanization, SEO scoring, AI-detection verification, and one-click multi-platform publishing, all in a single pipeline.**

![Status](https://img.shields.io/badge/status-completed-brightgreen)
![Version](https://img.shields.io/badge/version-1.0.0-blue)
![Backend](https://img.shields.io/badge/backend-Spring%20Boot%203.2-6DB33F)
![Frontend](https://img.shields.io/badge/frontend-React%2018-61DAFB)
![License](https://img.shields.io/badge/license-Proprietary-lightgrey)

---

## 🧭 Overview

OptiWrite was built to solve a problem every content-driven business runs into: writing content is only step one. The real work — making it sound human, making it rank, verifying it won't get flagged by AI detectors, and getting it live on every platform your audience reads on — is usually a pile of disconnected tools, browser tabs, and manual copy-pasting.

OptiWrite consolidates that entire workflow into one authenticated, subscription-gated product. A user can generate an article, run it through a humanization pass, get a 100-point SEO score with concrete fixes, verify how "AI-detectable" the final draft is, and push it live to WordPress, Medium, and Dev.to — without leaving the dashboard.

This repository documents the architecture, feature set, and engineering decisions behind the platform. *(Source code is currently private; this document is intended as a technical deep-dive for portfolio review.)*

---

## 🎯 The Problem It Solves

| Pain Point | How OptiWrite Addresses It |
|---|---|
| AI-generated drafts read robotically and get flagged | Dedicated **Humanization** engine reworks tone, sentence rhythm, and phrasing |
| SEO optimization requires multiple tools (keyword research, readability, meta tags) | **SEO Optimizer Pro** consolidates LSI keywords, structure, meta tags, and readability into one pass |
| Writers can't tell if their "humanized" content will pass detection tools | **AI Detection Verifier** runs multi-factor analysis before publishing |
| Publishing to multiple platforms means repeating the same manual steps | **Publishing Integrations** push to WordPress, Medium, and Dev.to — individually or in one batch call |
| SaaS products need tiered access and metering from day one | Built-in **usage limits, plan gating, and Razorpay billing** from the first release |

---

## 🚀 Core Feature Set

### 1. Article Generation
AI-powered long-form content generation from a topic/brief input, built on the OpenAI API. Handles prompt construction, response formatting, and content structuring server-side so the frontend only deals with clean, ready-to-edit article data.

### 2. Content Humanization
A dedicated transformation pass that takes AI-generated (or AI-sounding) text and rewrites it to reduce robotic patterns — varying sentence length, adjusting tone, and breaking up the repetitive rhythm that most AI detectors key off of. Runs as a distinct pipeline stage from generation, so users can humanize *any* pasted content, not just what OptiWrite itself generated.

### 3. SEO Analysis (Free tier) & SEO Optimizer Pro (Pro tier)
The free tier gives baseline on-page SEO checks. The **Pro** tier is where the platform gets serious:
- **LSI keyword generation** — 10–20 semantically related keywords per article, not just exact-match repeats
- **Content restructuring** suggestions for heading hierarchy and flow
- **Automated meta tag generation** (title tags, meta descriptions)
- **Readability scoring** via Flesch-Kincaid
- **Internal linking suggestions**
- A composite **100-point SEO score** so users get a single, trackable metric instead of a wall of disconnected stats

### 4. AI Detection Verification (Pro tier)
Before a user publishes, they can run their draft through a **multi-factor detection engine** that scores content across:
- **Pattern analysis** — repetitive structural tells
- **Entropy analysis** — statistical "predictability" of word choice
- **Semantic analysis** — coherence and topic drift
- **Language analysis** — natural vs. templated phrasing

This is engineered for **95%+ accuracy**, and returns a risk-level classification plus specific humanization recommendations — closing the loop back into the humanization feature rather than just handing back a raw score.

### 5. Publishing Integrations (Pro tier)
One-click distribution once content is ready:
- **WordPress** — via REST API
- **Medium** — direct article publishing
- **Dev.to** — Markdown-based publishing
- **Batch publish** — push to all connected platforms in a single action, rather than repeating the workflow per platform

### 6. Subscription & Usage Management
- **Free plan**: 10 articles/month, 20 humanizations/month, 30 SEO analyses/month
- **Pro plan ($49/month)**: unlimited operations across every feature above
- Razorpay-backed billing with webhook handling for plan changes, and a `UsageLimitService` that enforces metering server-side (not just hidden in the UI) so limits can't be bypassed by direct API calls

### 7. Authentication & Account Security
JWT-based auth with refresh-token support, bcrypt password hashing, and role/plan-aware route protection so Pro-only endpoints reject Free-tier requests at the service layer, not just the UI layer.

---

## 🏗️ System Architecture

```mermaid
flowchart LR
    subgraph Client["React 18 Frontend"]
        UI[Dashboard UI]
        Gen[Article Generation]
        Hum[Humanizer]
        SEO[SEO Optimizer Pro]
        Det[AI Detection Verifier]
        Pub[Publishing Panel]
    end

    subgraph API["Spring Boot 3.2 Backend (Java 17)"]
        Auth[Auth Service - JWT]
        Usage[Usage Limit Service]
        ContentSvc[Content Generation Service]
        SeoSvc[SEO Optimizer Pro Service]
        DetSvc[AI Detection Service]
        PubSvc[Publishing Service]
        Sub[Subscription Service]
    end

    DB[(MySQL 8.0)]
    Razorpay[[Razorpay API]]
    OpenAI[[OpenAI API]]
    WP[[WordPress REST API]]
    Medium[[Medium API]]
    DevTo[[Dev.to API]]

    UI --> Auth
    Gen --> ContentSvc
    Hum --> ContentSvc
    SEO --> SeoSvc
    Det --> DetSvc
    Pub --> PubSvc

    ContentSvc --> OpenAI
    SeoSvc --> OpenAI
    Sub --> Razorpay
    PubSvc --> WP
    PubSvc --> Medium
    PubSvc --> DevTo

    Auth --> DB
    Usage --> DB
    ContentSvc --> DB
    SeoSvc --> DB
    DetSvc --> DB
    PubSvc --> DB
    Sub --> DB
```

**Design notes:**
- Every Pro-gated service (`SeoOptimizerProService`, `AIDetectionService`, `PublishingService`) checks entitlement through `UsageLimitService` *before* executing, so plan enforcement is centralized rather than duplicated per-endpoint.
- The publishing layer is built as independent adapters per platform (WordPress, Medium, Dev.to) behind a common `PublishingService` interface, which is what makes the "batch publish to all platforms" feature a thin orchestration layer rather than special-cased logic.
- Content generation and SEO optimization both call out to the OpenAI API, but are kept as separate services so SEO scoring can be re-run independently of regenerating content.

---

## 🛠️ Tech Stack

| Layer | Technology | Why |
|---|---|---|
| Backend | Spring Boot 3.2 / Java 17 | Mature ecosystem for JWT security, transactional service layers, and Razorpay/webhook handling |
| Frontend | React 18 + Hooks | Component-driven dashboard with clean state management, no external state library needed at this scale |
| Database | MySQL 8.0 | Relational integrity for subscriptions, usage counters, and user data |
| Auth | JWT (access + refresh) | Stateless auth that scales horizontally without sticky sessions |
| Payments | Razorpay API | Reliable subscription billing with webhook-driven plan sync, widely used across Indian and global markets |
| AI | OpenAI API | Powers generation, humanization, and SEO keyword/meta suggestions |
| Containerization | Docker | Consistent local/prod parity |
| Orchestration | Kubernetes | Horizontal Pod Autoscaling for both frontend and backend under load |

---

## 🔌 API Surface (Representative)

```
Auth
  POST   /api/auth/register
  POST   /api/auth/login
  POST   /api/auth/refresh

Content
  POST   /api/content/generate
  POST   /api/content/humanize
  POST   /api/content/analyze-seo

SEO Pro
  POST   /api/seo-pro/optimize
  GET    /api/seo-pro/check-access

AI Detection
  POST   /api/ai-detection/analyze
  POST   /api/ai-detection/batch-analyze
  GET    /api/ai-detection/check-access

Publishing
  POST   /api/publishing/publish-wordpress
  POST   /api/publishing/publish-medium
  POST   /api/publishing/publish-devto
  POST   /api/publishing/publish-multi
  GET    /api/publishing/check-access

Subscriptions
  GET    /api/subscriptions/plans
  POST   /api/subscriptions/subscribe
  GET    /api/subscriptions/usage
```

Every Pro-tier group exposes its own `check-access` endpoint — a deliberate pattern so the frontend can gate UI affordances (disable a button, show an upsell) without needing to attempt-and-fail a real operation first.

---

## 🔐 Security Considerations

- JWT-based stateless authentication with token refresh
- Bcrypt password hashing
- Parameterized queries (SQL injection protection)
- React's built-in escaping for XSS mitigation
- CORS explicitly configured rather than left permissive
- Non-root container users in all Docker images
- Kubernetes NetworkPolicy to restrict inter-pod traffic
- Secrets (JWT signing key, Razorpay keys, OpenAI key, DB credentials) managed outside source control via environment/secret injection

---

## 📈 Scalability

- **Backend**: Horizontal Pod Autoscaler, 2–10 replicas, scaling at 70% CPU
- **Frontend**: 2–5 replicas, scaling at 75% CPU
- **Database**: MySQL StatefulSet with persistent volumes (10GB), architected so it can be extended to a master-slave setup as write load grows

---

## 🧩 Engineering Challenges & Decisions

- **Keeping AI Detection actionable, not just informative.** A raw "70% AI-likelihood" score isn't useful on its own — the detection service returns a risk classification *and* specific humanization recommendations, tying it directly back into the humanizer feature rather than leaving the user to guess what to fix.
- **Server-side plan enforcement.** Usage limits and feature gating live in the service layer (`UsageLimitService`) rather than being trusted to the frontend, so a user can't bypass Free-tier limits by calling the API directly.
- **Platform-agnostic publishing.** Rather than hardcoding WordPress/Medium/Dev.to logic per feature, publishing is built around a shared interface per adapter, which made the "publish to all platforms at once" feature almost free to add once the individual integrations existed.

---

## 🗺️ Roadmap

**Shipped (v1.0)**
- ✅ Article generation & humanization
- ✅ Baseline + Pro SEO analysis
- ✅ AI Detection Verification
- ✅ Multi-platform publishing (WordPress, Medium, Dev.to)
- ✅ Razorpay subscription billing & usage metering

**Planned (v1.1+)**
- [ ] Team collaboration & shared workspaces
- [ ] White-label platform option
- [ ] Advanced analytics dashboard
- [ ] Mobile app
- [ ] Voice input/output
- [ ] Multilingual content support
- [ ] Browser extension
- [ ] Third-party integration marketplace

---

## 📄 Project Status

**Status:** Feature-complete (v1.0 / MVP)
**Last Updated:** January 2026

*Source code is currently private. Reach out if you'd like a walkthrough of the codebase or a live demo.*
