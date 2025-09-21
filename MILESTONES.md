# Project Milestones: YNAB Sage

This document outlines the major milestones for the development of YNAB Sage. Each milestone represents a significant, shippable increment of progress toward our final goal.

---

## Milestone 1: Project Foundation & YNAB Integration

**Objective:** To lay the foundational groundwork for the application and establish a secure, reliable connection to the YNAB API.

**Timeline:** Sprint 1-2

**Key Deliverables:**
*   **D1.1:** A git repository with a protected `main` branch and a CI/CD pipeline that runs linters and basic tests.
*   **D1.2:** A running backend server skeleton (FastAPI) with a connected PostgreSQL database.
*   **D1.3:** A fully functional OAuth 2.0 authentication flow that allows a user to connect their YNAB account. Encrypted tokens are successfully stored in the database.
*   **D1.4:** A working asynchronous task (Celery) that can fetch a user's transactions from the YNAB API using their stored token and save them to the database.
*   **D1.5:** A basic frontend application skeleton (React) that can initiate the OAuth flow.

**Definition of Done:** A developer can run the application, log in with their YNAB account, and see their own transaction data being pulled into the application's database.

---

## Milestone 2: MVP Backend & AI Models

**Objective:** To develop the core intelligence of YNAB Sage by building the backend services and machine learning models for the MVP features.

**Timeline:** Sprint 3-5

**Key Deliverables:**
*   **D2.1:** A trained and validated machine learning model for forecasting category spending.
*   **D2.2:** A trained and validated machine learning model for detecting anomalous transactions.
*   **D2.3:** An internal "Sage Engine" API that exposes endpoints for `get_forecast` and `get_anomalies`.
*   **D2.4:** Backend API endpoints (`/insights/forecasts` and `/insights/anomalies`) that call the Sage Engine and format the data for the frontend.
*   **D2.5:** A comprehensive suite of unit and integration tests for all new backend and AI components.

**Definition of Done:** The backend is fully capable of generating forecasts and anomaly alerts for a given user. A developer can hit the API endpoints with a user ID and receive a JSON response containing meaningful insights.

---

## Milestone 3: MVP Frontend & Beta Launch

**Objective:** To build the user-facing interface, connect it to the backend, and launch a closed beta to gather initial feedback.

**Timeline:** Sprint 6-7

**Key Deliverables:**
*   **D3.1:** A polished and responsive user dashboard that displays spending forecasts as described in `DESIGN.md`.
*   **D3.2:** A polished and responsive user dashboard that displays anomaly alerts as described in `DESIGN.md`.
*   **D3.3:** Frontend is fully integrated with the backend API, displaying real data for the logged-in user.
*   **D3.4:** The application is deployed to a staging environment for QA testing.
*   **D3.5:** The application is deployed to production and is ready for the first wave of beta testers.
*   **D3.6:** A simple feedback mechanism (e.g., a "Feedback" link to a Google Form) is available in the app.

**Definition of Done:** The application is live and the first 10 beta users have successfully logged in and viewed their own financial insights. The system is stable and performing as expected.

---

## Milestone 4: Post-Beta Feature Expansion

**Objective:** To iterate on the MVP based on user feedback and begin development on advanced features from the roadmap.

**Timeline:** Sprint 8+

**Key Deliverables:**
*   **D4.1:** A report summarizing the feedback from the beta program, with prioritized action items.
*   **D4.2:** All critical bugs and usability issues identified during the beta are resolved.
*   **D4.3:** Initial R&D and model development for the "Smart Categorization" feature has begun.
*   **D4.4:** The user dashboard is enhanced with features requested during the beta (e.g., ability to dismiss alerts, view more/fewer forecast categories).

**Definition of Done:** The product is stable, has a core group of active users, and there is a clear, data-driven plan for the next phase of development.
