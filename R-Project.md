Sencer Akdas

- Firstly, we install the libraries that we will need and read the excel
  files which we will take data

``` r
library(readr)
library(ggplot2)
library(dplyr)
library(readxl)
```

``` r
 toefl <- read_csv("C:/Users/sence/OneDrive/Desktop/neyco/toefl.csv")
 sprint <- read_csv("C:/Users/sence/OneDrive/Desktop/neyco/sprint.csv")
 score <- read_csv("C:/Users/sence/OneDrive/Desktop/neyco/score.csv")
 ttestdata <- read_csv("C:/Users/sence/OneDrive/Desktop/neyco/ttestdata.csv")
```

# 1) Single Population Hypothesis Test (use toefl dataset)

- We will test normality of the variable and check if the population
  mean toefl score before taking the course is less than 75

- We are using the Shapiro-Wilk test to check if the “Before” variable
  follows a normal distribution.If the p-value is greater than 0.05, we
  accept the assumption of normality.

``` r
shapiro.test(toefl$Before)
```

    ## 
    ##  Shapiro-Wilk normality test
    ## 
    ## data:  toefl$Before
    ## W = 0.96113, p-value = 0.4374

- The p-value of 0.4374 indicates that the “Before” variable is normally
  distributed.

<br><br>

- After seeing “Before” variable is normally distributed,we will use
  t-test to see if the population mean TOEFL score before the course is
  less than 75.

- The null hypothesis assumes the population mean is 75, while the
  alternative hypothesis suggests it is less than 75.

``` r
 t.test(toefl$Before, mu = 75, alternative = "less")
```

    ## 
    ##  One Sample t-test
    ## 
    ## data:  toefl$Before
    ## t = -3.3469, df = 24, p-value = 0.001343
    ## alternative hypothesis: true mean is less than 75
    ## 95 percent confidence interval:
    ##      -Inf 72.25971
    ## sample estimates:
    ## mean of x 
    ##    69.394

- The result shows a p-value of 0.001343, which is less than 0.05,
  meaning we reject the null hypothesis and conclude that the population
  mean is less than 75.

# 2)Dependent Sample t-test (use toefl dataset)

- Generating box-plot to observe the general tendency

``` r
boxplot(toefl$Before, toefl$After,
        names = c("Before", "After"),
        main = "TOEFL Scores Before and After the Course",
        ylab = "Scores",
        col = c("yellow", "red"))
```

![](R-Project_files/figure-gfm/unnamed-chunk-5-1.png)<!-- -->

- Calculating the difference between after and before scores and showing
  a few of them

``` r
toefl$diff <- toefl$After - toefl$Before
head(toefl$diff)
```

    ## [1] 13.91  3.82  3.40 12.60 11.49 11.26

- Using Shapiro-Wilk test to check normality of the differences.If
  p-value \> 0.05,the differences are normally distributed and it’s
  valid to use a paired t-test.

``` r
shapiro.test(toefl$diff)
```

    ## 
    ##  Shapiro-Wilk normality test
    ## 
    ## data:  toefl$diff
    ## W = 0.94409, p-value = 0.1839

- In this part, we use a paired t-test to test whether student’s TOEFL
  scores changed before and after the course. This is because the scores
  of the same students at two different times (before/after) are
  compared; that is, the data are paired and dependent.

- The null hypothesis assumes the average TOEFL score after the course
  is the same or lower than before the course,while the alternative
  hypothesis assumes the mean TOEFL score after the course was
  significantly higher than before the course.

``` r
t.test(toefl$After, toefl$Before, 
       paired = TRUE, 
       alternative = "greater")
```

    ## 
    ##  Paired t-test
    ## 
    ## data:  toefl$After and toefl$Before
    ## t = 11.763, df = 24, p-value = 9.433e-12
    ## alternative hypothesis: true mean difference is greater than 0
    ## 95 percent confidence interval:
    ##  9.199451      Inf
    ## sample estimates:
    ## mean difference 
    ##         10.7652

- Since the p-value is very small (p \< 0.05), the null hypothesis is
  rejected. This result indicates that there was a statistically
  significant increase in students’ TOEFL scores after the course.

# 3) Independent Sample t-test (use sprint dataset)

- Creating a boxplot to compare sprint times between Control and
  Treatment groups

``` r
boxplot(sprint$Control, sprint$Treatment,
        names = c("Control", "Treatment"),
        main = "Sprint Time by Group",
        ylab = "Time (seconds)",
        col = c("lightpink", "lightblue"))
```

![](R-Project_files/figure-gfm/unnamed-chunk-9-1.png)<!-- -->

