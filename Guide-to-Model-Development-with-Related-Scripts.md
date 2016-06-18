##Intro
This page provides an introduction to the different types of tests that are performed for different classes of models. 

Flowcharts guide the reader through general best practice approaches to validating different classes of models. 

In addition, methods and/or scripts for running the tests using either SAS, Python, and/or R are provided. 


##Standard Set of Tests by Model Class
![Standard Tests by Class](https://github.kdc.capitalone.com/github-enterprise-assets/0000/3443/0002/0143/a1672d94-2f19-11e6-8fc9-836e38379d11.png)



##Time Series Testing Flow Chart

The below flow chart illustrates the stages of validation for a time series model. Anywhere along the validation process that a ***NO*** is encountered, a Validator should expect to see the remediation steps under the ***NO*** umbrella taken by the developer to avoid notable **Model Risk**.

![Time Series Validation Process Flow](https://github.kdc.capitalone.com/github-enterprise-assets/0000/3443/0002/0177/c20b9bd6-2f30-11e6-9603-1f4a45226445.png)

##Code for Running Time Series Tests
####SAS Syntax for Tests
 ```sas
/* Stationarity  of Given Variable*/ 									
proc autoreg data=ModelBuild_Data;									
   model Y = / STATIONARITY=(PHILLIPS);									
run;		

/* Co-integration Test (if applicable)*/
proc autoreg data=ModelBuild_Data all plots(unpack);									
   model Y = X1	X2 X3 /  STATIONARITY=(PHILLIPS);							
run;
								
/* Specification/Form test (Ramsey's RESET) and actual-predicted plot   */ 									
proc autoreg data=ModelBuild_Data all plots(unpack);									
   model Y = X1	X2 X3 / RESET;							
run;	

/* DW serial correlation test  */ 									
proc autoreg data=ModelBuild_Data;									
   model Y = X1	X2 X3 / dw=2 dwprob;							
run;	
							
/*  Test Normality  with Shapiro-Wilkes test using Residuals from reg*/	
proc reg data=ModelBuild_Data;									
   model Y = X1	X2 X3;							
   output out=Residuals_Data p=pred r=resid;									
run;									
quit;		
									
  proc univariate data=Residuals_Data normal;									
    var resid;									
    qqplot resid / normal(mu=est sigma=est);									
  run;		

/* Fit, Residual Analysis for Normality and Heteroscedasticity */									
proc reg data=ModelBuild_Data plots=diagnostics ;									
   model Y = X1	X2 X3;																
run;									
quit;	

/* PRESS (Out-of-sample Statistic) to compare to SSE (if a good model then they should be close)*/									
proc reg data=ModelBuild_Data outest=PRESS_Data;									
   model Y = X1	X2 X3 / PRESS SSE;																
run;									
quit;	

/* Adjust coefficient's standard errors for Normality and Homoscedasticity failures, so P-values can again be used for testing statistical significance */									
proc reg data=ModelBuild_Data;									
   model Y = X1	X2 X3 / acov;																
run;									
quit;								
 ```

####Python Syntax for Tests
 ```python

"""
General Details:
1) y is the 1 dimensional dependent variable vector and X is the kXn matrix of k independent variables
2) The tests are not in the exact order that would be appropriate for every validation, and therefore the specific 
    tests should be chosen carefully

3) The following Useful Links provide more details, and Examples, for the below tests
   http://statsmodels.sourceforge.net/devel/examples/
   http://statsmodels.sourceforge.net/devel/diagnostic.html
   http://statsmodels.sourceforge.net/devel/examples/notebooks/generated/regression_diagnostics.html
   http://statsmodels.sourceforge.net/devel/generated/statsmodels.tsa.stattools.adfuller.html

The Below Imports are good defaults to have:
"""
from __future__ import print_function
import numpy as np
import pandas as pd
import statsmodels.api as sm
import statsmodels.formula.api as smf
import statsmodels.stats.api as sms
import matplotlib.pyplot as plt
from statsmodels.sandbox.regression.predstd import wls_prediction_std
from statsmodels.tools import tools as tl
from statsmodels.stats.diagnostic import acorr_breush_godfrey
import matplotlib.pyplot as plt


"""
Fit Statistics + Coefficients significance + test of DW Serial Correlation + test of Normality

Jarque-Bera test Null is Normal Distribution of Residuals
   1% critical value is 9.21 - over this value implies non-normal distribution of residuals
   5% critical value is 5.99 
   10% critical value is 4.61
"""

model = sm.OLS(y,X)
results = model.fit()
print(results.summary())

"""
Stationarity Tests 
adfuller defaults:
1) nlags chosen by AIC unless user specifies different (autolag='AIC'); 
2) form is only a constant term unless user specifies a constant with trend (regression='ct') 
or no constant, no trend (regression='nc')

Co-integration link for insights: http://www.bauer.uh.edu/rsusmel/phd/ec2-7.pdf 
Typically recommend running an ADF test on Residuals and using critical values 
   from Phillip-Ouliaris which adjusts critical values for number of indep variables.
   Page 190 using Tau from ADF: http://finpko.faculty.ku.edu/myssi/FIN938/Phillips%20%26%20Ouliaris_Asymp%20Props%20of%20Resid%20Based%20Tests%20for%20Coint_Econometrica_1990.pdf
"""
# Single variable Unit Root Test
name = ['adf tau', 'p-value', 'nlags', 'nobs', 'Crit Val', 'MIC']
test = sm.tsa.adfuller(y)
St_test = pd.DataFrame(list(zip(name,test)))

# Co-integration test

residual = pd.DataFrame(results.resid, columns=['resid'])
name = ['adf tau', 'p-value', 'nlags', 'nobs', 'Crit Val', 'MIC']
test = sm.tsa.adfuller(residual['resid'])
Coint_test = pd.DataFrame(list(zip(name,test)))


"""
Breusch Pagan Homoscedasticity test, tests null of Homoscedasticity
"""
name = ['Lagrange multiplier statistic', 'p-value',
        'f-value', 'f p-value']
test = sms.het_breushpagan(results.resid, results.model.exog)
Het_test = pd.DataFrame(list(zip(name,test)))
print(Het_test)

"""
Calculate Heteroscedasticity Robust P-Values if model fails above test
"""
Hetero_Rob = results.get_robustcov_results(cov_type='HC1')
print(Hetero_Rob.summary())

"""
Linearity Test: The Null hypothesis is that the regression is correctly modeled as linear.
Can use either Harvey-Collier test or Rainbow test
   ---Rainbow test sometimes works when Harvey-Collins test gives linear algebra errors
"""
# Harvey Collier
name = ['t value', 'p value']
test = sms.linear_harvey_collier(results)
lin_test = pd.DataFrame(list(zip(name,test)))
print(lin_test)


#Rainbow test
name = ['t value', 'p value']
test = sms.linear_rainbow(results)
lin_test = pd.DataFrame(list(zip(name,test)))
print(lin_test)

"""
Breush - Godfrey serial Correlation test for lagged DV
tests null of non-correlated errors up to number of lags equal to 'nlags' 
"""
name = ['t value', 'p value', 'F test', 'p value']
test = acorr_breush_godfrey(results, nlags=1)
acorr_test = pd.DataFrame(list(zip(name,test)))
print(acorr_test)

"""
Plot Scripts 
   -note, linspace() creates a set of x values for plotting purposes with 
      the parameters:(start value,finish value,# observ) where "# observ" should be
	  # of observations 'n' in the model
"""

# Actual Vs Predicted

x1 = np.linspace(1,50,50)
fig, ax = plt.subplots()
ax.plot(x1, y, 'o', label="Data Points")
ax.plot(x1, y, 'b-', label="Actual")
ax.plot(x1, yhat, 'r', label="OLS Pred")
ax.legend(loc="best")

#Miscellaneous Plots
plt.plot(x, y, 'bo') # blue scatter of 'o's for x vs y 
plt.plot(x, y, 'ro') # red scatter
plt.plot(x, y, 'b-') # blue line
plt.hist(x, bins=10, color='g' ) # green Histogram of variable 'x' with 10 bins
 ```