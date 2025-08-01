## Subscription Cohort Analysis and Predictive Modeling

### Overview

This project focuses on a comprehensive analysis of subscription data. The primary objective is to understand subscription patterns through data preprocessing and feature engineering, and to build a predictive model to classify whether a subscription was paid or not. Three different machine learning models—Logistic Regression, K-Nearest Neighbors, and Random Forest—were trained and evaluated to identify the best-performing model for this task.

#### Dataset

The analysis uses the `Subscription Cohort Analysis Data.csv` dataset, which contains the following columns:

* **customer\_id**: A unique identifier for each customer.
* **created\_date**: The date the subscription was created.
* **canceled\_date**: The date the subscription was canceled (if applicable).
* **subscription\_cost**: The cost of the subscription.
* **subscription\_interval**: The frequency of the subscription (e.g., 'month' or 'year').
* **was\_subscription\_paid**: A categorical column indicating if the subscription was paid ('Yes' or 'No').

#### Data Preprocessing and Feature Engineering

The following steps were taken to prepare the data for modeling:

1.  **Binary Conversion**: The `was_subscription_paid` column was converted from categorical ('Yes', 'No') to numerical (1, 0) to serve as the target variable for the models.
2.  **Date Conversion**: The `created_date` and `canceled_date` columns were converted to datetime objects, which is essential for performing time-based calculations.
3.  **Subscription Duration**: A new feature, `subscription_duration`, was created. For canceled subscriptions, this represents the number of days between the creation and cancellation dates. For active subscriptions, it is the number of days from the creation date to the present day.
4.  **Date Feature Extraction**: Additional features were extracted from the date columns, including `created_month`, `created_day_of_week`, `canceled_month`, and `canceled_day_of_week`.
5.  **Categorical Encoding**: The `subscription_interval` column was mapped to numerical values (1 for 'month' and 2 for 'year').
6.  **Missing Value Handling**: Missing values in the `canceled_month` and `canceled_day_of_week` columns (corresponding to active subscriptions) were filled with 0.
7.  **Feature Scaling**: The numerical features `subscription_cost` and `subscription_duration` were normalized using `StandardScaler` to ensure they have a mean of 0 and a standard deviation of 1, which helps in model convergence and performance.
8.  **Column Dropping**: The `customer_id`, `created_date`, and `canceled_date` columns were dropped as they are not needed for the predictive models.

#### Modeling and Evaluation

The preprocessed data was split into training and testing sets (80% and 20%, respectively) with a `random_state` of 42 to ensure reproducibility. Three classification models were trained on the training data and evaluated on the test data using Accuracy, Precision, Recall, and F1 Score.

The models and their performance metrics are as follows:

| Model | Accuracy | Precision | Recall | F1 Score |
| :--- | :--- | :--- | :--- | :--- |
| **Logistic Regression** | 96.42% | 96.42% | 100.00% | 98.18% |
| **K-Nearest Neighbors** | 94.95% | 97.30% | 97.47% | 97.38% |
| **Random Forest** | 96.09% | 98.14% | 97.80% | 97.97% |

#### Conclusion

All three models demonstrated strong performance in predicting whether a subscription was paid. The **Logistic Regression** model achieved a perfect recall of 100%, making it the best choice if the priority is to correctly identify all paid subscriptions. The **Random Forest** model, on the other hand, had the highest precision, making it the most reliable model when it predicts a subscription was paid. The choice between these models depends on the specific business objective.