- Applying Shapiro-Wilk test to see if data come from a normal
  distribution. Null hypothesis assumes the data are normally
  distributed,while alternative hypothesis assumes the data are not
  normally distributed.

``` r
shapiro_control <- shapiro.test(sprint$Control)


shapiro_treatment <- shapiro.test(sprint$Treatment)

shapiro_control
```

    ## 
    ##  Shapiro-Wilk normality test
    ## 
    ## data:  sprint$Control
    ## W = 0.96246, p-value = 0.3574

``` r
shapiro_treatment
```

    ## 
    ##  Shapiro-Wilk normality test
    ## 
    ## data:  sprint$Treatment
    ## W = 0.94916, p-value = 0.1605

``` r
#Both p values are greateer than 0.05,so data is normally distributed
```

- Performing F-test to compare variances of the two groups.Null
  hypothesis asssumes that variances are equal,while Alternative
  hypothesis assumes that variances are not equal.If p-value is greater
  than 0.05, we can assume equal variances and use the standard
  t-test.Otherwise, Welch’s t-test (which does not assume equal
  variances) is preferred.

``` r
var_test <- var.test(sprint$Control, sprint$Treatment)
var_test
```

    ## 
    ##  F test to compare two variances
    ## 
    ## data:  sprint$Control and sprint$Treatment
    ## F = 1.1927, num df = 29, denom df = 29, p-value = 0.6383
    ## alternative hypothesis: true ratio of variances is not equal to 1
    ## 95 percent confidence interval:
    ##  0.5676889 2.5058830
    ## sample estimates:
    ## ratio of variances 
    ##           1.192712

``` r
#It can be seen that p-value is greater than 0.05,so we can use standard t-test.
```

- We are applying standard independent sample t-test.Null hypothesis
  assumes there is no difference in the average 100m sprint time between
  the groups,while Alternative hypothesis assumes there is a difference
  in the average 100m sprint time between the two groups.

``` r
t.test(sprint$Control, sprint$Treatment, var.equal = TRUE)
```

    ## 
    ##  Two Sample t-test
    ## 
    ## data:  sprint$Control and sprint$Treatment
    ## t = 4.2167, df = 58, p-value = 8.797e-05
    ## alternative hypothesis: true difference in means is not equal to 0
    ## 95 percent confidence interval:
    ##  0.2717467 0.7629199
    ## sample estimates:
    ## mean of x mean of y 
    ##  13.00700  12.48967

- We conducted an independent sample t-test to evaluate whether drinking
  an energy drink had a significant effect on 100m sprint times.The
  p-value is 8.797e-05, which is far below the significance level of
  0.05.Thus, we reject the null hypothesis and conclude that drinking an
  energy drink significantly reduces sprint times on average.

# 4)OLS (use score dataset)

- In this part, we will test whether factors such as student’s
  attendance (Attend), the number of classes they take (Nclass) and how
  long they study for exams (HoursStudy) have a significant effect on
  GPA (grade point average), which represents overall achievement.

- We are drawing scatter plot

``` r
plot(score$Attend, score$GPA, 
     main = "Attend vs GPA", 
     xlab = "Attend", ylab = "GPA",
     col = "blue", pch = 19)
```

![](R-Project_files/figure-gfm/unnamed-chunk-13-1.png)<!-- -->

``` r
plot(score$Nclass, score$GPA, 
     main = "Nclass vs GPA", 
     xlab = "Nclass", ylab = "GPA",
     col = "green", pch = 19)
```

![](R-Project_files/figure-gfm/unnamed-chunk-13-2.png)<!-- -->

``` r
plot(score$HoursStudy, score$GPA, 
     main = "HoursStudy vs GPA", 
     xlab = "HoursStudy", ylab = "GPA",
     col = "orange", pch = 19)
```

![](R-Project_files/figure-gfm/unnamed-chunk-13-3.png)<!-- -->

- We are building multiple reggression model.This regression model
  analyzes how much GPA is explained by Attend, Nclass and
  HoursStudy.Summary() output provides information about the
  coefficients of each variable, the p-value and the overall fit of the
  model.

``` r
model_multi <- lm(GPA ~ Attend + Nclass + HoursStudy, data = score)
summary(model_multi)
```

    ## 
    ## Call:
    ## lm(formula = GPA ~ Attend + Nclass + HoursStudy, data = score)
    ## 
    ## Residuals:
    ##      Min       1Q   Median       3Q      Max 
    ## -0.86238 -0.18748  0.01331  0.16575  0.66256 
    ## 
    ## Coefficients:
    ##             Estimate Std. Error t value Pr(>|t|)    
    ## (Intercept)  3.19313    0.21335  14.967   <2e-16 ***
    ## Attend       0.02398    0.01442   1.663   0.0997 .  
    ## Nclass      -0.03409    0.02183  -1.561   0.1218    
    ## HoursStudy  -0.02773    0.01068  -2.598   0.0109 *  
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Residual standard error: 0.2999 on 96 degrees of freedom
    ##   (1 observation deleted due to missingness)
    ## Multiple R-squared:  0.1085, Adjusted R-squared:  0.08068 
    ## F-statistic: 3.896 on 3 and 96 DF,  p-value: 0.01127

