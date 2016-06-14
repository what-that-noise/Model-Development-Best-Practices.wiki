#Origin of Regression
The earliest form of regression was the method of least squares, published by Legendre in 1805 followed by Gauss in 1809. They both applied the method to the problem of determining, from astronomical observations, the orbits of bodies about the Sun (mostly comets, but also later the then newly discovered minor planets). Gauss went on to further development of the theory of least squares including the Gauss–Markov theorem that is crucial for why it is useful in modeling: *...in a linear regression model in which the errors have expectation zero and are uncorrelated and have equal variances, the best linear unbiased estimator (BLUE) of the coefficients is given by the ordinary least squares (OLS) estimator.* 

**Remember this theorem because a big part of validating regression models is verifying whether these conditions hold!**

The term "regression" was actually coined by Francis Galton in the nineteenth century to describe a biological phenomenon - the phenomenon being that the heights of descendants of tall ancestors tend to regress down towards a normal average (which he supposedly he called regressing toward mediocrity, which is not appreciated by us less than tall people and could explain why his name is not in many regression textbooks). 

As can be observed from googling the general term *regression*, regression methods continue to be an area of active research. For instance, in the past few decades new methods have been developed for robust regression, regression involving correlated responses such as time series and growth curves, regression in which the predictor (independent variable) or response variables are curves, images, graphs, or other complex data objects, regression methods accommodating various types of missing data, nonparametric regression, Bayesian methods for regression, regression in which the predictor variables are measured with error, regression with more predictor variables than observations, causal inference with regression, and on, and on, and on...

#Regression Assumptions
Remember that Gauss–Markov theorem I said to, well, remember? This section will get into each to provide an intuitive understanding of them. 

To begin, we should point out that these assumptions are great in theory, but in practice they often either fall short, or in some cases, are not even testable. However by understanding the assumptions, and which are likely to be violated, we can begin to make an assessment of the model's *risk*. 

For basic regression analysis, by which I mean "not time series data that require a couple additional considerations", the following sections provide more intuition behind the assumptions and why they matter to a model user. Most of this information is pulled from chapter 3 of Wooldridge's textbook on introductory econometrics, which i just discovered is also online at: [Wooldridge Online](http://ncbae.yolasite.com/resources/IntroductoryEconometrics_AModernApproach_FourthEdition_Jeffrey_Wooldridge.pdf) to provide further context into the material. 

_________________________________________________________________________
###(1) Linear in Parameters

![Linear in Parameters](https://github.kdc.capitalone.com/github-enterprise-assets/0000/3443/0002/0015/05a28e3c-2d8c-11e6-99be-38abf87a279b.png)

The model is a linear function of independent variables. This does not mean the independent variables are linear, they can have as many curves as you like - this means the coefficients/Betas of the model are linear, not squared, not cubed, not raised to the power of another coefficient. 

###(2) Sample Data is Randomly Drawn
This means each observation is randomly drawn, and that no observation, or its resulting attributes, are influenced by the past or future draws from the population. 

###(3) No Perfect Collinearity

No independent variables are constant (i.e. the same value for all observations). This really is as simple as it sounds. 

###(4) Zero Conditional Mean of Error Term 

![Zero Conditional Mean of Error Term](https://github.kdc.capitalone.com/github-enterprise-assets/0000/3443/0002/0016/36e5c81a-2d8c-11e6-9260-e031b1be86fa.png)

The Error must have an expected value of 0 for all values of explanatory variables. This implies all independent variables needed to predict an outcome variable, Y, are included in the model. In addition, all independent variables are *exogenous* as they are not influenced by any other part of the model. If they were otherwise they would be called *endogenous*.

To omit an independent variable that belongs in the model, that is also correlated with any other independent variable, means the omitted variable is not being controlled for. The error term that contains the omitted variable would therefore be conditional on the independent variables, violating this condition. 

Trying to determine whether this condition holds is one of the most challenging tasks in both model development and validation, with the final answer never known with certainty.

###(5) Errors are homoscedastic

This intuitively means the model's inaccuracy will be approximately the same regardless of what your independent variable's value is, and therefore the model error has the same variance for all values of the independent/explanatory variables. To provide intuition into this lets say that we want to predict a person's salary from their years of education. If the range of salary is between 10,000 per year and 20,000 per year when years of education are around 12, but 15,000 per year to 100,000 per year when education is through grad school, it will be very hard to draw a line through the relationship to represent all combinations of education and salary. I could, but at education of 10 years my model errors might only be between 3,000-4,000 on average,  while at 16 years of education my model could be missing by 70,000!



![Example of Non-homoscedastic errors](https://github.kdc.capitalone.com/github-enterprise-assets/0000/3443/0002/0014/997670ea-2d89-11e6-86b0-83ca302a8230.png)

**No Good!**


## Why These Matter

####When assumptions (1) - (4) hold, you have **unbiased** estimates for the Betas

####When assumptions (1) - (5) hold, you also have **unbiased** estimates of the standard errors of the Betas. Meaning tests of statistical significance can be trusted.
 
