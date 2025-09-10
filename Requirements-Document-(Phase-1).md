# FarmSight-360: Yield & Workforce Tracker
---
Requirements Document (Phase 1)
Version: 1.0
Date: September 2025
---
# 1. Overview
A cloud-based farm management web application to help farmers manage basic operations including authentication, navigation, yield tracking, worker management, financial tracking, and fertiliser monitoring. This is the initial phase focusing on core modules.

# 2. System Architecture
## Type: Three-tier web app

* Presentation: Responsive web interface (React/HTML5/CSS3/JavaScript)
* Application: Backend services/APIs (Node.js/Express or Python/FastAPI)
* Data: Relational DB (PostgreSQL/MySQL)
* Deployment: Cloud (AWS/Azure/GCP) with containerization support
* APIs: REST API endpoints for each module
* Security: HTTPS, password encryption, session management

# 3. Functional Requirements
## 3.1 Authentication
* > User registration via email/phone
* > Login and session management
* > Password encryption, reset, and recovery features

## 3.2 Navigation
* > Dashboard with tabbed navigation
* > Tabs: Yields, Workers, Financials, Weather, Fertilisers, Settings

## 3.3 Yield Tracking
* > Select produce from predefined/custom list
* > Record harvest details: date, quantity, selling price
* > View historical yield data (season/year-wise)

## 3.4 Worker Management
* > Add/edit worker profiles
* > Mark attendance (daily/weekly)
* > Salary management (weekly/monthly)
* > Track loans, advances, repayments
* > Salary payment status

## 3.5 Financial Tracking
* > Record revenue per produce sale
* > Track expenses: salaries, fertilisers, tools, miscellaneous
* > Generate financial reports per produce and overall farm
* > Graphical dashboard for revenue/expense trends

## 3.6 Fertiliser Management
* > Record fertiliser usage (type, amount, date, price)
* > Year-on-year cost and usage comparison

# 4. Non-Functional Requirements
* > Performance: Page load < 3 sec, API < 500ms
* > Usability: Mobile-first, intuitive forms, error validation
* > Security: TLS/HTTPS, encrypted passwords, basic RBAC
* > Scalability: Support up to 1,000 concurrent users (initial phase)

# 5. Database Entities (Phase 1)
* > **Users** (login, roles, sessions
* > **Produce/Yield_Records** (produce name, date, quantity, price)
* > **Workers** (details, attendance, salaries, loans)
* > **Financials** (expenses, revenue, categories)
* > **Fertilisers** (type, amount, date, cost)

# 6. Future Scope (Beyond Phase 1)
* > Advanced analytics and crop performance insights
* > IoT and weather API integrations
* > Compliance and certification tracking
* > AI/ML-based yield forecasting
* > Mobile application (Android/iOS)


