# A. Description about the ICP

This lesson covers regression models. 

Regression models assume a relationship between one dependent variable and the explanatory variable(s). An equation is applied to define this relationship

Linear regression assumes a linear relationship between the outcome and the predictor variables. A Linear Function equation is applied. It can be both simple (1 Explanatory variable) or multiple (2+ Explanatory Variables). 

# B. Objective 

### Part 1

Using the House Prices dataset, delete all the outlier data for the GarageArea field. Outlier data can be viewed by plotting GaurageArea and SalePrice in a scatter plot.

### Part 2

Using the Restaurant Revenue Prediction dataset, create Multiple Regression. Evaluate the models RMSE and R2 score. 

### Part 3

Build a model on top of the 5 most correlated features to the target label (revenue). Evaluate the models RMSE and R2 score and compare them to the results from part 2

# C. Design/ implementation

original source code output: 

**Preprocessing.py**

Skewness Graph:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%205/screenshots/1.png)

Overall Quality vs Sales Price:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%205/screenshots/2.png)

Skew, correlation of numeric features to Sale price, and Quality pivot:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%205/screenshots/3.png)

Count of null values: 

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%205/screenshots/4.png)

**regression.py**

Linear Regression Model of Actual Price to Predicted Price:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%205/screenshots/5.png)

R-squared and RMSE score:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%205/screenshots/6.png)

### Part 1

Code to view scatter plot:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%205/screenshots/pt1_codeB.png)

Scatter plot of Garage Area to Sales Price without changes:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%205/screenshots/pt1_A.png)

By visually judging the first scatter plot, I decided anything with a Garage Area less than 175 or greater than 1000 was an outlier. So here I manually removed the values that fit those conditions.

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%205/screenshots/pt1_codeA.png)

Scatter plot after outliers are dropped:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%205/screenshots/pt1_B.png)

### Part 2

Load in data and preprocessing:

Here the non-numeric features, "City Group" and "Type" are encoded using fit_transform. Next missing values are dropped. Then I removed outliers of 'revenue. Now X is assigned everything except 'Id' and 'revenue' while y is 'revenue'.

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%205/screenshots/pt2_codeA.png)

Linear regression model output:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%205/screenshots/pt2_outputA.png)

You can see our Linear Regression Model did not turn out very linear. Some values are where we want them, but not most.

R-squared and RMSE:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%205/screenshots/pt2_outputB.png)

The R-squared value is ~ -1.52. Since it is negative, that means the model fits worse than a horizontal line. 

The RMSE value is ~ 0.376 

### Part 3

This code plots a visual graph of the predictors with the most correlated to revenue:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%205/screenshots/pt3_codeA.png)

Graph of features:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%205/screenshots/pt3_outputA.png)

So, I took the top 5 values, P28, P26, P29, P11, and P9 as the only predictors.

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%205/screenshots/pt3_codeB.png)

Graph:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%205/screenshots/pt3_outputB.png)

R-squared and RMSE

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%205/screenshots/pt3_outputC.png)

The results are slightly better, but still not great. So, I decided to try a different approach to pick the most relevant features. 

This code output the top and bottom 5 features on correlation to revenue. The results are P2, P28, P6, P21, and P11. Two out of 5 of these are the same as the previous measurment.

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%205/screenshots/part%203(1)_code.png)

Output:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%205/screenshots/pt3(1)_outputB.png)

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%205/screenshots/pt3(1)_outputA.png)

The s-squared and RMSE values still aren't amazing, but it was the best results so far.

# D. Video link 

https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%205/video_5.mkv

# E. Conclusion 
### I. What you have learned from the ICP 

This lesson I enjoyed messing around with different ways to change a linear regression model. Each detail really did change the outcome.

## II. What challenge you have faced

It was challenging to see poor results and grasp what could be changed to get a better outcome.