**Results in terms of Overall Model Fit**

- R-squared(0.1085):This value indicates that the model explains only
  about 10.85% of the total variability in GPA.In other words, the
  variables Attend, Nclass and HoursStudy together explain only a small
  fraction of the effects on GPA.This indicates that the explanatory
  power of the model is weak.

- Adjusted R-squared(0.08068):This value penalizes the explanatory power
  of each new variable added to the model. The contribution of the 3
  independent variables we consider is limited; explanatory power has
  not increased.

- F-statistic(3.896), p-value(0.01127):The null hypothesis states that
  all regression coefficients are zero (the model is not significant).
  Since the p-value is less than 0.05, the null hypothesis is rejected.
  In other words, at least one independent variable has an effect on
  GPA.

**Coefficents**

- Intercept(3.19313):When all other independent variables are zero, the
  student’s expected GPA is 3.193. Such interpretations are usually
  theoretical, as it is rare for a student to never go to class, never
  take a class and never study.

- Attend(0.02398):When a student attends one more week of classes (out
  of a total of 14 weeks), an average increase of 0.024 points in GPA is
  expected, indicating a positive effect of class attendance, but this
  effect is quite small.

- Nclass(-0.03409):As the number of courses taken increases, the GPA
  decreases by an average of 0.03409 points, which may indicate that
  taking too many courses has a negative effect on GPA. Perhaps students
  may have problems focusing when they enroll in a large number of
  courses.

- HoursStudy(-0.02773):Working one hour more decreases GPA by an average
  of 0.028 points, which is quite an inverse and remarkable result.
  Normally, working is expected to increase GPA.

**P-values**

- Attend(0.0997):It can be considered effective at a 10% significance
  level. Not strong evidence, but not negligible.

- Nclass(0.1218): The effect is not statistically significant.

- HoursStudy(0.0109):The effect is significant; there is an impact on
  GPA. However, the direction is negative

**Findings and Implications**

The overall significance of the model is present (p = 0.01127), but its
explanatory power is low (R?? ??? 0.11).That is, although the variables
in the model are partially effective in explaining GPA, other important
factors are missing.Only the HoursStudy variable is significant, but
contrary to expectations, it shows a negative effect.The Attend variable
is borderline significant, while Nclass is insignificant.

These findings may indicate the following:

- Stronger factors affecting students’ course success are not included
  in the model.

- Inefficient use of study hours may lead to lower achievement.

- Taking too many courses may strain the student and cause a decrease in
  GPA.

``` r
mean_attend <- mean(score$Attend, na.rm = TRUE)
mean_nclass <- mean(score$Nclass, na.rm = TRUE)
mean_hours <- mean(score$HoursStudy, na.rm = TRUE)


predicted_GPA <- model_multi$coefficients["(Intercept)"] +
  model_multi$coefficients["Attend"] * mean_attend +
  model_multi$coefficients["Nclass"] * mean_nclass +
  model_multi$coefficients["HoursStudy"] * mean_hours

predicted_GPA
```

    ## (Intercept) 
    ##      3.0097

- 3.0097 is the predicted GPA of Ali when his values for all independent
  variables are average value.

# 5) OLS With One of AER Dataset

- In this section, the effects of the variables representing the level
  of education (school), investment rate (invest), and population growth
  rate (popgrowth) on the economic growth rate (growrate) will be
  analyzed.

-Loading library and data that we will use

``` r
library(AER)
data("GrowthDJ")
```

- Drawing scatter plots

``` r
plot(GrowthDJ$school, GrowthDJ$growrate,
     main = "School vs Growrate",
     xlab = "Average Years of Schooling", ylab = "Growth Rate",
     col = "brown", pch = 19)
```

![](R-Project_files/figure-gfm/unnamed-chunk-17-1.png)<!-- -->

``` r
plot(GrowthDJ$invest, GrowthDJ$growrate,
     main = "Investment vs Growrate",
     xlab = "Investment Rate", ylab = "Growth Rate",
     col = "lightgreen", pch = 19)
```

![](R-Project_files/figure-gfm/unnamed-chunk-17-2.png)<!-- -->

``` r
plot(GrowthDJ$popgrowth, GrowthDJ$growrate,
     main = "Population Growth vs Growrate",
     xlab = "Population Growth", ylab = "Growth Rate",
     col = "orange", pch = 19)
```

