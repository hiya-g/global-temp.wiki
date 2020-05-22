# Report: Global Earth Surface Temperature Analysis and Forecast

## Overview

## Data
The data source of the temperature time series used for the modeling is Kaggle [[1]](https://www.kaggle.com/berkeleyearth/climate-change-earth-surface-temperature-data). The data contains global monthly averages of land and ocean temparatures and temperature uncertainty from 1750 to 2015. There are also country and city wise breakups of the monthly temperature means.
The source of the historic CO2 data is Nasa's Global Climate Change website [[2]](https://climate.nasa.gov/vital-signs/carbon-dioxide/). This data from March 1958 through April 1974 have been originally obtained from the Scripps website [[3]](scrippsco2.ucsd.edu).

## Exploration and Analysis
Looking at the maximum and minimum temperatures over the last few years, we see the same trend. Both the average maximum and minimum land temperatures have been slowly but surely rising and have increased by more than a degree in the last 50 years.
![](https://github.com/hiya-g/global-temp/blob/master/images/max-min-temp.png)
This rise is evident not only in the land temperatures, but also in the ocean temperatures. Also, this rise clearly matches the increasing trend of CO2 in the atmosphere. CO2 is a greenhouse gas that traps heat and directly contributes to global warming. It's increase can be attributed to deforestation and fossil fuel usage.
![](https://github.com/hiya-g/global-temp/blob/master/images/average-temp.png)
Here is a visual of the temperature change every decade by country between 1880 and 2010. The rise in global temperatures seems to have really accelerated after 1970 due to increased industrialization and urbanization.
![](https://github.com/hiya-g/global-temp/blob/master/images/movie.gif)

## Temperature Forecast
In most cases, a time series has 3 components embedded in the data - trend, seasonality and noise.

Trend reflects the long-term progression of the series (secular variation). A trend exists when there is a persistent increasing or decreasing direction in the data. The trend component can be linear or non-linear.

Seasonality or a seasonal pattern exists when a time series is influenced by seasonal factors. Seasonality occurs over a fixed and known period (e.g., the quarter of the year, the month, or day of the week).

Noise or irregular component describes random, irregular influences. It represents the residuals or remainder of the time series after the other components have been removed.

Considering an additive decomposition, our time series can be broken down as: yt = St + Tt + Rt, where yt is the data, St is the seasonal component, Tt is the trend-cycle component, and Rt is the remainder component, all at period t.

When we decompose our data, we can see a general upward trend with some minor dips. There is very clear seasonality in the data, with 12 data points per seasonal cycle, since the data set has monthly data points.
![](https://github.com/hiya-g/global-temp/blob/master/images/decomposition.png)

Next, we will check the stationarity of our time series. A time series is "stationary" if all of its statistical properties—mean, variance, autocorrelations, etc. are constant in time and do not depend on the time at which the series is observed 5. So, any series with trend and seasonality components is not stationary. Since, we just saw that our data has both these components, it is unlikely that our time series is stationary. Let's verify this by running the augmented Dicky-Fueller test. p-value of under 0.5 in this test means that the series is stationary.

`ADF Test Statistic        -1.455300
p-value                    0.555500
# Lags Used               26.000000
# Observations Used     1965.000000
Critical Value (1%)       -3.433682
Critical Value (5%)       -2.863012
Critical Value (10%)      -2.567554`


