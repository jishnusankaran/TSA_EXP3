# Ex.No: 03   COMPUTE THE AUTO FUNCTION(ACF)
Date: 3-12-26

### AIM:
To compute the Autocorrelation Function (ACF) of the New Car Sales dataset for the first 35 lags to determine the model type to fit the data.
### ALGORITHM:
1.Import the necessary packages.

2.Read the New Car Sales dataset.

3.Convert Year and Month into date format.

4.Calculate the total monthly car sales.

5.Find the mean and variance and normalize the data.

6.Implement the autocorrelation using the necessary logic.

7.Store the results in an array.

8.Represent the results graphically.
### PROGRAM:
```

import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

df = pd.read_csv("New Car Sales by Make.csv")

df = df.dropna(subset=["Year", "Month", "Quantity"])

df["Date"] = pd.to_datetime(
    dict(year=df["Year"], month=df["Month"], day=1)
)

monthly_sales = df.groupby("Date")["Quantity"].sum().sort_index()

data = monthly_sales.to_numpy()

N = len(data)
lags = range(35)

mean_data = np.mean(data)
variance_data = np.var(data)

normalized_data = (data - mean_data) / np.sqrt(variance_data)

autocorr_values = []

for lag in lags:
    if lag == 0:
        autocorr_values.append(1)
    else:
        auto_cov = np.sum(
            normalized_data[:-lag] * normalized_data[lag:]
        ) / N

        autocorr_values.append(auto_cov)

plt.figure(figsize=(10, 6))
plt.stem(lags, autocorr_values)

plt.title("Autocorrelation Function (ACF) of New Car Sales")
plt.xlabel("Lag")
plt.ylabel("Autocorrelation")

plt.grid(True)
plt.show()

```

### OUTPUT:
<img width="1037" height="664" alt="Screenshot 2026-12-03 182220" src="https://github.com/user-attachments/assets/8f74a539-7cb8-46fb-b790-d2cfe8e5b37b" />

### RESULT:
 Thus we have successfully implemented the auto correlation function in python.
