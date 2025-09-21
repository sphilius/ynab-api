# Atomic Tasks Breakdown: YNAB Sage

This document breaks down the project milestones into atomic tasks for the development crew. Each task has a clear Definition of Done (DoD).

---

## Milestone 1: Project Foundation & YNAB Integration

### D1.1: Git Repository & CI/CD Pipeline
*   **Task 1.1.1:** Initialize a new git repository on GitHub.
    *   **DoD:** Repo is created and accessible.
*   **Task 1.1.2:** Create a `main` branch and protect it, requiring pull requests for merges.
    *   **DoD:** Branch protection rules are active on the `main` branch.
*   **Task 1.1.3:** Set up a basic CI pipeline (e.g., GitHub Actions) with two jobs: `lint` and `test`.
    *   **DoD:** The pipeline triggers on every pull request to `main`. It runs a linter (e.g., Black for Python, ESLint for JS) and a test runner (e.g., `pytest`, `jest`) which initially just pass.

### D1.2: Backend Server & Database
*   **Task 1.2.1:** Set up a new Python project with FastAPI. Create a basic `/healthcheck` endpoint.
    *   **DoD:** The FastAPI server runs locally and returns `{"status": "ok"}` from `/healthcheck`.
*   **Task 1.2.2:** Create a `docker-compose.yml` file to run the backend server and a PostgreSQL database.
    *   **DoD:** Running `docker-compose up` successfully starts both services.
*   **Task 1.2.3:** Implement database migrations (e.g., with Alembic) and create the initial `users` and `ynab_connections` tables as defined in `DESIGN.md`.
    *   **DoD:** Migrations can be applied and rolled back. The tables exist in the database.

### D1.3: YNAB OAuth 2.0 Authentication
*   **Task 1.3.1:** Register a new OAuth application in the YNAB Developer Settings.
    *   **DoD:** `CLIENT_ID` and `CLIENT_SECRET` are obtained and stored securely as environment variables.
*   **Task 1.3.2:** Create a `/auth/ynab/login` endpoint that redirects the user to the YNAB authorization URL.
    *   **DoD:** Hitting this endpoint in a browser successfully redirects to the YNAB "Authorize App" screen.
*   **Task 1.3.3:** Create a `/auth/ynab/callback` endpoint to handle the redirect from YNAB.
    *   **DoD:** The endpoint can receive the `code` from YNAB, exchange it for an `access_token` and `refresh_token`, and print them to the console.
*   **Task 1.3.4:** Implement logic to encrypt the tokens and store them in the `ynab_connections` table, associated with a user.
    *   **DoD:** After the callback, the database contains a new row with the correctly encrypted tokens.

### D1.4: Asynchronous Data Fetching
*   **Task 1.4.1:** Integrate Celery and Redis into the `docker-compose` setup.
    *   **DoD:** The Celery worker starts successfully alongside the other services.
*   **Task 1.4.2:** Create an async task `fetch_transactions_for_user(user_id)`.
    *   **DoD:** The task can be called from the backend. It retrieves the user's encrypted token from the DB, decrypts it, and makes a test call to the YNAB API `/budgets` endpoint.
*   **Task 1.4.3:** Implement logic within the task to fetch all transactions and store them in a new `transactions` cache table in the database.
    *   **DoD:** After the task runs, the `transactions` table is populated with data from the YNAB API.

### D1.5: Frontend Application Skeleton
*   **Task 1.5.1:** Initialize a new React application using `create-react-app` or similar.
    *   **DoD:** The basic React app runs locally.
*   **Task 1.5.2:** Create a simple "Login" page component with a single button that links to the backend's `/auth/ynab/login` endpoint.
    *   **DoD:** Clicking the button starts the full OAuth flow.

---

## Milestone 2: MVP Backend & AI Models

### D2.1 & D2.2: Machine Learning Models
*   **Task 2.1.1:** Research and select appropriate time-series forecasting models (e.g., ARIMA, Prophet) for category spending.
    *   **DoD:** A decision document is written comparing at least two models.
*   **Task 2.2.1:** Research and select appropriate anomaly detection algorithms (e.g., Isolation Forest, Z-score).
    *   **DoD:** A decision document is written comparing at least two algorithms.
