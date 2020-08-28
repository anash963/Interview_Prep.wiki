**1. What are the essential steps in a predictive modeling project?**

It consists of the following steps -


1. Establish business objective of a predictive model

2. Pull Historical Data - Internal and External

3. Select Observation and Performance Window

4. Create newly derived variables

5. Split Data into Training, Validation and Test Samples

6. Clean Data - Treatment of Missing Values and Outliers

7. Variable Reduction / Selection

8. Variable Transformation

9. Develop Model

10.Validate Model

11.Check Model Performance

12.Deploy Model

13.Monitor Model



**2. What are the applications of predictive modeling?**

Predictive modeling is mostly used in the following areas -

1.Acquisition - Cross Sell / Up Sell

2.Retention - Predictive Attrition Model

3.Customer Lifetime Value Model

4.Next Best Offer

5.Market Mix Model

6.Pricing Model

7.Campaign Response Model

8.Probability of Customers defaulting on loan

9.Segment customers based on their homogenous attributes

10.Demand Forecasting

11.Usage Simulation

12.Underwriting

13.Optimization - Optimize Network


**3. Define observation and performance window?**
http://www.listendata.com/2016/08/observation-and-performance-window.html

**4. How to handle missing values?**

We fill/impute missing values using the following methods. Or make missing values as a separate category.

1.Mean Imputation for Continuous Variables (No Outlier)

2.Median Imputation for Continuous Variables (If Outlier)

3.Cluster Imputation for Continuous Variables

4.Imputation with a random value that is drawn between the minimum and maximum of the variable [Random value = min(x) + (max(x) - min(x)) * ranuni(SEED)]

5.Impute Continuous Variables with Zero (Require business knowledge)

6.Conditional Mean Imputation for Continuous Variables

7.Other Imputation Methods for Continuous  - Predictive mean matching, Bayesian linear regression, Linear regression ignoring model error etc.

8.WOE for missing values in categorical variables

9.Decision Tree, Random Forest, Logistic Regression for Categorical Variables

10.Decision Tree, Random Forest works for both Continuous and Categorical Variables

11.Multiple Imputation Method

**5. How to treat outliers?**

There are several methods to treat outliers -
1. Percentile Capping
2. Box-Plot Method
3. Mean plus minus 3 Standard Deviation
4. Weight of Evidence
https://www.listendata.com/2015/01/detecting-and-solving-problem-of-outlier.html

**6. Explain Dimensionality / Variable Reduction Techniques**

### Unsupervised Method (No Dependent Variable)
1.Principal Component Analysis (PCA)

2.Hierarchical Variable Clustering (Proc Varclus in SAS)

3.Variance Inflation Factor (VIF)

4.Remove zero and near-zero variance predictors

5.Mean absolute correlation. Removes the variable with the largest mean absolute correlation. 
See the detailed explanation of mean absolute correlation http://www.listendata.com/2015/06/simplest-dimensionality-reduction-with-r.html

6.Supervised Method (In respect to Dependent Variable)

### For Binary / Categorical Dependent Variable
1.Information Value

2.Wald Chi-Square

3.Random Forest Variable Importance

4.Gradient Boosting Variable Importance

5.Forward/Backward/Stepwise - Variable Significance (p-value)

6.AIC / BIC score

**For Continuous Dependent Variable**
1.Adjusted R-Square

2.Mallows' Cp Statistic

3.Random Forest Variable Importance

4.AIC / BIC score

5.Forward / Backward / Stepwise - Variable Significance


**7. How VIF is calculated and interpretation of it?**

VIF measures how much the variance (the square of the estimate's standard deviation) of an estimated regression coefficient is increased because of collinearity. If the VIF of a predictor variable were 9 (√9 = 3) this means that the standard error for the coefficient of that predictor variable is 3 times as large as it would be if that predictor variable were uncorrelated with the other predictor variables.

Steps of calculating VIF
Run linear regression in which one of the independent variable is considered as target variable and all the other independent variables considered as independent variables
Calculate VIF of the variable. VIF = 1/(1-RSquared)

**8. Do we remove intercepts while calculating VIF?**

No. VIF depends on the intercept because there is an intercept in the regression used to determine VIF. If the intercept is removed, R-square is not meaningful because it may be negative in which case one can get VIF < 1, implying that the standard error of a variable would go up if that independent variable were uncorrelated with the other predictors.

**9.How AUC, Concordance and Discordance are calculated?**

**10.Explain important model performance statistics**

1.AUC > 0.7. No significant difference between AUC score of training vs validation.

2.KS should be in top 3 deciles and it should be more than 30

3.Rank Ordering. No break in rank ordering.

4.Same signs of parameter estimates in both training and validation
http://www.listendata.com/2015/01/model-performance-in-logistic-regression.html

**11. Explain collinearity between continuous and categorical variables. Is VIF a correct method to compute collinearity in this case?**

Collinearity between categorical and continuous variables is very common. The choice of reference category for dummy variables affects multicollinearity. It means changing the reference category of dummy variables can avoid collinearity. Pick a reference category with highest proportion of cases.

VIF is not a correct method in this case. VIFs should only be run for continuous variables. The t-test method can be used to check collinearity between continuous and dummy variable.
We can also safely ignore collinearity between dummy variables. To avoid high VIFs in this case, just choose a reference category with a larger fraction of the cases .

**12. What is Fisher Scoring in Logistic Regression?**

Logistic regression estimates are calculated by maximizing the likelihood function. The maximization of the likelihood is obtained by an iterative method called Fisher's scoring. It's an optimization technique. In general, there are two popular iterative methods for estimating the parameters of a non-linear equations. They are as follows -
Fisher's Scoring
Newton-Raphson
Both are similar except that the Newton-Raphson uses matrix of second order derivatives of log-likelihood function and Fisher uses Information Matrix. In SAS, the default optimization method in PROC LOGISTIC is Fisher's Scoring.

The algorithm completes when the convergence criterion is satisfied or when the maximum number of iterations has been reached. Convergence is obtained when the difference between the log-likelihood function from one iteration to the next is small.


**13. Difference between Factor Analysis and PCA?**

The main 3 difference between these two techniques are as follows -
1.In Principal Components Analysis, the components are calculated as linear combinations of the original variables. In Factor Analysis, the original variables are defined as linear combinations of the factors.
2.Principal Components Analysis is used as a variable reduction technique whereas Factor Analysis is used to understand what constructs underlie the data.
3.In Principal Components Analysis, the goal is to explain as much of the total variance in the variables as possible. The goal in Factor Analysis is to explain the covariances or correlations between the variables.
 


