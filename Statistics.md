## R-squared and S in linear and non-linear regressions
For linear models, the sums of the squared errors always add up in a specific manner: SS Regression + SS Error = SS Total. 

This seems quite logical. The variability that the regression model accounts for plus the error variability add up to equal the total variability. Further, R-squared equals SS Regression / SS Total, which mathematically must produce a value between 0 and 100%.

In nonlinear regression, SS Regression + SS Error does not equal SS Total! This completely invalidates R-squared for nonlinear models, which no longer has to be between 0 and 100%

It's true that some software packages calculate R-squared for nonlinear regression. However, academic studies have shown that this approach is invalid. Using R-squared to evaluate nonlinear models will generally lead you astray. You don't want this! That's why Minitab doesn't offer R-squared for nonlinear regression.

Instead, compare S values, and go with the smaller values.

## Insight about multicolinearity
On to your question. The results are certainly fishy in some way. You have high p-values for the two predictors but a pretty low p-value for the entire model. You also have a moderate R-squared of 44.5%. That R-squared is pretty good for the variables involved--just two predictors (with one being a lagged version) explaining nearly half the variance of something as complex as labor force participation.

I can't determine the issue with certainty from this output but I do have several ideas.

First, you may have highly multicollinear (i.e. highly correlated) predictors. Multicollinearity can reduce the significance of your predictors but not affect the model fit statistics like R-squared. In Minitab, the regression output displays a variance inflation factor (VIF) for each predictor to detect multicollinearity. Read my post on multicollinearity for more details.

Additionally, if there is an overall trend that affects both the predictors and the response, this produces biased coefficient estimates. The mutual trend is a confounding variable that is not accounted for by the model (e.g. your model is under-specified). However, I think that condition generally increases the significance of both the predictors and the R-squared value. But, it's something to consider if there is a mutual trend for both sides of the equation. If this is the case, you'd need to use subject-area knowledge to correctly specify the model.

## Linear or Nonlinear Regression? That Is the Question.
http://blog.minitab.com/blog/adventures-in-statistics-2/linear-or-nonlinear-regression-that-is-the-question

## What Are the Effects of Multicollinearity and When Can I Ignore Them?
http://blog.minitab.com/blog/adventures-in-statistics-2/what-are-the-effects-of-multicollinearity-and-when-can-i-ignore-them
While multicollinearity (correlations between the predictors) does cause specific problems, it doesn't affect the fit or the predictions of a model. If the predictions are more important to you than the estimating the effect of each predictor, you might not need to do anything


## Residual Plots for Regression Analysis
Why? To start, let’s breakdown and define the 2 basic components of a valid regression model:
`Response = (Constant + Predictors) + Error`
Another way we can say this is:
`Response = Deterministic + Stochastic`

The non-random pattern in the residuals indicates that the deterministic portion (predictor variables) of the model is not capturing some explanatory information that is “leaking” into the residuals. The graph could represent several ways in which the model is not explaining all that is possible. Possibilities include:

* A missing variable
* A missing higher-order term of a variable in the model to explain the curvature
* A missing interaction between terms already in the model
Identifying and fixing the problem so that the predictors now explain the information that they missed before should produce a good-looking set of residuals!

In addition to the above, here are two more specific ways that predictive information can sneak into the residuals:

The residuals should not be correlated with another variable. If you can predict the residuals with another variable, that variable should be included in the model. In Minitab’s regression, you can plot the residuals by other variables to look for this problem.
 
Adjacent residuals should not be correlated with each other (autocorrelation). If you can use one residual to predict the next residual, there is some predictive information present that is not captured by the predictors. Typically, this situation involves time-ordered observations. For example, if a residual is more likely to be followed by another residual that has the same sign, adjacent residuals are positively correlated. You can include a variable that captures the relevant time-related information, or use a time series analysis. In Minitab’s regression, you can perform the Durbin-Watson test to test for autocorrelation.

So, a random residual plot means a linear relationship between variables.
The residuals should represent random error. Therefore, you should not be able to predict the values of the residuals.

### What steps should be taken with regression with the residual plots are problematic?
In general, you need to:
1. Use subject-area knowledge to identify the cause of the problem.
2. Re-specify your model to address that problem. 
3. Check the residual plots to verify that the new model has fixed the problem.

The first step is to determine what is causing the problem. Is it a missing predictor? A missing higher-order term to model curvature? Or is it heteroscedasticity (non-constant variance)? These will each tend to have a different appearance in the residual plots. A missing term will often show up as a pattern (see the second residuals vs fits plot in this post for an example). Heteroscedasticity looks like a fan shaped increased spread in the residuals.

The corrective actions varies depending on what type of problem is exhibited in your residuals. For example, you can add any missing predictors or higher-order terms to the model. In Minitab, you can plot the residuals by other variables to see if the residuals are related to other variables, which can help you identify these missing terms.

Fixing heteroscedasticity often entails changing the form of your variables in some manner. You can:

* use [weighted regression](http://blog.minitab.com/blog/adventures-in-statistics-2/curing-heteroscedasticity-with-weighted-regression-in-minitab-statistical-software) to change the weight placed on each data point.
* change the form of the predictors, often from a total to a rate (e.g. total number of accidents to accidents per a population size).
* use a [Box-Cox transformation](http://blog.minitab.com/blog/statistics-and-quality-improvement/see-how-easily-you-can-do-a-box-cox-transformation-in-regression) to transform the response variable.

To see an example of what heteroscedastic residuals look like, click the link for weighted regression.
