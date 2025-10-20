## Sea Level Predictor

This project is a sea level predictor that analyzes historical sea level data and uses linear regression to project future sea level rise.
---

## Overview

The Sea Level Predictor project analyzes historical sea level data from 1880 to 2013. It generates a scatter plot of this data and fits two linear regression lines: one based on the full historical record, and a second based only on data since the year 2000, which reflects the recent acceleration in sea level rise. Both lines are extrapolated to 2050 to forecast and compare future sea level projections. The image sea_level_plot.png shows the result of this analysis, with the red lines representing the two different projections.

The analysis is performed using three Python functions and validated through unit tests to ensure accurate, reproducible results.

---

## Features

•	 Data Analysis and Visualization: It reads historical sea level data using pandas and displays it as a scatter plot using matplotlib.
•	Two Linear Regression Models: It employs the linregress function from scipy.stats to calculate two distinct trend lines:
1.	A line of best fit for all available data (1880–2013).
2.	A second line of best fit for the recent data (from the year 2000 onwards), to better capture the accelerated rate of rise.
•	Future Projections: Both calculated trend lines are extrapolated to the year 2050 to provide different long-term sea level forecasts.
•	Clear Plot Labeling: The final plot is titled "Rise in Sea Level" and clearly labels the axes as "Year" and "Sea Level (inches)".
•	Unit Testing: The included test_module.py contains unit tests to verify the plot's title, labels, data points, and the accuracy of the two calculated trend lines.


---

## Technologies Used

- **Python 3**
- **Pandas**
- **Matplotlib**
- **SciPy**
- **Unit test**

---