*   **Task 2.1.2:** Write a data processing script to extract and prepare training data from the cached `transactions` table.
    *   **DoD:** The script produces a clean dataset ready for model training.
*   **Task 2.1.3:** Train the initial forecasting model and save the trained model artifact.
    *   **DoD:** A `.pkl` (or similar) file for the model is created. Offline validation metrics (e.g., MAE) are recorded.
*   **Task 2.2.2:** Train the initial anomaly detection model and save the artifact.
    *   **DoD:** A model artifact is created. Offline validation metrics (e.g., precision) are recorded.

### D2.3 & D2.4: Sage Engine & Backend API
*   **Task 2.3.1:** Create a new FastAPI service for the "Sage Engine".
    *   **DoD:** The service runs and can be accessed from the main backend.
*   **Task 2.3.2:** Create a `/forecast` endpoint in the Sage Engine that loads the forecasting model and returns a prediction for a given category and user.
    *   **DoD:** The endpoint returns a JSON object with the forecasted amount.
*   **Task 2.3.3:** Create an `/anomalies` endpoint in the Sage Engine that loads the anomaly model and returns a list of anomalous transactions for a user.
    *   **DoD:** The endpoint returns a JSON array of transaction IDs.
*   **Task 2.4.1:** Create a protected `/insights/forecasts` endpoint in the main backend that calls the Sage Engine and returns formatted forecast data to the frontend.
    *   **DoD:** The endpoint works as specified and is tested.
*   **Task 2.4.2:** Create a protected `/insights/anomalies` endpoint in the main backend.
    *   **DoD:** The endpoint works as specified and is tested.

### D2.5: Testing
*   **Task 2.5.1:** Write unit tests for all new data processing scripts and model-loading utilities.
    *   **DoD:** Code coverage for the AI service is >90%.
*   **Task 2.5.2:** Write integration tests for the main backend API endpoints, mocking the responses from the Sage Engine.
    *   **DoD:** The tests verify the backend correctly handles success and error cases from the AI service.

---

## Milestone 3: MVP Frontend & Beta Launch

### D3.1 & D3.2: Dashboard UI
*   **Task 3.1.1:** Create a `Dashboard` page component that is shown after a user logs in.
    *   **DoD:** The component is rendered and displays placeholder text.
*   **Task 3.1.2:** Implement a `ForecastCard` component that takes forecast data as props and renders it as described in `DESIGN.md` (progress bar, text).
    *   **DoD:** The component renders correctly with mock data.
*   **Task 3.2.1:** Implement an `AlertCard` component that takes anomaly data as props and renders it as described in `DESIGN.md`.
    *   **DoD:** The component renders correctly with mock data.

### D3.3: Frontend-Backend Integration
*   **Task 3.3.1:** Implement frontend logic to call the backend `/insights/forecasts` endpoint after login and pass the data to the `ForecastCard` components.
    *   **DoD:** The dashboard displays real forecast data from the backend.
*   **Task 3.3.2:** Implement frontend logic to call the backend `/insights/anomalies` endpoint and pass the data to the `AlertCard` components.
    *   **DoD:** The dashboard displays real anomaly data from the backend.
*   **Task 3.3.3:** Polish the UI, add loading states, and handle potential API errors gracefully.
    *   **DoD:** The UI provides a smooth user experience even with network latency or errors.

### D3.4, D3.5, D3.6: Deployment & Beta
*   **Task 3.4.1:** Write Dockerfiles for the frontend, backend, and AI services.
    *   **DoD:** Each service can be built into a Docker image.
*   **Task 3.4.2:** Set up a cloud provider (e.g., AWS, GCP, Heroku) and deploy the application to a staging environment.
    *   **DoD:** The full application is running on a public URL and can be tested.
*   **Task 3.5.1:** Perform a final round of QA testing on the staging environment.
    *   **DoD:** The QA checklist is completed and all critical issues are resolved.
*   **Task 3.5.2:** Deploy the application to the production environment.
    *   **DoD:** The application is live on its final domain.
*   **Task 3.6.1:** Add a "Feedback" link in the UI that points to a pre-made Google Form/SurveyMonkey survey.
    *   **DoD:** The link is present and works.