![](R-Project_files/figure-gfm/unnamed-chunk-17-3.png)<!-- -->

- We are building multiple reggression model.This regression model
  analyzes how much the economic growth rate (growrate) is explained by
  investment rate (invest), level of education (school) and population
  growth rate (popgrowth).Summary() output provides information about
  the coefficients of each variable, the p-value and the overall fit of
  the model.

``` r
growrate <- GrowthDJ$gdpgrowth

model_growth <- lm(growrate ~ school + invest + popgrowth, data = GrowthDJ)
summary(model_growth)
```

    ## 
    ## Call:
    ## lm(formula = growrate ~ school + invest + popgrowth, data = GrowthDJ)
    ## 
    ## Residuals:
    ##     Min      1Q  Median      3Q     Max 
    ## -4.1467 -0.8027 -0.0249  0.9952  3.9780 
    ## 
    ## Coefficients:
    ##              Estimate Std. Error t value Pr(>|t|)    
    ## (Intercept)  0.127603   0.640878   0.199    0.843    
    ## school      -0.009635   0.057840  -0.167    0.868    
    ## invest       0.127980   0.026589   4.813 5.27e-06 ***
    ## popgrowth    0.772321   0.166809   4.630 1.10e-05 ***
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Residual standard error: 1.602 on 100 degrees of freedom
    ##   (17 observations deleted due to missingness)
    ## Multiple R-squared:  0.2946, Adjusted R-squared:  0.2735 
    ## F-statistic: 13.92 on 3 and 100 DF,  p-value: 1.177e-07

**Results in terms of Overall Model Fit**

- R-squared(0.2946): This value indicates that the independent variables
  (school, invest, popgrowth) explain about 29.46% of the dependent
  variable growrate (GDP growth rate) in the model.

- Adjusted R-squared: (0.2735): This indicates that the explanatory rate
  is 27.35% considering the complexity of the model. Although it is not
  very high, being above 25% in econometric analysis indicates that the
  model has some explanatory power.

- F-statistic(13.92), p-value(1.177e-07): This indicates that the model
  is generally significant. Since the p-value is much smaller than 0.05,
  we can conclude that at least one of the independent variables has a
  significant impact on the growth rate.

**Coefficents**

- Intercept (0.1276): Expected growth rate when all independent
  variables are 0. However, the interpretation of this constant
  coefficient is not very economically meaningful, because a situation
  of 0 school years, 0 investment, 0 population growth is not realistic.

- school (-0.0096): A 1 unit increase in the schooling rate is
  associated with a 0.0096 unit decrease in the growth rate. However,
  this coefficient is both very small and not statistically significant.

- invest (0.1280): A 1 unit increase in the investment rate is
  associated with a 0.128 unit increase in the growth rate. This
  coefficient is positive and statistically significant (p = 5.27e-06).
  That is, investment has a positive and strong effect on economic
  growth.

- popgrowth (0.7723): A 1 unit increase in the population growth rate is
  associated with a 0.77 unit increase in the growth rate. This is a
  positive and significant effect (p = 1.10e-05). In other words,
  population growth is also a factor that positively affects growth.

**P-values**

- school(0.868): Not significant. Schooling rate does not have a
  statistically significant effect on growth.

- invest(5.27e-06): It is very meaningful. Investments positively affect
  growth.

- popgrowth(1.10e-05): It is also very meaningful. Population growth is
  positively associated with growth.

**Findings and Implications**

- Investment (invest) and population growth (popgrowth) have a positive
  and significant effect on economic growth (growrate). Schooling has a
  negative coefficient, but its effect is not statistically
  significant.The overall explanatory power of the model is moderate
  (R?? ??? 29%).The model is generally significant because the F-test
  result has a very low p-value.These results suggest that investment
  and population growth may be important determinants of growth in
  developing countries. Education did not have the expected effect in
  this model, but this may change when controlling for other variables.

``` r
mean_school <- mean(GrowthDJ$school, na.rm = TRUE)
mean_invest <- mean(GrowthDJ$invest, na.rm = TRUE)
mean_popgrowth <- mean(GrowthDJ$popgrowth, na.rm = TRUE)

predicted_growrate <- model_growth$coefficients["(Intercept)"] +
  model_growth$coefficients["school"] * mean_school +
  model_growth$coefficients["invest"] * mean_invest +
  model_growth$coefficients["popgrowth"] * mean_popgrowth

predicted_growrate
```

    ## (Intercept) 
    ##    4.158556

- This result shows that a country with an average length of schooling,
  average investment rate and average population growth rate is expected
  to have an economic growth rate of approximately 4.16%.
