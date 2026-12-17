CSC1104 Data Mining and Data Warehousing Final Report - Group 21


Student 1: Eoin Shiels-Lloret       SID: 23414374
Student 2: Eoghan Sullivan         SID: 23338123


S1. Idea and Dataset Description

1.1. Introduction to our Problem and Idea 

The aim of our project is to analyse and make a prediction using our dataset, “Bank Marketing Dataset” that we found on Kaggle, to get a better understanding on how the characteristics of a customer can identify the factors that influence whether or not the customer would subscribe to their bank's term deposit.

The Bank Marketing Dataset follows an anonymous Portuguese bank that contacts its customers through marketing campaigns to promote their services, however, not all customers are interested in their offers. By analysing information on a customer, such as their age, account balance, employment status, and their previous marketing interaction outcomes, we hope to be able to analyse patterns and identify trends so that banks can get a better understanding of their customers and improve their marketing strategies.

Our main objective of this project is to investigate the dataset, and explore whether or not a customer's information can be used to predict if a customer will subscribe to a term deposit.

1.2. Dataset Description

The Bank Marketing Dataset contains 11,162 unique customer records, including information about the customers as well as their interactions with the Portuguese bank's marketing campaigns. The dataset includes both numerical and categorical data, which we can use to look at different customer characteristics and how they may affect the outcome of a marketing campaign. For our project, we have selected a number of variables from the dataset and divided them into three groups: our target variable, numerical variables and categorical variables.

Target Variable
The target variable is called “deposit”, which is whether a customer subscribed to a term deposit, with two possible outcomes: "yes" or "no".

Numerical Variables
We looked at numerical variables, which contain values that can be measured or counted. These include: 
Age: The customer’s age (Range: 18-95 years old)
Balance: The customer's average yearly account balance.
Campaign: Number of times the customer was contacted during the current marketing campaign.

Categorical Variables
We also looked at categorical variables, which separate customer information into different groups. These include: 
Job: Customer’s employment category.
Marital: The customer's marital status.
Poutcome: The outcome of the previous marketing campaign.
Housing: Whether the customer has a housing loan.
Our selected variables will help us to examine how a customer’s characteristics relate to whether they get a term deposit subscription.


S2. Dataset Preparation

2.1. Data Quality

Before we started analysing our data, we took a look at our dataset’s data quality to make sure that it was suitable for this project. In particular we focused on the completeness of our dataset. The main things that we looked out for were missing, null or NaN values as if there were many missing values then the data may be unreliable or there might be too little usable data for our prediction.

Looking into our code results for our features, we can see that our dataset had no missing values at all which meant that it was suitable for this project. If we would have found incomplete data, we would have used a measure of central tendency that we calculated to fill it in.
 

2.2. Feature Selection

After looking at our features and analysing their possible values and how they could affect our prediction we settled on 7 different features to use for our prediction. We chose a mixture of categorical and numerical data as we wanted to make sure that we were considering different aspects of the customers. We removed other variables that we were not using for our data analysis from the dataset.

These features we selected are:


2.3. Measuring the Central Tendency of our Dataset

We decided to measure the central tendency of our dataset to gain a deeper understanding of our data. In our findings these were the main takeaways that we had for each feature:

Feature
Takeaway
Age
There is a small difference of 2 years between the mean (41) and the median (39). 
Balance
There is a large difference between the mean (€1528) and the median (€550), meaning that there are outliers pulling the mean up causing the Balance to be positively skewed.
Campaign
There is a medium difference between the mean (2.79) and median (2), causing the data to be slightly positively skewed. Since this data represents calls, which must be a whole number, the median is the best representation of the typical number of contacts.
Job
The mode for Job was “management” showing that it was the most common job within our sample.
Marital Status
The mode for Marital Status was “married”, with more customers being married than “single” and “divorced” combined.
Housing
The mode for Housing was “no” but was almost evenly split with “yes” giving a balanced distribution.
Poutcome
The mode for Poutcome was overwhelmingly “unknown” with 75% which means that most people who were contacted had never been part of a campaign before. 


Looking at all of our findings, we gained a better understanding of our dataset which helped us when making our model for our prediction.


S3. Algorithm Description 

3.1. Algorithm Overview

For our project, we decided to use a Decision Tree classification algorithm to predict whether or not a customer will subscribe to a term deposit. Decision Trees are supervised learning algorithms that use labelled data to predict which category a record belongs to.

The algorithm splits our data into smaller groups based on their different characteristics and begins at the root node, then follows branches based on different conditions until reaching a leaf node that represents the final decision. In the case of this for our dataset, our algorithm uses our seven selected features, to classify customers into the two groups of those who subscribed “yes” and those who did not subscribe “no”.

3.2. Why Decision Trees?

