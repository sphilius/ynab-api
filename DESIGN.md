# Design Document: YNAB Sage

## 1. System Architecture

We will adopt a simple, scalable microservices-oriented architecture.

*   **Frontend:** A single-page application (SPA) built with a modern JavaScript framework (e.g., React, Vue, or Svelte). It will be responsible for rendering the UI and communicating with the Backend API. It will be served as a static site from a CDN for performance.
*   **Backend API:** A RESTful API service (e.g., Python with FastAPI or Node.js with Express). This service will handle user authentication, manage requests to the YNAB API, and serve data to the frontend.
*   **Database:** A PostgreSQL database to store user information, encrypted YNAB access tokens, and cached budget data. We choose PostgreSQL for its reliability and robust feature set.
*   **AI/ML Service (The Sage Engine):** A separate service, likely in Python, that contains the machine learning models. It will expose internal endpoints for the Backend API to request insights (forecasts, anomalies). This separation allows us to scale the AI workload independently.
*   **Task Queue:** A task queue (e.g., Celery with Redis or RabbitMQ) to handle asynchronous jobs, such as fetching data from the YNAB API and running ML model inferences without blocking the main backend service.

```
+----------+      +-----------------+      +----------------+      +--------------------+
|          |----->|   Backend API   |----->|                |----->|                    |
| Frontend |      | (Python/FastAPI)|      |  Task Queue    |      |  AI/ML Service     |
|  (React) |<-----|                 |<-----| (Celery/Redis) |<-----|   (Sage Engine)    |
+----------+      +-------+---------+      +----------------+      +---------+----------+
                        |                                                  |
                        |                                                  |
                        v                                                  v
                  +----------+                                       +----------------+
                  |          |                                       | Cached         |
                  |   DB     |                                       | Model Data     |
                  |(Postgres)|                                       +----------------+
                  +----------+
```

## 2. YNAB API Interaction Strategy

*   **Authentication:** We will use the **OAuth 2.0 Authorization Code Grant Flow**. This is the most secure method for a server-side application. We will store the `access_token` and `refresh_token` encrypted in our database.
*   **Data Fetching:**
    *   Data will be fetched asynchronously via the Task Queue to avoid long-running requests in the main application.
    *   On initial connection, we will fetch a significant history of transactions (e.g., 12-24 months) to train the initial user-specific models.
    *   For subsequent updates, we will heavily utilize **Delta Requests** by storing the `server_knowledge` value for each user and each relevant endpoint (`/transactions`, `/categories`, etc.). This is critical for efficiency and respecting rate limits.
*   **Rate Limiting:** We will implement a leaky bucket algorithm within our Task Queue to ensure we stay well below the 200 requests/hour limit per user. Jobs will be spaced out appropriately.
*   **Endpoints to be Used (MVP):**
    *   `/budgets`: To list and select a user's budget.
    *   `/budgets/{budget_id}/accounts`: To understand the user's accounts.
    *   `/budgets/{budget_id}/categories`: To get the list of categories for forecasting.
    *   `/budgets/{budget_id}/transactions`: To fetch the core data for all models.

## 3. Data Models (Simplified)

**`users` table:**
*   `id` (PK)
*   `email` (UNIQUE)
*   `created_at`
*   `ynab_user_id` (Nullable)

**`ynab_connections` table:**
*   `id` (PK)
*   `user_id` (FK to `users.id`)
*   `access_token` (Encrypted)
*   `refresh_token` (Encrypted)
*   `expires_at`
*   `last_sync_at`
*   `server_knowledge_transactions` (Integer)
*   `server_knowledge_...` (for other endpoints)

**`insights` table:**
*   `id` (PK)
*   `user_id` (FK to `users.id`)
*   `type` (Enum: 'forecast', 'anomaly')
*   `data` (JSONB) - contains the insight details (e.g., predicted amount, transaction ID)
*   `created_at`
*   `is_read` (Boolean)

## 4. Testing & Validation

*   **Unit Tests:** Each function and module in the backend and AI service will have comprehensive unit tests (e.g., using `pytest`). We will aim for >90% code coverage.
*   **Integration Tests:** We will test the interactions between services (Backend <> DB, Backend <> AI Service). We will use a separate test database and mock the YNAB API to test our interaction logic.
*   **End-to-End (E2E) Tests:** We will use a framework like Cypress or Playwright to simulate user flows in the frontend, from login to viewing an insight.
*   **Model Validation:**
    *   **Offline Validation:** Models will be validated against a holdout dataset using standard metrics (e.g., Mean Absolute Error for forecasting, Precision/Recall for anomaly detection).
    *   **Online Validation:** We will track the model performance KPIs defined in the PRD and implement a system for users to give feedback on insights (e.g., "Was this alert helpful?"), which can be used for continuous improvement.

## 5. Quality Assurance / Quality Control (QA/QC)

*   **Code Reviews:** All code must be reviewed by at least one other developer before being merged into the main branch. A PR template will be used to ensure context is provided.
*   **Automated CI/CD:** A CI/CD pipeline (e.g., GitHub Actions) will automatically run all tests on every commit. Pull requests will be blocked from merging if tests fail.
*   **Staging Environment:** A staging environment that mirrors production will be used for manual QA testing before any new feature is deployed.
*   **Manual QA Checklist:** For each release, a QA checklist will be followed to manually test key user flows and edge cases.

## 6. UI/UX Wireframe Descriptions

The UI will be clean, minimal, and focused on clarity.

*   **Login Page:**
    *   Title: "YNAB Sage"
    *   Slogan: "Your AI First Mate for Financial Wisdom."
    *   Single Button: "Connect with YNAB" (This will initiate the OAuth flow).

*   **Dashboard Page (Main View):**
    *   **Layout:** A two-column layout on desktop, single-column on mobile.
    *   **Left Column: Forecasts**
        *   Title: "Monthly Forecast"
        *   Content: A list of 3-5 key budget categories (e.g., Groceries, Transport, Eating Out). Each item will show:
            *   Category Name
            *   A progress bar showing `(current spending + forecasted spending) / budget`. The bar will be colored green (on track), yellow (approaching limit), or red (forecasted to overspend).
            *   Text: "You've spent `X` and are on track to spend `Y` out of your `Z` budget."
    *   **Right Column: Anomaly Alerts**
        *   Title: "Recent Alerts"
        *   Content: A feed of alert cards. Each card represents an anomalous transaction and contains:
            *   Payee Name and Amount.
            *   Date of transaction.
            *   A short explanation: "This is your largest purchase at 'Starbucks'." or "This is an unusually frequent transaction for 'Amazon'."
            *   A link to "View on YNAB".
