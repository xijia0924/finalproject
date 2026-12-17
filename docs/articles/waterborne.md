# Temporal and Geographic Patterns of Waterborne Disease Outbreaks in the United States

## Introduction

Waterborne disease outbreaks remain a public health concern in the
United States. Previous surveillance studies have examined outbreaks
associated with drinking water and their implications for public health
([Kunz et al. 2024](#ref-Kunz2024)). Understanding how outbreaks vary
across time, geographic regions, and water exposure categories may help
inform prevention efforts.

This analysis addresses three questions:

1.  How do reported waterborne disease outbreaks vary over time and
    across geographic regions?
2.  How does seasonality differ across water exposure categories?
3.  How do outbreak sizes differ across exposure categories, and how
    sensitive are these comparisons to the largest reported outbreak?

## Data Source

The data come from the Centers for Disease Control and Prevention (CDC)
National Outbreak Reporting System (NORS). The dataset was introduced in
BST260 and is distributed as the waterborne dataset in the finalproject
package.

The original dataset contains 66,713 records covering several modes of
disease transmission. This analysis focuses on waterborne outbreaks
reported between 1971 and 2023.

The unit of analysis is an outbreak record rather than an individual
illness.

## Data Preparation

Code

``` r

library(dplyr)
library(ggplot2)
library(dplyr)
library(ggplot2)

data(waterborne, package = "finalproject")

length(waterborne)
```

    [1] 66713

Code

``` r

table(sapply(waterborne, function(x) x$primary_mode))
```


                                       Animal contact
                                                  655
    Environmental contamination other than food/water
                                                  132
                                                 Food
                                                24729
                                Indeterminate/unknown
                                                 5677
                                     Person-to-person
                                                32414
                                                Water
                                                 3106 

Although the dataset is named waterborne, it includes outbreaks
associated with several transmission modes. Of the 66,713 records, 3,106
are classified as waterborne.

Code

``` r

water <- Filter(function(x) x$primary_mode == "Water",
                waterborne)

water_df <- bind_rows(water)

dim(water_df)
```

    [1] 3106   19

Code

``` r

length(unique(water_df$`:id`))
```

    [1] 3106

The original data are stored as a list, with different fields available
for different records. Converting the list into a tidy data frame allows
each outbreak record to occupy one row and each variable to occupy one
column.

The resulting dataset contains 3,106 records and 19 variables, with no
duplicated record IDs.

Code

``` r

water_df <- water_df |>
  mutate(
    year = as.integer(year),
    month = as.integer(month),
    illnesses = as.numeric(illnesses),
    deaths = as.numeric(deaths),
    hospitalizations = as.numeric(hospitalizations)
  )

colSums(is.na(water_df))
```

                         :id                 :version              :created_at
                           0                        0                        0
                 :updated_at                     year                    month
                           0                        0                        0
                       state             primary_mode                 etiology
                           0                        0                       76
             etiology_status                  setting                illnesses
                          76                       34                        0
                      deaths           water_exposure               water_type
                         303                        0                      376
        serotype_or_genotype         hospitalizations info_on_hospitalizations
                        2014                      868                     1673
              info_on_deaths
                        1681 

Year, month, state, water exposure, and the number of illnesses have no
missing values. However, 303 records have missing death counts and 868
have missing hospitalization counts.

Because hospitalization and death counts are incomplete, the analysis
focuses on reported illnesses. Missing values are not treated as zeros.

## Variable Definitions

The main exposure variable is water_exposure, which identifies the type
of water associated with each outbreak. Outbreak size is measured by the
number of reported illnesses, a discrete numerical variable.

Year and month describe the timing of the earliest reported illness
onset. State describes the location of exposure.

Code

``` r

water_df <- water_df |>
  mutate(
    date = as.Date(paste(year, month, 1, sep = "-"))
  )
```

Since the exact day is unavailable, the first day of each month is used
to construct a Date variable. This is a representation of the available
monthly information rather than the actual onset date.

Code

``` r

state_info <- data.frame(
  state = state.name,
  region = state.region,
  division = state.division
)

water_df <- water_df |>
  left_join(state_info, by = "state")

table(water_df$region, useNA = "ifany")
```


        Northeast         South North Central          West          <NA>
              660           833           938           648            27 

Geographic regions and divisions are assigned using the state
information available in R. A total of 27 records cannot be matched to
one of the 50 states. These records are retained in the overall analysis
but excluded from regional comparisons.

Code

``` r

water_main <- water_df |>
  filter(water_exposure %in% c(
    "Drinking water",
    "Recreational water -- treated",
    "Recreational water -- untreated"
  ))

table(water_main$water_exposure)
```


                     Drinking water   Recreational water -- treated
                               1256                            1085
    Recreational water -- untreated
                                361 

Comparisons across exposure categories focus on the three most common
single exposure categories: drinking water, treated recreational water,
and untreated recreational water.

Together, these categories account for 2,702 records, or 87.0% of the
waterborne dataset. Records with other, undetermined, or multiple
exposure categories are retained in the overall analysis.

Year and geographic location may influence both exposure patterns and
outbreak characteristics. The following comparisons are descriptive and
do not estimate causal effects adjusted for these factors.

## Descriptive Statistics

Code

``` r

summary(water_df[, c("year", "month", "illnesses",
                     "deaths", "hospitalizations")])
```

          year          month        illnesses            deaths
     Min.   :1971   Min.   : 1.0   Min.   :     2.0   Min.   : 0.0000
     1st Qu.:1990   1st Qu.: 5.0   1st Qu.:     3.0   1st Qu.: 0.0000
     Median :2007   Median : 7.0   Median :     9.0   Median : 0.0000
     Mean   :2003   Mean   : 6.5   Mean   :   210.8   Mean   : 0.2319
     3rd Qu.:2016   3rd Qu.: 8.0   3rd Qu.:    31.0   3rd Qu.: 0.0000
     Max.   :2023   Max.   :12.0   Max.   :403000.0   Max.   :50.0000
                                                      NAs    :303
     hospitalizations
     Min.   :  0.000
     1st Qu.:  0.000
     Median :  1.000
     Mean   :  2.117
     3rd Qu.:  2.000
     Max.   :145.000
     NAs    :868      

The median number of illnesses per outbreak is 9, while the mean is
210.8. The number of illnesses ranges from 2 to 403,000, indicating
substantial variation in outbreak size.

Code

``` r

water_df |>
  count(water_exposure) |>
  mutate(percentage = 100 * n / sum(n)) |>
  arrange(desc(n))
```

    # A tibble: 10 × 3
       water_exposure                                                   n percentage
       <chr>                                                        <int>      <dbl>
     1 Drinking water                                                1256    40.4
     2 Recreational water -- treated                                 1085    34.9
     3 Recreational water -- untreated                                361    11.6
     4 Undetermined water                                             192     6.18
     5 Other/Environmental water                                      180     5.80
     6 Drinking water;Recreational water -- treated                    14     0.451
     7 Drinking water;Other/Environmental water                        11     0.354
     8 Drinking water;Undetermined water                                5     0.161
     9 Other/Environmental water;Recreational water -- treated          1     0.0322
    10 Recreational water -- treated;Recreational water -- untreat…     1     0.0322

Drinking water is the most common single exposure category, accounting
for 40.4% of records, followed by treated recreational water (34.9%) and
untreated recreational water (11.6%).

Code

``` r

ggplot(water_df, aes(x = illnesses)) +
  geom_histogram(bins = 30, fill = "steelblue",
                 color = "white") +
  scale_x_log10() +
  labs(
    title = "Distribution of outbreak sizes",
    x = "Number of illnesses (log scale)",
    y = "Number of outbreaks"
  ) +
  theme_minimal()
```

![](waterborne_files/figure-html/unnamed-chunk-9-1.png)

A logarithmic scale is used to display the wide range of outbreak sizes.
Most outbreaks involve relatively few illnesses, while a small number
involve thousands of illnesses.

## Temporal Patterns

Code

``` r

annual <- water_df |>
  count(year)

ggplot(annual, aes(x = year, y = n)) +
  geom_line(color = "steelblue") +
  geom_point(size = 1.5) +
  labs(
    title = "Annual reported waterborne outbreaks",
    x = "Year",
    y = "Number of outbreaks"
  ) +
  theme_minimal()
```

![](waterborne_files/figure-html/unnamed-chunk-10-1.png)

The annual number of reported outbreaks varies considerably over the
study period. Higher counts are observed in several recent years, with
the highest annual count occurring in 2018.

A decrease is observed in 2020, followed by an increase in subsequent
years. These changes may reflect differences in surveillance, and
reporting practices rather than changes in disease incidence alone.

## Seasonal Patterns

Code

``` r

monthly <- water_df |>
  count(month) |>
  mutate(
    month_name = factor(month.abb[month],
                        levels = month.abb)
  )

ggplot(monthly, aes(x = month_name, y = n)) +
  geom_col(fill = "steelblue") +
  labs(
    title = "Waterborne outbreaks by month",
    x = "Month",
    y = "Number of outbreaks"
  ) +
  theme_minimal()
```

![](waterborne_files/figure-html/unnamed-chunk-11-1.png)

Reported outbreaks are more common during the summer months. July has
the highest number of reported outbreaks, with 624 records.

A total of 1,487 outbreaks occur between June and August, accounting for
47.9% of all waterborne outbreak records.

## Seasonality by Water Exposure

The overall monthly distribution may conceal differences across water
exposure categories. To examine these differences, monthly proportions
are calculated separately within each exposure group.

Code

``` r

monthly_exposure <- water_main |>
  mutate(month_name = factor(month.abb[month],
                             levels = month.abb)) |>
  count(water_exposure, month_name, .drop = FALSE) |>
  group_by(water_exposure) |>
  mutate(percentage = 100 * n / sum(n)) |>
  ungroup()

ggplot(monthly_exposure,
       aes(x = month_name, y = percentage,
           fill = water_exposure)) +
  geom_col() +
  facet_wrap(~ water_exposure, ncol = 1) +
  labs(
    title = "Monthly distribution by water exposure",
    x = "Month",
    y = "Percentage of outbreaks"
  ) +
  theme_minimal() +
  theme(legend.position = "none")
```

![](waterborne_files/figure-html/unnamed-chunk-12-1.png)

All three exposure categories show higher proportions of outbreaks
during the summer. However, the seasonal concentration is much stronger
for untreated recreational water.

Code

``` r

water_main |>
  group_by(water_exposure) |>
  summarise(
    n = n(),
    summer = sum(month %in% c(6, 7, 8)),
    summer_pct = 100 * summer / n
  )
```

    # A tibble: 3 × 4
      water_exposure                      n summer summer_pct
      <chr>                           <int>  <int>      <dbl>
    1 Drinking water                   1256    509       40.5
    2 Recreational water -- treated    1085    496       45.7
    3 Recreational water -- untreated   361    306       84.8

Approximately 84.8% of untreated recreational water outbreaks occur
between June and August, compared with 45.7% of treated recreational
water outbreaks and 40.5% of drinking water outbreaks.

Nearly half of all untreated recreational water outbreaks occur in July
alone. Increased recreational water use during warmer months may
contribute to this pattern, although information on the number of people
exposed is unavailable.

## Geographic Patterns

Code

``` r

regional <- water_df |>
  filter(!is.na(region)) |>
  count(region)

ggplot(regional, aes(x = region, y = n)) +
  geom_col(fill = "steelblue") +
  labs(
    title = "Reported outbreaks by geographic region",
    x = "Region",
    y = "Number of outbreaks"
  ) +
  theme_minimal()
```

![](waterborne_files/figure-html/unnamed-chunk-14-1.png)

Regional comparisons are based on the 3,079 records that can be matched
to one of the 50 states.

To examine geographic variation in more detail, the four regions are
further divided into nine geographic divisions.

Code

``` r

division_counts <- water_df |>
  filter(!is.na(division)) |>
  count(division) |>
  arrange(desc(n))

division_counts
```

    # A tibble: 9 × 2
      division               n
      <fct>              <int>
    1 South Atlantic       593
    2 East North Central   583
    3 Middle Atlantic      462
    4 Mountain             381
    5 West North Central   355
    6 Pacific              267
    7 New England          198
    8 West South Central   130
    9 East South Central   110

Code

``` r

ggplot(division_counts,
       aes(x = reorder(division, n), y = n)) +
  geom_col(fill = "steelblue") +
  coord_flip() +
  labs(
    title = "Reported outbreaks by geographic division",
    x = "Division",
    y = "Number of outbreaks"
  ) +
  theme_minimal()
```

![](waterborne_files/figure-html/unnamed-chunk-15-1.png)

The South Atlantic and East North Central divisions have the highest
numbers of reported outbreaks, with 593 and 583 records, respectively.

The East South Central division has the lowest count, with 110 records.

These differences describe the geographic distribution of reported
outbreaks. They should not be interpreted as differences in disease risk
because population size and water exposure frequency may vary across
regions.

## Outbreak Size by Water Exposure

Code

``` r

water_main |>
  group_by(water_exposure) |>
  summarise(
    n = n(),
    total_illnesses = sum(illnesses),
    mean_illnesses = mean(illnesses),
    median_illnesses = median(illnesses),
    IQR_illnesses = IQR(illnesses)
  )
```

    # A tibble: 3 × 6
      water_exposure               n total_illnesses mean_illnesses median_illnesses
      <chr>                    <int>           <dbl>          <dbl>            <dbl>
    1 Drinking water            1256          586820          467.                14
    2 Recreational water -- t…  1085           48286           44.5                8
    3 Recreational water -- u…   361           14768           40.9               10
    # ℹ 1 more variable: IQR_illnesses <dbl>

Drinking water outbreaks have a mean size of approximately 467
illnesses, compared with 44.5 for treated recreational water and 40.9
for untreated recreational water.

The differences in median outbreak size are smaller. The median is 14
illnesses for drinking water, 8 for treated recreational water, and 10
for untreated recreational water.

Code

``` r

ggplot(water_main,
       aes(x = water_exposure, y = illnesses,
           fill = water_exposure)) +
  geom_boxplot() +
  scale_y_log10() +
  coord_flip() +
  labs(
    title = "Outbreak size by water exposure",
    x = "Water exposure",
    y = "Number of illnesses (log scale)"
  ) +
  theme_minimal() +
  theme(legend.position = "none")
```

![](waterborne_files/figure-html/unnamed-chunk-17-1.png)

The distributions overlap considerably, although drinking water
outbreaks have a higher median and a larger interquartile range on the
original scale.

The large difference between the mean and median suggests that extreme
outbreaks may strongly influence comparisons based on the mean.

## Sensitivity Analysis

The largest outbreak is examined separately to understand its influence
on the descriptive statistics.

Code

``` r

water_df |>
  arrange(desc(illnesses)) |>
  select(year, month, state, water_exposure,
         water_type, etiology, illnesses) |>
  head(10)
```

    # A tibble: 10 × 7
        year month state        water_exposure         water_type etiology illnesses
       <int> <int> <chr>        <chr>                  <chr>      <chr>        <dbl>
     1  1993     3 Wisconsin    Drinking water         Community  Cryptos…    403000
     2  1987     1 Georgia      Drinking water         Community  Cryptos…     13000
     3  1983     6 Pennsylvania Drinking water         Other      Unknown      11400
     4  1991     8 Puerto Rico  Drinking water         Community  Unknown       9847
     5  1980     6 Texas        Drinking water         Community  Unknown       8000
     6  2007     5 Utah         Recreational water --… Pool - Ot… Cryptos…      5697
     7  1995     7 Georgia      Recreational water --… Pool - Ot… Unknown…      5449
     8  1975     8 Pennsylvania Drinking water         Community  Unknown       5000
     9  1978     3 Colorado     Drinking water         Community  Giardia…      5000
    10  1987     9 Multistate   Drinking water         Other;Unk… Norovir…      5000

The largest recorded outbreak occurred in Wisconsin in March 1993. It
was associated with drinking water and Cryptosporidium parvum, with
403,000 reported illnesses.

This single record accounts for approximately 61.6% of all illnesses in
the dataset.

Code

``` r

size_summary <- function(x) {
  x |>
    summarise(
      n = n(),
      total = sum(illnesses),
      mean = mean(illnesses),
      median = median(illnesses)
    )
}

size_summary(water_df)
```

    # A tibble: 1 × 4
          n  total  mean median
      <int>  <dbl> <dbl>  <dbl>
    1  3106 654593  211.      9

Code

``` r

water_sens <- water_df |>
  filter(illnesses != max(illnesses))

size_summary(water_sens)
```

    # A tibble: 1 × 4
          n  total  mean median
      <int>  <dbl> <dbl>  <dbl>
    1  3105 251593  81.0      9

After excluding the largest outbreak, the mean outbreak size decreases
from 210.8 to 81.0 illnesses, while the median remains unchanged at 9.

The largest outbreak is retained in the primary analysis because its
size alone does not indicate a data error. The exclusion is used only to
evaluate the sensitivity of the results.

Code

``` r

water_main |>
  filter(illnesses != max(illnesses)) |>
  group_by(water_exposure) |>
  summarise(
    n = n(),
    mean_illnesses = mean(illnesses),
    median_illnesses = median(illnesses)
  )
```

    # A tibble: 3 × 4
      water_exposure                      n mean_illnesses median_illnesses
      <chr>                           <int>          <dbl>            <dbl>
    1 Drinking water                   1255          146.                14
    2 Recreational water -- treated    1085           44.5                8
    3 Recreational water -- untreated   361           40.9               10

After excluding the largest outbreak, the mean size of drinking water
outbreaks decreases to approximately 146 illnesses, while its median
remains at 14.

Although drinking water outbreaks still have a higher mean size than the
two recreational water categories, the difference is substantially
smaller.

These results demonstrate the sensitivity of the mean to extreme
observations and the value of reporting both the mean and median when
describing outbreak sizes.

## Discussion

This analysis identifies several patterns in reported waterborne disease
outbreaks between 1971 and 2023.

First, outbreaks are more common during the summer, particularly those
associated with untreated recreational water. More than 80% of outbreaks
in this exposure category occur between June and August.

Second, reported outbreak counts vary across geographic regions. The
South Atlantic and East North Central divisions have the highest counts,
although these differences cannot be interpreted as differences in
population risk.

Third, drinking water outbreaks tend to involve more reported illnesses
than recreational water outbreaks. However, the sensitivity analysis
shows that a single exceptionally large outbreak accounts for much of
the difference in mean outbreak size.

Together, these findings illustrate the importance of examining both
outbreak frequency and outbreak size when describing waterborne disease
patterns.

## Limitations and Future Directions

Several limitations should be considered. Outbreak reporting is
voluntary, and not all outbreaks are identified or reported. Changes in
surveillance systems and reporting practices over the study period may
affect comparisons across years.

Population size and the number of people exposed to different water
sources are unavailable. Therefore, the results describe reported
outbreak counts and proportions rather than incidence rates.

Some records contain multiple or undetermined water exposures.
Restricting exposure comparisons to the three most common single
exposure categories improves interpretability but excludes some
outbreaks.

Hospitalization and death information is incomplete, limiting
comparisons of health outcomes beyond the number of reported illnesses.

Future analyses could incorporate population data, recreational water
use, climate information, and changes in surveillance practices.
Examining seasonal patterns separately across geographic regions and
time periods may also help explain the observed differences.

## Conclusion

Reported waterborne disease outbreaks show substantial temporal,
geographic, and exposure variation. Untreated recreational water
outbreaks have the strongest seasonal concentration, while drinking
water outbreaks have larger average outbreak sizes.

The sensitivity analysis highlights the importance of considering
extreme observations and using robust descriptive statistics when
interpreting outbreak surveillance data.

## References

Kunz, Jasen M., Hannah Lawinger, Shanna Miko, et al. 2024. “Surveillance
of Waterborne Disease Outbreaks Associated with Drinking Water – United
States, 2015–2020.” *MMWR Surveillance Summaries* 73 (1): 1–23.
<https://www.cdc.gov/mmwr/volumes/73/ss/ss7301a1.htm>.

## AI Disclosure

Model: ChatGPT 6.

AI assistance was used to revise R code, interpret statistical outputs,
and revise the vignette.