We chose a Decision Tree algorithm as our aim is to classify customers into two groups, those who do and do not subscribe to a term deposit. The algorithm can work with both numerical and categorical features which suits our selected variables in our dataset. The final advantage is that Decision Trees are easy to interpret, allowing us to see how different characteristics can be used to make predictions clearly, which is useful for us to see which factors affect a customer to be more likely to subscribe to a term deposit.

3.3. Information Gain

Information Gain is used to determine what attribute should be selected when dividing up the data. It measures how much uncertainty is reduced after a split. To calculate this, we first calculate Entropy, which measures the uncertainty within a group. A group that contains an even mixture of “yes” and “no” outcomes will have a higher Entropy than one containing mostly the same outcome.

Entropy is calculated using:
Entropy(D) = −Σ pᵢ log₂(pᵢ)

Information Gain is calculated using:
Gain(D, A) = Entropy(D) − Σ (|Dᵥ| / |D|) × Entropy(Dᵥ)
The attribute with the highest Information Gain is preferred because it reduces uncertainty the most.

3.4. Top Down Induction of Decision Trees (TDIDT)

Top-Down Induction of Decision Trees (TDIDT), is a recursive method used to construct Decision Trees. It begins with the full training dataset, which then repeatedly divides into smaller groups based on the selected attributes.

This continues until an end condition is met, for example when all records belong to the same class. For our implementation, we use three approaches for selecting attributes:

Information Gain: Selects attribute that reduces the most uncertainty
Gain Ratio: Selects attribute with the highest Information Gain relative to the way the data is split
Gini Index: Selects the split that produces the lowest weighted impurity

These three approaches allow us to investigate how different attribute selection methods will affect the construction of our Decision Tree.


S4. Results and Analysis
4.1. Model Performance
To try and get the best performing model, we tried a wide variety of different attribute selection algorithms and we also tested different tree depths to see how it would affect our prediction. We primarily used accuracy over F1 score to compare the performance of each model as our target variable is very balanced with “yes” having 47.4% of the total and “no” having 52.6% of the total. The tree depths that we tested were 4, 5, 6, 7, 8, 10, 12 and 15.
What we found was that the strategy that we picked didn't have a large impact on the accuracy of our decision tree with Information Gain having an accuracy of 66.05%, Gini Index 66.2% and Gain Ratio with 65.38%. Looking into this, one reason for the similar performance could be that the three methods all chose Poutcome as their first feature to split on resulting in similar initial splits.
However, the tree depth did have some impact. The accuracy of our models slowly improved from 63% to 66% as we increased the depth of our trees. Once our trees hit a depth of 7 their accuracy scores plateaued and stopped improving, so we based our final results on a depth of 7.
4.2. Feature Importance
We calculated how the three different algorithms weighed the features' importance to see which features had the biggest impacts. Looking at our results in Fig 1.1. we can see that all of the models placed Poutcome as the most important feature. This indicates that the outcome of a customer's previous marketing campaign had the strongest influence on the model's predictions.
For the remaining features, information gain and gini index chose housing and balance as the second and third most important features whereas gain ratio chose age and job. 
The difference in feature importance helps explain why the Gain Ratio model’s tree had a different structure from the other models.
4.3. Insights in our Results
When we looked into the trees that our models generated, if a customer's previous outcome was successful the models would predict that the customers subscribe most of the time.

With regards to jobs, the models consistently predicted that a customer would not get a subscription if their job was “blue-collar”. On the other hand, customers whose job was “retired” were consistently predicted to subscribe to the bank deposit.

The Gain Ratio model produced much lower leaves than the other models. Information Gain had 60 leaves, Gini Index 66 and Gain Ratio had just 33 leaves as seen in Fig 1.2. This shows that it created a simpler decision tree although this meant that it had a small reduction in accuracy.

Another insight was that if a customer whose Poutcome was not successful and was a young student who had been reached out to more than 6 times, the model would predict that that customer would subscribe. The actual true positive rate for this prediction was 131/157 or 83.4% so it was a good prediction.

The models also predicted yes for customers whose Poutcome was unsuccessful, were older than 60 and had a large balance. The true positive rate for this prediction was 112/146 or 76.7%, another good prediction.

4.4. Conclusion

Overall, this project has helped us gain a better understanding into how we can analyse and use different algorithms with our data to make an accurate prediction in our project. By using Decision Trees, we were able to identify patterns within our dataset and compare how different attribute selection methods affected our predictions.

Even though our models were able to make predictions with some level of success, an accuracy of 66.2% shows us that there is still some room for improvement. Overall, we achieved our main objective of investigating our research question on whether customer information and characteristics could be used to predict if a customer would subscribe to a bank deposit, while we also gained a better understanding of how different Decision Tree attribute selection methods perform on the real-world data of our dataset.

Finally, if we were to do this project again, we would have tested different classification algorithms and features from our dataset to see if we could get better results or different insights.





S5. Appendix

Feature Importance

Fig 1.1.

Example of one of our Decision Tree Models (Gain Ratio)
Fig 1.2.
