Have always wanted to collect a reference guide for interpreting the 4 regression plots provided in R when you do `plot(lm(...))` - here it is!

## Definitions & Notation

- Fitted, $\hat{y_{i}}$
- Residuals, $e_{i}$ = $observed_{i} - fitted_{i}$ = $y_{i} - \hat{y_{i}}$
- Standardized Residuals, $r_{i}$: residual divided by estimate of its standard deviation<br>
$r_{i} = \frac{e_{i}}{\sqrt{MSE * (1 - h_{ii})}}$
- Leverage, $h_{ii}$: "leverage of ith data point" - amount coefficients would change if observation removed. Not fully defining here; can be accessed in a fitted model in R via function `hatvalues`.  For more info see [[1]](#1)

## Residuals vs. Fitted

### Using the Plot

- **X Axis**: Fitted Values, $\hat{y_{i}}$
- **Y Axis**: Residuals, $e_{i}$
- **What it Shows / How to Use**:
  - Shows whether linearity holds (i.e. mean of residual ~ 0 over whole x axis) --> visually, red line is near dashed line
  - Shows whether homoskedasticity holds (spread of residuals should be approximately the same over whole x axis)
  - Shows if there are outliers (labeled as numbered points)

### Examples

Example 1: Visual Pass vs. Fail (source: [[2]](#2))

![](https://github.com/bbrewington/data-tools/blob/main/wiki-assets/uva_library_reg_plot_residuals_vs_fitted.jpeg)

Example 2: Seemingly quadratic pattern w/ some pretty extreme outliers (source: [[3]](#3))

![](https://github.com/bbrewington/data-tools/blob/main/wiki-assets/boosted_ml_boston_residuals_fitted.png)

```R
library(mlbench)
data(BostonHousing)
plot(lm(medv ~ crim + rm + tax + lstat, data = BostonHousing))
```

---

## Q-Q Plot

### Using the Plot

- **X Axis**: Theoretical Quantiles - quantiles calculated for normal distribution (assuming normal here...can do Q-Q Plot for other distributions)
- **Y Axis**: Standardized Residuals - sample data, sorted in ascending order, and then quantiles calculated within the sample
- **What it Shows / How to Use**:
  - **Reference Line** - Y = X; this is what we compare the scatterplot against.  Plot follows diagonal if Y Axis & X Axis quantiles are from same distribution

### Examples

Likely Normal (Pass) vs. Likely Non-Normal (Fail) (source: [[2]](#2))

![](https://github.com/bbrewington/data-tools/blob/main/wiki-assets/uva_library_reg_plot_normal_qq.jpeg)

---

## Scale-Location Plot

### Using the Plot

- **X Axis**: Fitted Values, $\hat{y_{i}}$
- **Y Axis**: Square Root of Standardized Residuals, $\sqrt{r_{i}}$
- **What it Shows / How to Use**:
  - Verify red line is ~ horizontal (shows homoskedasticity, use above hypothesis test if needed)
  - Verify no clear pattern among residuals - should be randomly scattered around red line with equal variability at all fitted values

### Examples

Example 1: Visual Pass vs. Fail (source: [[2]](#2))

![](https://github.com/bbrewington/data-tools/blob/main/wiki-assets/uva_library_reg_plot_scale_location.jpeg)

Example 2: Boston dataset from above (source: [[4]](#4))

![](https://github.com/bbrewington/data-tools/blob/main/wiki-assets/boosted_ml_boston_scale_location.png)

Taking the Boston Housing data from Example 2 and formally test homoskedasticity, via a Breusch Pagan Test

(Here the null hypothesis is homoskedasticity, and with p ~ 0 we reject it)

```R
model<-lm(medv ~ crim + rm + tax + lstat, data = BostonHousing)
bptest(model)

    studentized Breusch-Pagan test

data:  model
BP = 30.934, df = 4, p-value = 3.158e-06
```

---

## Residuals vs. Leverage Plot

### Using the Plot

- **X Axis**: Leverage, $h_{ii}$
- **Y Axis**: Standardized Residuals, $r_{i}$
- **What it Shows / How to Use**
  - Lets us identify influential observations in the regression model
  - If any point falls outside of Cook's distance (red dashed lines, typically labeled 0.5, 1.0, ...), then consider that an influential observation and investigate it further

### Examples

Visual Pass vs. Fail (source: [[2]](#2))

![](https://github.com/bbrewington/data-tools/blob/main/wiki-assets/uva_library_reg_plot_residuals_vs_leverage.jpeg)

---

## References

<a id="1">[1]</a>
Penn State STAT 462: Applied Regression Analysis, "9.2 - Using Leverages to Help Identify Extreme X Values", https://online.stat.psu.edu/stat462/node/171/, accessed 2022-09-18

<a id="2">[2]</a>
University of Virginia Library Website, "Understanding Diagnostic Plots for Linear Regression Analysis", https://data.library.virginia.edu/diagnostic-plots/, accessed 2022-09-18

<a id="3">[3]</a>
Moreno, Alexander; Boosted ML: Articles on Statistics and Machine Learning for Healthcare, "Linear Regression Plots: Fitted vs Residuals", https://boostedml.com/2019/03/linear-regression-plots-fitted-vs-residuals.html, accessed 2022-09-18

<a id="4">[4]</a>
Moreno, Alexander; Boosted ML: Articles on Statistics and Machine Learning for Healthcare, "The Scale Location Plot: Interpretation in R", https://boostedml.com/2019/03/linear-regression-plots-scale-location-plot.html, accessed 2022-09-18
