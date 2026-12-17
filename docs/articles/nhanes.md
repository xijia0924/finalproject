# BMI and Elevated Blood Pressure in NHANES

## Introduction

High blood pressure is an important public health concern. Previous
research using NHANES data has examined the association between BMI and
hypertension ([Zhang et al. 2024](#ref-Zhang2024)).

This analysis examines whether BMI is associated with elevated blood
pressure among adults aged 20 years and older, after accounting for age
and sex.

## Data Source

The data come from the National Health and Nutrition Examination Survey
(NHANES), conducted by the National Center for Health Statistics at the
CDC. I use the NHANES dataset from the R package of the same name, which
contains 10,000 records and 77 variables from the 2009 to 2012 survey
cycles.

The original survey targets the civilian noninstitutionalized U.S.
population. The dataset was resampled to account for oversampling in the
original survey and is intended for educational use. Some participant
IDs occur more than once because of resampling, so the analysis
describes records rather than unique participants.

The original survey data and documentation are available from the [CDC
NHANES website](https://www.cdc.gov/nchs/nhanes/).

## Data Preparation

Code

``` r

library(NHANES)
library(dplyr)
library(ggplot2)

data(NHANES)

adults <- NHANES |>
  filter(Age >= 20)


colSums(is.na(adults[, c("Age", "Sex", "BMI",
                        "BPSysAve", "BPDiaAve")]))
```

         Age      Sex      BMI BPSysAve BPDiaAve
           0        0       63      264      264 

Of the 7,235 adult records, 63 have missing BMI values and 264 have
missing values for each blood pressure variable.

Code

``` r

dat <- adults |>
  filter(!is.na(BMI),
         !is.na(BPSysAve),
         !is.na(BPDiaAve))

sum(dat$BPDiaAve == 0)
```

    [1] 23

After excluding 316 records (4.4%) with missing values, 6,919 records
remain.

## Variable Definitions

BMI is the main exposure. BMI categories follow the adult BMI cutoffs
described by the
[CDC](https://www.cdc.gov/bmi/adult-calculator/bmi-categories.html). BMI
categories are constructed directly from continuous BMI values to avoid
missing category labels in BMI_WHO. Elevated blood pressure is defined
as an average systolic blood pressure of at least 140 mmHg or an average
diastolic blood pressure of at least 90 mmHg, using the 140/90 threshold
described by the
[WHO](https://www.who.int/news-room/fact-sheets/detail/hypertension).
Age and sex are included as covariates. Age is also grouped for
descriptive analysis.

Code

``` r

dat <- dat |>
  mutate(
    BMI_group = cut(BMI,
                    breaks = c(0, 18.5, 25, 30, Inf),
                    labels = c("Underweight", "Normal weight",
                               "Overweight", "Obesity"),
                    right = FALSE),
    elevated_bp = ifelse(BPSysAve >= 140 | BPDiaAve >= 90, 1, 0)
  )

dat <- dat |>
  mutate(
    age_group = cut(Age,
                    breaks = c(20, 40, 60, Inf),
                    labels = c("20 to 39", "40 to 59", "60 and older"),
                    right = FALSE)
  )
```

## Descriptive Statistics

Among the 6,919 records, 1,024 (14.8%) meet the definition of elevated
blood pressure.

Code

``` r

dat |>
  summarise(
    n = n(),
    mean_age = mean(Age),
    sd_age = sd(Age),
    mean_BMI = mean(BMI),
    sd_BMI = sd(BMI),
    mean_SBP = mean(BPSysAve),
    mean_DBP = mean(BPDiaAve)
  )
```

         n mean_age   sd_age mean_BMI sd_BMI mean_SBP mean_DBP
    1 6919 47.15653 16.89993 28.78302 6.6713 120.9773 70.17083

Code

``` r

bmi_summary <- dat |>
  group_by(BMI_group) |>
  summarise(
    n = n(),
    mean_age = mean(Age),
    cases = sum(elevated_bp),
    prevalence = mean(elevated_bp) * 100
  )

bmi_summary
```

    # A tibble: 4 × 5
      BMI_group         n mean_age cases prevalence
      <fct>         <int>    <dbl> <dbl>      <dbl>
    1 Underweight     118     41.4     9       7.63
    2 Normal weight  2011     44.8   248      12.3
    3 Overweight     2290     48.8   347      15.2
    4 Obesity        2500     47.9   420      16.8 

Code

``` r

dat |>
  group_by(Sex) |>
  summarise(
    n = n(),
    mean_BMI = mean(BMI),
    cases = sum(elevated_bp),
    prevalence = mean(elevated_bp) * 100
  )
```

    # A tibble: 2 × 5
      Sex        n mean_BMI cases prevalence
      <fct>  <int>    <dbl> <dbl>      <dbl>
    1 female  3499     28.7   485       13.9
    2 male    3420     28.8   539       15.8

Code

``` r

age_summary <- dat |>
  group_by(age_group) |>
  summarise(
    n = n(),
    cases = sum(elevated_bp),
    prevalence = mean(elevated_bp) * 100
  )

age_summary
```

    # A tibble: 3 × 4
      age_group        n cases prevalence
      <fct>        <int> <dbl>      <dbl>
    1 20 to 39      2566   129       5.03
    2 40 to 59      2604   358      13.7
    3 60 and older  1749   537      30.7 

The prevalence of elevated blood pressure increases across BMI
categories, from 7.6% in the underweight group to 16.8% in the obesity
group. It also increases with age, reaching 30.7% among adults aged 60
and older. Mean age differs across BMI categories. Elevated blood
pressure is more common in male records (15.8%) than in female records
(13.9%).

## Exploratory Data Analysis

Code

``` r

ggplot(dat, aes(x = BMI)) +
  geom_histogram(binwidth = 2, fill = "steelblue",
                 color = "white") +
  labs(title = "Distribution of BMI",
       x = "BMI",
       y = "Count") +
  theme_minimal()
```

![](nhanes_files/figure-html/unnamed-chunk-8-1.png)

Code

``` r

ggplot(bmi_summary, aes(x = BMI_group, y = prevalence)) +
  geom_col(fill = "steelblue") +
  labs(title = "Elevated Blood Pressure by BMI Category",
       x = "BMI category",
       y = "Prevalence (%)") +
  theme_minimal()
```

![](nhanes_files/figure-html/unnamed-chunk-9-1.png)

Code

``` r

ggplot(age_summary, aes(x = age_group, y = prevalence)) +
  geom_col(fill = "steelblue") +
  labs(title = "Elevated Blood Pressure by Age Group",
       x = "Age group",
       y = "Prevalence (%)") +
  theme_minimal()
```

![](nhanes_files/figure-html/unnamed-chunk-10-1.png)

Code

``` r

ggplot(dat, aes(x = BMI_group, y = BPSysAve)) +
  geom_boxplot(fill = "lightblue") +
  labs(title = "Systolic Blood Pressure by BMI Category",
       x = "BMI category",
       y = "Systolic blood pressure (mmHg)") +
  theme_minimal()
```

![](nhanes_files/figure-html/unnamed-chunk-11-1.png)

BMI has a right skewed distribution. Median systolic blood pressure
increases across BMI categories, although the distributions overlap.

The relationship between BMI and systolic blood pressure is also
examined using correlation and hexagonal bins. The panels show the
distribution separately by sex.

Code

``` r

cor(cbind(dat$BMI, dat$BPSysAve), use = "complete.obs")
```

              [,1]      [,2]
    [1,] 1.0000000 0.1265716
    [2,] 0.1265716 1.0000000

Code

``` r

ggplot(dat, aes(x = BMI, y = BPSysAve)) +
  geom_hex() +
  facet_wrap(Sex ~ ., ncol = 2) +
  labs(title = "BMI and Systolic Blood Pressure by Sex",
       x = "BMI", y = "Systolic blood pressure (mmHg)") +
  theme_minimal()
```

![](nhanes_files/figure-html/unnamed-chunk-12-1.png)

The correlation between BMI and systolic blood pressure is 0.127,
indicating a weak positive linear relationship. In both panels, most
records are concentrated between BMI values of 20 and 40. Systolic blood
pressure varies considerably at similar BMI values. The male panel shows
a slightly higher concentration of systolic blood pressure values than
the female panel.

## Logistic Regression

Before fitting the models, the observed proportion of elevated blood
pressure is summarized in ten year age groups. Age is top coded at 80 in
this dataset, so the last group contains only records coded as 80 and
its plotted midpoint is set to 80. The logit transformation helps assess
whether the relationship with age is approximately linear on the log
odds scale. Age groups with proportions of zero or one are excluded from
the logit plot because their logits are not finite.

Code

``` r

age_bins <- cut(dat$Age, breaks = c(20, 30, 40, 50, 60, 70, 80, 90),
                right = FALSE)
ps <- sapply(split(dat$elevated_bp, age_bins), mean)
mpts <- c(seq(25, 75, 10), 80)
logit <- function(x) log(x / (1 - x))

plot(ps ~ mpts, main = "Observed prevalence", xlab = "Age group midpoint",
     ylab = "Proportion")
```

![](nhanes_files/figure-html/unnamed-chunk-13-1.png)

Code

``` r

keep <- ps > 0 & ps < 1
plot(logit(ps[keep]) ~ mpts[keep], main = "Logit prevalence",
     xlab = "Age group midpoint", ylab = "Log odds")
```

![](nhanes_files/figure-html/unnamed-chunk-13-2.png)

The observed prevalence of elevated blood pressure increases with age,
with a steeper increase in older age groups. After the logit
transformation, the relationship becomes approximately linear, although
some departures are observed in the youngest and oldest groups. This
suggests that including age as a continuous variable in the logistic
regression model is reasonable.

Logistic regression is used to examine the association between BMI and
elevated blood pressure before and after adjusting for age and sex.

Code

``` r

model1 <- glm(elevated_bp ~ BMI,
              data = dat, family = binomial)

model2 <- glm(elevated_bp ~ BMI + Age + Sex,
              data = dat, family = binomial)
```

Code

``` r

summary(model1)
```


    Call:
    glm(formula = elevated_bp ~ BMI, family = binomial, data = dat)

    Coefficients:
                 Estimate Std. Error z value Pr(>|z|)
    (Intercept) -2.422630   0.144950  -16.71  < 2e-16 ***
    BMI          0.023062   0.004774    4.83 1.36e-06 ***
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

    (Dispersion parameter for binomial family taken to be 1)

        Null deviance: 5801.2  on 6918  degrees of freedom
    Residual deviance: 5778.7  on 6917  degrees of freedom
    AIC: 5782.7

    Number of Fisher Scoring iterations: 4

Code

``` r

summary(model2)
```


    Call:
    glm(formula = elevated_bp ~ BMI + Age + Sex, family = binomial,
        data = dat)

    Coefficients:
                 Estimate Std. Error z value Pr(>|z|)
    (Intercept) -5.579406   0.221392 -25.201  < 2e-16 ***
    BMI          0.026005   0.005293   4.913 8.96e-07 ***
    Age          0.055660   0.002315  24.047  < 2e-16 ***
    Sexmale      0.292256   0.072221   4.047 5.19e-05 ***
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

    (Dispersion parameter for binomial family taken to be 1)

        Null deviance: 5801.2  on 6918  degrees of freedom
    Residual deviance: 5095.7  on 6915  degrees of freedom
    AIC: 5103.7

    Number of Fisher Scoring iterations: 5

Code

``` r

exp(coef(model1))
```

    (Intercept)         BMI
     0.08868809  1.02332994 

Code

``` r

exp(coef(model2))
```

    (Intercept)         BMI         Age     Sexmale
    0.003774806 1.026346483 1.057237692 1.339445830 

To describe uncertainty, I calculate an approximate 95% confidence
interval for the BMI coefficient on the log odds scale and then
exponentiate the endpoints.

Code

``` r

b <- coef(model2)["BMI"]
se <- summary(model2)$coefficients["BMI", "Std. Error"]
exp(c(b - 1.96 * se, b + 1.96 * se))
```

         BMI      BMI
    1.015754 1.037050 

After adjusting for age and sex, each unit increase in BMI is associated
with 2.6% higher odds of elevated blood pressure (OR = 1.026). Before
adjusting for age and sex, each unit increase in BMI is associated with
2.3% higher odds of elevated blood pressure. After adjustment, the odds
increase by 2.6% (OR = 1.026, 95% CI: 1.016 to 1.037). The confidence
interval does not include 1. Older age and male sex are also associated
with higher odds of elevated blood pressure. Older age and male sex are
also associated with higher odds of elevated blood pressure.

## Sensitivity Analysis

To assess the influence of zero diastolic blood pressure measurements,
the adjusted model is fitted again after excluding these records.

Code

``` r

dat_sensitivity <- dat |>
  filter(BPDiaAve > 0)

nrow(dat_sensitivity)
```

    [1] 6896

Code

``` r

model3 <- glm(elevated_bp ~ BMI + Age + Sex,
              data = dat_sensitivity, family = binomial)

exp(coef(model3))
```

    (Intercept)         BMI         Age     Sexmale
    0.003733837 1.026707898 1.057165025 1.347211960 

Code

``` r

cbind(
  Original = exp(coef(model2)),
  Sensitivity = exp(coef(model3))
)
```

                   Original Sensitivity
    (Intercept) 0.003774806 0.003733837
    BMI         1.026346483 1.026707898
    Age         1.057237692 1.057165025
    Sexmale     1.339445830 1.347211960

After excluding 23 records with zero diastolic blood pressure, the
adjusted odds ratio for BMI changes from 1.0263 to 1.0267. The results
remain similar.

## Discussion and Conclusion

Although the correlation between BMI and systolic blood pressure is
weak, higher BMI is associated with higher odds of elevated blood
pressure before and after adjusting for age and sex. This finding is
consistent with previous research using NHANES data ([Zhang et al.
2024](#ref-Zhang2024)). The sensitivity analysis also shows that
excluding records with zero diastolic blood pressure has little effect
on the results.

Several limitations should be considered. First, the observational
nature of NHANES prevents causal conclusions, and residual confounding
may remain after adjusting for age and sex. Second, excluding records
with missing values may introduce selection bias. Third, the outcome is
based on measured blood pressure rather than a clinical diagnosis of
hypertension. Finally, the resampled NHANES dataset is intended for
educational use. Repeated participant IDs may violate the independence
assumption used for the approximate confidence interval, and the results
should not be interpreted as national estimates.

Future analyses could consider additional factors such as physical
activity and medication use using the original NHANES survey data.

## References

Zhang, Xueliang, Yan Nie, Dan Li, and Chunhua Zhou. 2024. “Association
Between Anthropometric Indices and Hypertension: Identifying Optimal
Cutoff Points for u.s. Adults Across Different Populations.” *Frontiers
in Pharmacology* 15: 1503059.
<https://doi.org/10.3389/fphar.2024.1503059>.

## AI Disclosure

Model: ChatGPT 6

AI assistance was used to suggest and revise R code, debug code and
revise the vignette.
