# 🚕 Taxi Fare Analysis: Impact of Payment Method on Fare Amount (Statistical Analysis)

##  Project Overview
In the competitive taxi and ride-hailing industry, maximizing revenue is crucial for ensuring long-term sustainability and driver profitability. With the increasing adoption of digital payments, it becomes important to understand whether **payment methods influence customer spending behavior**.

This project applies **statistical analysis** to investigate whether the **total fare amount differs significantly depending on payment type**, specifically comparing:

- 💳 Card Payments  
- 💵 Cash Payments  

By leveraging data-driven insights, this study aims to provide actionable recommendations that can help taxi operators and drivers optimize earnings without negatively impacting customer experience.

#  Problem Statement
Taxi drivers and operators often observe that passengers who pay digitally (card payments) may have higher fare amounts compared to passengers who pay with cash.

However, this observation needs statistical validation.

Since fare amount directly impacts driver revenue, understanding whether **payment type has a measurable influence on fare pricing** can support better business decisions such as:

- promoting digital payments
- adjusting incentive programs
- optimizing customer payment experience


#  Objective
The primary goal of this project is to conduct a **hypothesis test** to determine whether:
> Customers who pay using credit cards are associated with higher fare amounts compared to those paying with cash.
This project uses Python-based statistical techniques such as:
- descriptive statistics
- exploratory data analysis (EDA)
- independent sample t-test (Welch's t-test)


#  Research Question
### **Does the method of payment have a significant impact on the total fare amount?**

#  Dataset Description
The dataset contains detailed taxi trip information with the following features:

| Feature | Description |
|--------|-------------|
| passenger_count | Number of passengers in the trip |
| payment_type | Payment method used (Card / Cash) |
| fare_amount | Total trip fare amount |
| trip_distance | Total trip distance (miles/km depending on dataset) |
| duration | Trip duration in minutes |

# 🔍 Exploratory Data Analysis (EDA)

### 1️ Data Understanding
- Checked dataset shape and column types
- Verified correct formatting of numerical columns like fare and distance

### 2️ Missing Values & Data Cleaning
- Missing values were checked and handled if present
- Ensured fare amounts, trip distance, and duration values were valid

### 3️ Passenger Count Distribution
Passenger count was analyzed to understand common trip types.

Insight:
Most taxi rides are typically dominated by **1 passenger trips**, meaning fare behavior is strongly influenced by solo travelers.

### 4️ Trip Distance vs Fare Amount
Trip distance was compared against fare amount to validate fare consistency.

Insight:
Fare amount generally increases with distance, confirming logical fare structure.


### 5️ Payment Type Distribution
Payment type frequency was analyzed.

 Insight:
Payment type is a major categorical variable that may reflect different customer segments:
- card users may include corporate or premium customers
- cash users may include price-sensitive customers

---

### 6️ Fare Amount Comparison by Payment Type
A descriptive comparison was performed to check whether:

- Card users pay more on average
- Cash users pay less on average

This observation formed the foundation for hypothesis testing.


#  Hypothesis Testing Approach

##  Why Hypothesis Testing?
EDA provides trends and visual insights, but it does not confirm whether differences are statistically significant.

Therefore, hypothesis testing was applied to validate the relationship between:

- payment method
- fare amount

---

#  Statistical Test Used: Independent Sample t-test (Welch’s t-test)

### Test Type:
**Welch’s t-test** was used instead of a standard t-test.

 Why Welch’s t-test?
- It does not assume equal variance between groups.
- It is more reliable for real-world datasets where variance differs across segments.

---

#  Hypotheses Definition

### Null Hypothesis (H₀):
> There is no significant difference in fare amounts between card and cash payments.
### Alternative Hypothesis (H₁):
> The average fare amount differs significantly between card and cash payments.

#  Implementation Summary
The dataset was divided into two independent samples:
- **Card sample** → fare amounts where payment type is Card  
- **Cash sample** → fare amounts where payment type is Cash  
Then Welch’s t-test was applied.

#  Results of Hypothesis Test
### Test Output:
- **t-statistic = 46.15**
- **p-value = 0.0**

#  Interpretation of Results

###  p-value Analysis
Since:
> p-value < 0.05
we reject the null hypothesis.
There is a statistically significant difference between fare amounts paid by card users vs cash users.

###  t-statistic Interpretation
The extremely high t-statistic value indicates a very strong difference between the means of the two groups.
Card payments are strongly associated with higher fare amounts compared to cash payments.

#  Business Insights & Findings

##  Key Finding
 **Customers who pay using card tend to generate higher fare revenue than customers who pay using cash.**

This may occur due to multiple behavioral and economic factors:
- card users are less price-sensitive
- card payments reduce friction and encourage higher spending
- card users may travel longer distances (airport/business rides)
- corporate rides are often card-based
- cash users may avoid longer rides due to immediate payment burden

# Recommendations
- Taxi operators should encourage card payments through:
    - easy QR/card payment support
    - POS availability
    - digital payment promotions
-Drivers can be rewarded for card-based trips, since those trips generate higher revenue on average.
- Card payments can be used as a segmentation feature to identify high-value riders for:
    - premium services
    - airport route optimization
    - loyalty programs
- Ensuring smooth digital payments improves customer experience while increasing probability of higher fare rides.

###  Limitations of the Study
Although results show a strong relationship, correlation does not always mean causation.

Possible confounding factors include:

- trip distance
- time of day
- surge pricing / peak demand
- pickup-drop location (airport vs local)
- customer category (business vs regular)

Future work can include regression-based modeling to isolate these effects.

#  Conclusion
This project successfully applied statistical hypothesis testing to validate that:

✅ Payment method has a significant impact on taxi fare amounts.  
✅ Card-paying customers are strongly associated with higher fares than cash-paying customers.  
✅ Taxi operators can use these insights to optimize revenue strategies through digital payment adoption.
