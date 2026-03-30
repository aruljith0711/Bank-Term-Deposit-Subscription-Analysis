## Bank Term Deposit Subscription Analysis

This project focuses on analyzing and predicting customer subscription to term deposits offered by a Portuguese banking institution through direct marketing campaigns, primarily via phone calls. The goal is to uncover factors influencing subscription decisions.

### Dataset
The dataset, sourced from the UCI Machine Learning Repository (Moro et al., 2011), comprises 4,521 instances with 16 attributes. It includes client demographics (age, job, marital status, education), financial information (balance, housing/personal loans, default status), and details about past and current marketing contacts (contact type, day, month, duration, number of contacts, days since last contact, and outcome of previous campaigns).

### Key Objectives
*   **Exploratory Data Analysis (EDA) & Visualization:** Investigate relationships between various client attributes and their subscription behavior.

### Insights & Findings
*   **Call Duration is Key:** A strong positive correlation exists between call duration and subscription success, indicating that longer, more engaging conversations are crucial.
*   **Financial Stability:** Clients without existing housing or personal loans show a significantly higher propensity to subscribe, suggesting disposable income and fewer liabilities are positive indicators.
*   **Demographic Influence:** 
    *   Customers aged 60+ are more likely to subscribe.
    *   Students and retired individuals exhibit higher conversion rates compared to other job types.
    *   Tertiary education levels are associated with increased subscription rates.
*   **Campaign Effectiveness:**
    *   A client's likelihood of conversion increases substantially if their previous campaign outcome was a 'success'.
    *   However, high-frequency calling within the current campaign is often counterproductive, with subscription rates generally declining as the number of contacts increases.
    *   May shows the highest number of contacts but the lowest subscription rate, while October and December, despite fewer contacts, yield the highest success rates.
*   **Data Imbalance:** The dataset is highly imbalanced, with only 11.5% of targeted customers subscribing to the term deposit.

### Conclusion
This analysis highlights that a strategic approach focusing on financially stable demographics, leveraging previous positive interactions, and optimizing call engagement (duration) while avoiding excessive contact frequency, can significantly improve term deposit subscription rates.
