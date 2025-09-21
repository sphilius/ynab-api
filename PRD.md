# Product Requirements Document: YNAB Sage

## 1. Introduction & Vision

**Vision:** To empower YNAB users to move from reactive budget management to proactive financial planning by providing intelligent, AI-driven insights and forecasts. YNAB Sage will act as a "financial first mate," helping users navigate their financial journey with more confidence and less manual effort.

**Problem:** Budgeting is often a reactive process. Users record what they've already spent and adjust accordingly. They lack tools to easily forecast the impact of their current habits on the rest of the month or to quickly spot anomalies that could signal a mistake or fraud.

**Solution:** YNAB Sage will connect to a user's YNAB account to provide:
1.  **Predictive Forecasting:** "Where is my money going?" becomes "Where is my money *headed*?"
2.  **Anomaly Detection:** "Did I really spend that?" is answered before the user even has to ask.

## 2. Guiding Principles

We adhere to the following pirate codes to keep our ship on course:

*   **YAGNI (You Ain't Gonna Need It):** We will not build features on the assumption that they *might* be useful later. We will focus on the core value proposition first.
*   **DRY (Don't Repeat Yourself):** We will create modular, reusable code and documentation.
*   **KISS (Keep It Simple, Sailor):** The product should be simple to understand and use. The complexity of the AI models should be hidden behind a clean, intuitive interface.
*   **Pareto Principle (80/20 Rule):** We will focus our efforts on the 20% of features that will deliver 80% of the value to our users. For the MVP, this means focusing on forecasting and anomaly detection above all else.

## 3. User Personas

*   **"The Busy Professional" (Alex, 35):**
    *   **Bio:** Alex is a software developer who loves YNAB for the control it gives them over their finances. However, they are often too busy to check their budget daily.
    *   **Needs:** Wants a quick, high-level overview of their financial health without deep-diving into every transaction. Needs alerts for significant events (large purchases, potential overspending) to stay on track with minimal effort.
    *   **Quote:** "I just want to know if I'm on track for the month without spending 20 minutes looking at spreadsheets."

*   **"The Financial Optimizer" (Maria, 42):**
    *   **Bio:** Maria is a project manager who treats her personal budget like a professional project. She loves data and is always looking for ways to optimize her spending and saving.
    *   **Needs:** Wants deeper insights and data-driven predictions to make more informed financial decisions. She would be an early adopter of features like "what-if" scenarios.
    *   **Quote:** "If I can see where I'm headed, I can make small changes now to hit my goals later."

## 4. Objectives and Key Results (OKRs)

### Objective 1: Launch a successful MVP that provides tangible value to YNAB users.
*   **Key Result 1:** Onboard 100 beta users within the first month of the beta launch.
*   **Key Result 2:** Achieve a 40% weekly active user rate among beta testers.
*   **Key Result 3:** Receive a user satisfaction score of 4 out of 5 or higher on a post-beta survey.

### Objective 2: Validate the core AI-driven features with real-world data.
*   **Key Result 1:** Achieve a forecast accuracy of 85% or higher for monthly category spending predictions (compared to actuals at month-end).
*   **Key Result 2:** Ensure the anomaly detection model has a precision rate of 90% (i.e., 90% of flagged transactions are confirmed as "unusual" by the user).
*   **Key Result 3:** Reduce the model inference time to under 5 seconds per user to ensure a responsive experience.

## 5. Key Performance Indicators (KPIs)

These are the long-term metrics we will use to measure the health and success of the product post-launch.

*   **User Engagement:**
    *   Weekly Active Users (WAU)
    *   Session Duration
    *   Insight Interaction Rate (e.g., clicks on "view transaction" for an alert)
*   **Product Performance:**
    *   Model Accuracy (forecasting and anomaly detection)
    *   API Error Rate (for calls to the YNAB API)
    *   Application Uptime
*   **User Satisfaction:**
    *   Net Promoter Score (NPS)
    *   User feedback ratings and reviews

## 6. MVP Feature Requirements

For the initial launch (MVP), we will focus exclusively on the following:

| Feature ID | Feature Name | Description | User Persona | Priority |
|------------|--------------|-------------|--------------|----------|
| FS-01 | Secure YNAB Authentication | User can connect their YNAB account using the official OAuth2 flow. The connection can be revoked at any time. | Alex, Maria | Must-Have |
| FS-02 | Spending Forecast | The app displays a forecast of spending for key budget categories for the current month. | Alex, Maria | Must-Have |
| FS-03 | Anomaly Alerts | The app displays a list of transactions that have been flagged as anomalous based on size, frequency, or payee. | Alex | Must-Have |
| FS-04 | Basic User Dashboard | A single, clean page where the user can view the forecasts and alerts. | Alex, Maria | Must-Have |
