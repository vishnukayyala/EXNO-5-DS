# EXNO-5-DS-DATA VISUALIZATION USING MATPLOT LIBRARY

# Aim:
  To Perform Data Visualization using matplot python library for the given datas.

# EXPLANATION:
Data visualization is the graphical representation of information and data. By using visual elements like charts, graphs, and maps, data visualization tools provide an accessible way to see and understand trends, outliers, and patterns in data.

# Algorithm:
STEP 1:Include the necessary Library.

STEP 2:Read the given Data.

STEP 3:Apply data visualization techniques to identify the patterns of the data.

STEP 4:Apply the various data visualization tools wherever necessary.

STEP 5:Include Necessary parameters in each functions.

# Coding and Output:
```

import pandas as pd
import matplotlib.pyplot as plt

# Read the Titanic dataset
df = pd.read_csv("titanic_dataset.csv")

# Display the dataset
print(df.head())

# 1. Bar Chart - Survival Count
plt.figure(figsize=(6,4))
df["Survived"].value_counts().plot(kind="bar")
plt.title("Survival Count")
plt.xlabel("Survived")
plt.ylabel("Number of Passengers")
plt.show()
# 2. Histogram - Age Distribution
plt.figure(figsize=(6,4))
plt.hist(df["Age"].dropna(), bins=20)
plt.title("Age Distribution")
plt.xlabel("Age")
plt.ylabel("Frequency")
plt.show()
# 3. Pie Chart - Gender Distribution
plt.figure(figsize=(6,4))
df["Sex"].value_counts().plot(kind="pie",
                             autopct="%1.1f%%")
plt.title("Gender Distribution")
plt.ylabel("")
plt.show()
# 4. Scatter Plot - Age vs Fare
plt.figure(figsize=(6,4))
plt.scatter(df["Age"], df["Fare"])
plt.title("Age vs Fare")
plt.xlabel("Age")
plt.ylabel("Fare")
plt.show()
# 5. Box Plot - Age Distribution
plt.figure(figsize=(6,4))
plt.boxplot(df["Age"].dropna())
plt.title("Age Distribution using Box Plot")
plt.ylabel("Age")
plt.show()

# 6. Line Plot - Passenger Count by Age
age_count = df["Age"].value_counts().sort_index()

plt.figure(figsize=(6,4))
plt.plot(age_count.index, age_count.values)
plt.title("Passenger Count by Age")
plt.xlabel("Age")
plt.ylabel("Passenger Count")
plt.show()

# 7. Bar Chart - Survival by Gender
survival_gender = df.groupby("Sex")["Survived"].sum()

plt.figure(figsize=(6,4))
survival_gender.plot(kind="bar")
plt.title("Survival by Gender")
plt.xlabel("Gender")
plt.ylabel("Number of Survivors")
plt.show()
```
<img width="776" height="713" alt="Screenshot 2026-12-09 064216" src="https://github.com/user-attachments/assets/36a4cb7d-6750-4f1d-b0d3-b8a716bc0114" />
<img width="775" height="697" alt="Screenshot 2026-12-09 064222" src="https://github.com/user-attachments/assets/c0c0c1f6-5664-400b-88ce-5bf12658e651" />
<img width="782" height="722" alt="Screenshot 2026-12-09 064229" src="https://github.com/user-attachments/assets/822e3cce-eec1-4fec-8ea8-23e2fe738578" />
<img width="740" height="811" alt="Screenshot 2026-12-09 064237" src="https://github.com/user-attachments/assets/787c71cb-78e5-46d7-b429-89bc5a750f21" />

# Result:
Performing Data Visualization using matplot python library was successfully completed
