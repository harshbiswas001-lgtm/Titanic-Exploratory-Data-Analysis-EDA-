# Titanic-Exploratory-Data-Analysis-EDA-
# Objective
  The objective of this project is to perform Exploratory Data Analysis (EDA) on the Titanic dataset and discover useful insights using Python libraries such as Pandas, Matplotlib, and Seaborn.

# Tools Used
  Python
  Jupyter Notebook
  Pandas
  Matplotlib
  Seaborn
  Dataset Information

The Titanic dataset was loaded using Seaborn:

df = sns.load_dataset('titanic')

The dataset contains:

891 rows
15 columns
Data Inspection Performed
1. Basic Structure
df.info()

This helped identify column names, data types, and missing values.

2. Statistical Summary
df.describe()

Used to view mean, minimum, maximum, and quartile values.

3. Missing Values
df.isnull().sum()

Missing values were found in:

age
deck
embarked
embark_town
Visualizations Created
1. Survival Count

A countplot was created to compare survived vs not survived passengers.

Observation: More passengers died than survived.

2. Survival by Gender

A countplot compared male and female survival.

Observation: Female passengers had a higher survival rate.

3. Survival by Passenger Class

Passenger class was compared with survival.

Observation: First-class passengers survived more than second and third class passengers.

4. Age Distribution

Histogram of passenger ages.

Observation: Most passengers were between 20 and 40 years old.

5. Fare Distribution

Histogram of fares paid.

Observation: Most passengers paid low fares, while a few paid high fares.

6. Correlation Heatmap

Heatmap used for numeric relationships.
Observation: Fare and class were related to survival chances.

# Conclusion
The Titanic dataset provides clear insights into survival patterns. Gender, class, age, and fare significantly influenced passenger survival. EDA techniques and visualizations made it easier to understand trends and relationships in the dataset.

