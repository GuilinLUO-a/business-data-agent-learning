# Business Data Agent Learning Journey

My learning journey from Python fundamentals to a business data analysis AI agent.

## Progress

- [x] Week 1 - Python Foundation
- [ ] Week 2 - Sales Data Analyzer
  - Day 1: I learned that how to do some analysis on the data
    - 1. Check the distribution in the dataset
    - 2. Check the datasize and missing values or null in the dataset
    - 3. Drop the null or missing data in the dataset
      - If the missing data or null data is less than 1% you can drop them
      - If missing data is 1-5%, then delete it or impute them
      - if missing data is larger than 5%:
        - Delete the whole column
        - Delete the whole row
        - Impute them with advanced methods: like KNN, etc.
    - 4. Convert unsolved data into data that can be solved: like datestamp to date
    - 5. Remove the duplicates
    - 6. Filter out error:
      - Like the price should not be negative(we should talk to our clients first)
    - 7. Strip white space
    - 8. Standardize features:
      - Check the distribution
      - Remove the whitespaces
      - Consistency case: lower to higher
      - Consistency mapping
    - 9. Feature engineering
      - Create new useful features using the existing features
  - Day 2: Today I converted the business customers into different customer types based on RFM framework:
  - RFM framework:
    - Recency
    - Frequency
    - Monetary Value
  - Type of customers:
    - Champions
    - Loyal Customers
    - Big Spenders
    - At-Risk
    - Others
  - Day 3: Today I used some time-series models to predict the next sales num
    - What I learned today:
      - 1. The dataset is time-series dataset and the demand is intermittent and event-driven, increasing data size just improves marginally, therefore, we can only just use small amount of the dataset when the computing resources are limited
      - 2. We can use MAE and RMSE to evaluate the loss, and MAE can handle the spikes more
      - 3. Naive is always the baseline for predicting things on time-series, if the later model is worse than this, meaning this model might underperform
      - 4. Models used today:
        * Naive
        * Rolling window
        * Rolling window for more advanced version
        * Exponential Smoothing model
    - In order to catch up the studying process I'll stop here, cuz later is something about another business model, I don't have enough time to do some research on this lol.  
- [ ] Week 3 - LLM Sales Analyst
- [ ] Week 4 - Function Calling Agent
- [ ] Week 5 - Business Analysis Agent
- [ ] Week 6 - LangGraph Workflow
- [ ] Week 7 - System Integration