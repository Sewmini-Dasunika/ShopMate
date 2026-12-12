# ShopMate 2.0

<div align="center">

  <img src="static/shopmate/logo.svg" alt="ShopMate Logo" width="180">

  <h3>Intelligent NLP-Powered Supermarket Shopping Assistant</h3>

  <p><i>Less searching. More shopping.</i></p>

  ![Release](https://img.shields.io/badge/Release-v2.0-21654D)
  ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
  ![Flask](https://img.shields.io/badge/Flask-000000?logo=flask)
  ![spaCy](https://img.shields.io/badge/NLP-spaCy-09A3D5)
  ![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white)
  ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
  ![Tests](https://img.shields.io/badge/Automated_Tests-25%2F25_Passed-brightgreen)
  ![Status](https://img.shields.io/badge/Status-Locally_Evaluated-21654D)

</div>

---

## Overview

What if supermarket shopping was as simple as having a conversation?

ShopMate 2.0 is an intelligent, full-stack supermarket shopping assistant that transforms everyday natural-language requests into structured, shelf-based shopping lists.

The platform combines Natural Language Processing (NLP), explainable product recommendations, interactive supermarket navigation and cloud-based retail management.

Version 2.0 extends the original application with advanced quantity recognition, conversational shopping management and an availability-aware product substitution engine.

The system delivers lightweight, explainable intelligence without relying on paid generative AI APIs.

**Designed and developed by:** W.U.S.D. Bandara

**Release:** v2.0, with subsequent maintenance improvements on main.

**Project status:** Completed academic prototype, locally evaluated with cloud database connectivity.

---

## Table of Contents

- [Key Features](#key-features)
- [Intelligent Product Substitution](#intelligent-product-substitution)
- [Smart Store Guide](#smart-store-guide)
- [Technology Stack](#technology-stack)
- [System Architecture](#system-architecture)
- [Project Structure](#project-structure)
- [Security](#security)
- [Local Installation](#local-installation)
- [Database Setup](#database-setup)
- [Example Requests](#example-requests)
- [Testing and Evaluation](#testing-and-evaluation)
- [Performance Evaluation](#performance-evaluation)
- [Known Limitations](#known-limitations)
- [Repository History](#repository-history)
- [Future Improvements](#future-improvements)
- [Author](#author)

---

## Key Features

### Advanced Natural Language Processing

- Natural-language product recognition using spaCy.
- Synonym-based product matching.
- Spelling correction using difflib fuzzy matching.
- Multiple product recognition within a single request.
- Numeric and written quantity recognition.
- Measurement-unit extraction.
- Intent-based shopping operations.

### Conversational Shopping Management

- Add products using natural language.
- Remove products from shopping lists.
- Modify existing product quantities.
- Locate products by supermarket shelf.
- Browse product categories.
- Clear shopping lists with confirmation.
- Display current shopping lists.

### Customer Management

- Customer registration and authentication.
- Email verification.
- Password recovery.
- Customer profile management.
- Profile avatar uploads.
- Persistent shopping trips.
- Shopping history management.
- Printable shopping lists and TXT export.

### Administrator Portal

- Product catalog management.
- Supermarket shelf management.
- Product availability management.
- Product attribute management.
- Product synonym management.
- Retail analytics.
- CSV export.

---

## Intelligent Product Substitution

One of the key innovations of ShopMate 2.0 is its explainable product substitution engine.

When a requested product is unavailable, the system evaluates compatible alternatives rather than automatically replacing the requested item.

### Recommendation Workflow

```mermaid
flowchart TD
    A[Customer shopping request] --> B[NLP and quantity extraction]
    B --> C{Product available?}
    C -->|Yes| D[Add requested product]
    C -->|No| E[Identify candidate alternatives]
    E --> F[Apply compatibility filters]
    F --> G[Rank eligible alternatives]
    G --> H[Present recommendation and reasons]
    H --> I{Customer approval?}
    I -->|Accept| J[Add compatible substitute]
    I -->|Reject| K[Do not add substitute]
```

### Deterministic Scoring Model

Eligible alternatives are ranked using the following weighted factors:

| Ranking factor | Weight |
|---|---:|
| Product type matching | 50% |
| Category matching | 20% |
| Product name similarity | 20% |
| Brand matching | 5% |
| Package size matching | 5% |
| **Total** | **100%** |

Availability and compatibility filtering are performed before ranking.

The recommendation system preserves compatible quantities and measurement units and requires explicit customer approval.

### Demonstration Scenario

A customer requests:

> Add 3 bottles of Brand A Full Cream Milk.

Configure the following fictional demonstration products:

| Product | Package size | Availability |
|---|---|---|
| Brand A Full Cream Milk | 1 L | Unavailable |
| Brand B Full Cream Milk | 1 L | Available |
| Brand C Full Cream Milk | 2 L | Available |

Brand A and Brand B should share the same product type, shelf, package unit (bottle) and measurement kind (volume).

ShopMate identifies Brand B as a compatible alternative and excludes Brand C in this scenario because its package size is incompatible.

After customer approval, three bottles of Brand B are added to the shopping list.

Rejecting the recommendation must not add a substitute.

Recommendations depend on the available catalog metadata. These brands are fictional demonstration records.

---

## Smart Store Guide

The Smart Store Guide connects conversational shopping intelligence with physical supermarket shelf organization.

Its capabilities include:

- Interactive supermarket shelf visualization.
- Automatic product shelf identification.
- Highlighting relevant shelves.
- Shelf-based shopping list organization.
- Suggested shelf visit sequences.
- Product collection tracking.
- Shopping progress monitoring.

Shelf visit sequences are based on shelf organization rather than mathematical shortest-path optimization.

---

## Application Preview

### Customer Authentication

![Customer Login](docs/screenshots/01-login.png)

### Customer Shopping Dashboard

![Customer Dashboard](docs/screenshots/02-customer-dashboard.png)

### Advanced Natural Language Processing

![Advanced NLP](docs/screenshots/03-advanced-nlp.png)

### Intelligent Product Substitution

![Product Substitution](docs/screenshots/04-product-substitution.png)

### Interactive Smart Store Guide

![Smart Store Guide](docs/screenshots/05-smart-store-guide.png)

### Administrator Analytics

![Administrator Analytics](docs/screenshots/06-admin-analytics.png)

---

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript, Jinja |
| Backend | Python, Flask |
| NLP | spaCy, regular expressions, difflib |
| Language model | en_core_web_sm |
| Database | Supabase PostgreSQL |
| Authentication | Supabase Auth |
| File storage | Supabase Storage |
| Session management | Flask-Session, CacheLib |
| Application security | Flask-Limiter, CSRF protection, Cloudflare Turnstile |
| Database security | PostgreSQL Row Level Security |
| Testing | pytest |
| Version control | Git and GitHub |
| Optional production infrastructure | Docker, Gunicorn, Redis |

---

## System Architecture

```mermaid
flowchart TD
    A[Customer or Administrator Browser] --> B[Flask Application]

    B --> C[Authentication and Security]
    B --> D[NLP and Intent Processing]
    B --> G[Catalog, Trips and Admin Services]

    D --> E[Quantity Parsing and Product Matching]
    D --> F[Substitution Ranking and Confirmation]

    E --> G
    F --> G
    C --> H[(Supabase)]
    G --> H

    H --> I[PostgreSQL]
    H --> J[Authentication]
    H --> K[Storage]
```

The application separates natural-language processing, recommendation logic, authentication and database services into modular components.

Performance optimizations include product catalog caching and HTTP connection reuse.

---

## Project Structure

```text
ShopMate/
├── migrations/
│   ├── shopmate_v2.sql
│   └── shopmate_v2_substitution.sql
├── services/
├── static/
│   └── shopmate/
├── templates/
├── tests/
├── app.py
├── admin_analytics.py
├── admin_portal.py
├── cloud_catalog.py
├── cloud_trips.py
├── cloud_trips.sql
├── customer_auth.py
├── customer_profile.py
├── production.py
├── security.py
├── supabase_http.py
├── gunicorn.conf.py
├── requirements.txt
├── Dockerfile
├── .dockerignore
├── .env.example
├── .gitignore
├── INSTALL.txt
├── DEPLOYMENT.md
├── README-V2-UPDATE01.md
├── README-V2-UPDATE02.md
└── README.md
```

---

## Security

ShopMate incorporates the following security-conscious engineering practices:

- Environment-based credential management.
- Supabase authentication.
- PostgreSQL Row Level Security.
- Administrator authorization.
- Customer-specific shopping data access.
- Server-side session management.
- Session regeneration after authentication.
- HTTP-only and SameSite session cookies.
- HTTPS-only cookies in production configuration.
- CSRF protection.
- API rate limiting.
- Cloudflare Turnstile CAPTCHA integration.
- Content Security Policy.
- HTTP Strict Transport Security in production.
- Clickjacking protection.
- Private avatar storage.
- File upload size and MIME-type restrictions.
- Database constraints and input validation.

### Public Release Security Review

A focused security review was conducted on December 12, 2026.

| Security review | Result |
|---|---|
| Gitleaks Git history scan | No leaks detected across 16 scanned commits |
| Installed dependency vulnerability audit | No known vulnerabilities detected in audited packages |
| Dependency consistency check | No broken requirements |
| Public database tables with RLS enabled | 6/6 |
| Database access policies reviewed | 13 |
| Database constraints reviewed | 21 |
| Flask secret rotation | Completed |
| Duplicate environment variable correction | Completed |
| NULL action-validation correction | Completed |
| CAPTCHA configuration | Enabled |
| Avatar storage | Private bucket |

The dependency audit excluded the spaCy language model, and the Windows environment did not cover Linux-specific dependencies. Fresh installation auditing was deferred.

These checks represent a focused academic portfolio release review, not an independent penetration test or security certification.

Never commit real credentials, private environment files, session data or customer information.

---

## Local Installation

### Prerequisites

- Python
- Git
- Internet connectivity
- A compatible spaCy language model
- Your own Supabase project configured for ShopMate

The latest local regression tests were executed using Python 3.14.5. Fresh installation compatibility across all Python versions has not been established.

### 1. Clone the repository

```bash
git clone https://github.com/Sewmini-Dasunika/ShopMate.git
cd ShopMate
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate the environment on Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

On Linux or macOS:

```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m spacy download en_core_web_sm
python -m pip install pytest
```

### 4. Configure environment variables

On Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

On Linux or macOS:

```bash
cp .env.example .env
```

Configure your own environment values:

```dotenv
SUPABASE_URL=https://YOUR_PROJECT_REF.supabase.co
SUPABASE_PUBLISHABLE_KEY=YOUR_PUBLISHABLE_KEY
SHOPMATE_SECRET_KEY=REPLACE_WITH_RANDOM_SECRET
TURNSTILE_SITE_KEY=YOUR_SITE_KEY

SHOPMATE_PRODUCTION=0
SHOPMATE_HTTPS=0
SHOPMATE_DEBUG=0
SHOPMATE_PROXY_HOPS=0

SHOPMATE_REDIS_URL=
SHOPMATE_RATE_LIMIT_STORAGE=
```

Generate a secure random Flask secret:

```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

Place the generated value in your private `.env` file without sharing it.

Configure Supabase authentication, Cloudflare Turnstile and the relevant database and storage policies in their respective provider dashboards.

Do not use a Supabase service-role key as a browser-facing or publishable key.

---

## Database Setup

### Existing ShopMate V1 Database

For an existing compatible ShopMate V1 database:

1. Back up existing database records and function definitions.
2. Verify schema compatibility.
3. Apply `migrations/shopmate_v2.sql`.
4. Apply `migrations/shopmate_v2_substitution.sql`.
5. Skip migration steps that have already been applied.
6. Verify Row Level Security and database function permissions.

### Fresh Supabase Project

The V2 migration files alone are insufficient to initialize a completely fresh Supabase database.

The following base components must be provisioned first:

- Product catalog.
- Supermarket shelves.
- Product synonyms.
- Shopping trips and shopping items.
- Administrator authorization.
- Analytics functions.
- Authentication configuration.
- Avatar storage policies.

Consult the available SQL files and setup documentation. Additional base configuration is required.

A fully automated fresh-database bootstrap is not currently provided.

Do not execute upgrade SQL blindly against an unrelated database schema.

### Run the Application

```bash
python app.py
```

If Python is not resolved correctly on Windows:

```powershell
.\venv\Scripts\python.exe app.py
```

Open:

http://127.0.0.1:5000

The application runs locally with cloud database connectivity. It is not currently deployed as a publicly hosted application.

See [DEPLOYMENT.md](DEPLOYMENT.md) for additional deployment configuration information.

---

## Example Requests

| Natural-language request | Expected behavior |
|---|---|
| Add 2 kg of rice | Add rice with quantity and unit |
| Add three bottles of milkk | Correct spelling and recognize milk |
| Change milk to 5 bottles | Update product quantity |
| Remove rice | Remove the product |
| Where is bread? | Return shelf location |
| Browse Dairy and Eggs | Display category products |
| Show my shopping list | Display current items |
| Clear my list | Request confirmation |
| Find an alternative to milk | Suggest alternatives when catalog metadata supports them |

---

## Testing and Evaluation

Run the automated test suite:

```bash
python -m pytest -q
```

### Project Evaluation

| Evaluation | Result |
|---|---|
| Automated tests | 25/25 passed |
| V2 Update 01 integration tests | 20/20 passed (reported) |
| V2 Update 02 integration tests | 20/20 passed (reported) |
| Final selected NLP functional cases | 20/20 passed (reported) |
| Final technical verification | 10/10 passed (reported) |

### Public Release Regression and Authorization Testing

| Evaluation | Result |
|---|---|
| Latest automated regression tests | 25/25 passed |
| Latest automated test execution time | 0.05 seconds |
| Cross-account UI authorization tests | 6/6 passed (reported) |
| Unauthenticated GET endpoint checks | 12/12 expected responses |
| Authenticated customer GET checks | 7/7 passed (reported) |
| Simulated database authorization checks | 4/4 passed |
| Post-update shopping operation tests | 6/6 passed (reported) |

The manual evaluations and automated test suites may overlap and should not be treated as independent statistical samples.

The targeted NLP results are not a measure of universal natural-language recognition accuracy.

---

## Performance Evaluation

Five representative local `/process` API requests were measured using Chrome DevTools.

| Operation | Response time |
|---|---:|
| Quantity recognition | 431 ms |
| Spelling correction | 400 ms |
| Quantity modification | 477 ms |
| Shelf identification | 395 ms |
| Intelligent product substitution | 884 ms |
| **Average response time** | **517.4 ms** |

All five measured requests returned HTTP 200 and completed within one second.

These measurements were obtained during controlled local testing with cloud database connectivity, browser caching disabled and no artificial network throttling.

They are single observations per request and do not represent production-scale load testing or guaranteed response times.

---

## Known Limitations

- The NLP pipeline and substitution ranking are rule-based.
- No separately trained recommendation model or paid generative AI API is used.
- Mixed-action requests, ambiguous qualifiers and complex dietary preferences have limited support.
- Product recommendations are not suitable for allergy-safety decisions.
- Package sizes are compared as normalized text rather than converted across measurement systems.
- Recommendation sets are session-scoped and expire after five minutes.
- A new recommendation request should be made after changing shopping trips.
- Product availability is administrator-managed, not synchronized with live supermarket inventory.
- Shelf guidance does not implement shortest-path route optimization.
- V1 clients may overwrite V2 quantities with defaults; concurrent cross-version editing should be avoided.
- Fresh database provisioning requires additional manual configuration.
- Public application deployment was postponed.
- Production scalability has not been established.
- Full penetration testing and exhaustive authorization testing have not been performed.

---

## Repository History

| Branch or tag | Description |
|---|---|
| main | Integrated ShopMate 2.0 implementation and subsequent maintenance |
| shopmate-v2 | Incremental V2 enhancement history |
| v1.0-stable | Original stable implementation milestone |
| v2.0 | Final V2 implementation milestone |

Additional technical documentation:

- [V2 Update 01](README-V2-UPDATE01.md)
- [V2 Update 02](README-V2-UPDATE02.md)
- [Deployment Guide](DEPLOYMENT.md)
- [Installation Notes](INSTALL.txt)

---

## Future Improvements

Potential future development directions include:

- Automated fresh database provisioning.
- Improved mixed-intent NLP processing.
- Expanded measurement conversion.
- Enhanced product recommendation models.
- Advanced shelf-route optimization.
- Continuous integration and automated security testing.
- Reproducible dependency locking.
- Production deployment.
- Load and scalability testing.

These are proposed improvements and are not currently implemented.

---

## Author

**W.U.S.D. Bandara**

Computer Engineering Student

University of Sri Jayewardenepura, Sri Lanka

GitHub: [Sewmini-Dasunika](https://github.com/Sewmini-Dasunika)

ShopMate 2.0 was developed as an academic software engineering project exploring practical applications of natural language processing, explainable recommendation algorithms, secure full-stack development and cloud database integration.

Feedback and technical discussions are welcome.

---

<div align="center">

  <h3>ShopMate 2.0</h3>

  <p>Intelligent Shopping. Explainable Recommendations. Smarter Experiences.</p>

  <b>Less searching. More shopping.</b>

  <p>Designed and Developed by W.U.S.D. Bandara</p>

</div>