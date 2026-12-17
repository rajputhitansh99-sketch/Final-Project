# Titanic Dataset Analysis Using Python

## 1. Project Overview

The Titanic Dataset Analysis project is a Python-based data analysis and visualisation project that explores passenger information from the famous Titanic ship disaster.

The main purpose of this project is to understand the factors that influenced passenger survival. It uses Exploratory Data Analysis (EDA) techniques to examine passenger details such as age, gender, ticket class, fare, and family information.

The project uses Python libraries such as Pandas, Matplotlib, and Seaborn to load, process, analyse, and visualise the dataset.

Through statistical summaries and graphical representations, the project provides a better understanding of survival patterns and relationships between different passenger characteristics.

This project demonstrates the basic concepts of data analysis, data cleaning, statistical exploration, and data visualisation.

---

## 2. Project Objectives

The main objectives of this project are:

- To load and explore the Titanic passenger dataset.
- To understand the structure and characteristics of the dataset.
- To identify missing values in different columns.
- To handle missing data using suitable statistical techniques.
- To calculate descriptive statistics for important numerical columns.
- To analyse passenger survival rates based on gender and ticket class.
- To study the relationship between passenger age and survival status.
- To create meaningful graphs for better understanding of the data.
- To gain practical experience with Python libraries used in data analysis.

---

## 3. Technologies and Libraries Used

The project is developed using Python and the following libraries:

### Python
Python is the primary programming language used to perform data analysis and execute the project.

### Pandas
Pandas is used for:
- Loading the Titanic dataset.
- Reading and managing CSV files.
- Displaying the first five records.
- Identifying missing values.
- Handling missing data.
- Generating statistical summaries.
- Creating new columns for analysis.

### Matplotlib
Matplotlib is used to create graphical representations of the analysed data. It helps display charts in a clear and understandable format.

### Seaborn
Seaborn is used to create statistical visualisations, including count plots, bar plots, and histograms. It provides a clean and organised appearance for the graphs.

---

## 4. Dataset Information

The project uses the Titanic dataset available on GitHub.

**Dataset Source:**

https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv

The dataset contains passenger information, including:

| Column | Description |
|---|---|
| PassengerId | Unique identification number of each passenger. |
| Survived | Survival status (0 = No, 1 = Yes). |
| Pclass | Passenger ticket class (1st, 2nd, or 3rd). |
| Name | Name of the passenger. |
| Sex | Gender of the passenger. |
| Age | Age of the passenger. |
| SibSp | Number of siblings or spouses aboard. |
| Parch | Number of parents or children aboard. |
| Ticket | Ticket identification number. |
| Fare | Ticket fare paid by the passenger. |
| Cabin | Cabin identification. |
| Embarked | Port of embarkation. |

These attributes help analyse passenger characteristics and identify patterns related to survival.

---

## 5. Working Process of the Project

The project follows a systematic data analysis process.

### Step 1: Importing Required Libraries

The project begins by importing the required Python libraries:

- Pandas
- Matplotlib
- Seaborn

Seaborn's whitegrid theme is also applied to make the visualisations easier to read.

### Step 2: Loading the Dataset

The Titanic dataset is loaded directly from its GitHub CSV URL using Pandas.

The program displays a loading message and reads the dataset into a DataFrame named `df`.

### Step 3: Exploring the Dataset

The first five rows of the dataset are displayed using the `head()` function.

This helps understand the structure of the dataset, identify available columns, and examine the type of information stored in each record.

### Step 4: Identifying Missing Values

The `isnull().sum()` function is used to identify the number of missing values in each column.

This step is important because missing data can affect the accuracy and reliability of data analysis.

### Step 5: Handling Missing Values

The project handles missing values in two important columns:

**Age Column:**

Missing age values are replaced with the median age of the available passengers.

The median is used because it is less affected by extremely high or low values compared to the mean.

**Embarked Column:**

Missing values in the Embarked column are replaced with the mode, which represents the most frequently occurring embarkation port.

These techniques help prepare the dataset for further analysis.

### Step 6: Creating Survival Labels

A new column named `Survival_Label` is created using the existing `Survived` column.

The numerical values are converted into readable labels:

- 0 – Did Not Survive
- 1 – Survived

This makes the survival information easier to understand in graphical representations.

### Step 7: Generating Statistical Summaries

The `describe()` function is used to generate descriptive statistical information for the following columns:

- Age
- Fare
- Pclass
- SibSp
- Parch

The statistical summary includes:
- Count
- Mean
- Standard deviation
- Minimum value
- 25th percentile
- Median (50th percentile)
- 75th percentile
- Maximum value

This provides an overview of the numerical characteristics of the passengers.

---

## 6. Data Visualisation and Analysis

The project generates five different visualisations to understand passenger survival patterns.

### 1. Overall Passenger Survival Count

This graph displays the total number of passengers who survived and those who did not survive.

It uses a count plot to represent the number of passengers in each survival category.

**Purpose:**
- Understand the overall survival distribution.
- Compare the number of survivors with non-survivors.
- Identify the difference between the two groups.

### 2. Survival Rate by Gender

This graph compares the survival rates of male and female passengers.

It uses a bar plot to display the average survival value for each gender.

**Purpose:**
- Compare survival rates between male and female passengers.
- Identify gender-based differences in survival.
- Understand the relationship between gender and survival probability.

### 3. Survival Rate by Ticket Class

This graph analyses passenger survival rates across three ticket classes:

- First Class
- Second Class
- Third Class

It uses a bar plot to compare the average survival rate of each passenger class.

**Purpose:**
- Understand the relationship between ticket class and survival.
- Compare survival rates across different passenger classes.
- Examine whether passenger class was associated with survival chances.

### 4. Age Distribution vs Survival Status

This visualisation displays the age distribution of passengers according to their survival status.

It uses a histogram with a Kernel Density Estimation (KDE) curve.

Different colours represent passengers who survived and those who did not survive.

**Purpose:**
- Understand the age distribution of passengers.
- Compare the age groups of survivors and non-survivors.
- Observe possible relationships between passenger age and survival.

### 5. Survival Rate by Class and Gender

This graph combines passenger class and gender to analyse survival rates.

It uses a grouped bar plot to compare male and female survival rates across different ticket classes.

**Purpose:**
- Analyse survival rates using two passenger characteristics together.
- Compare gender-based survival differences within each class.
- Understand how ticket class and gender are associated with survival.

---

## 7. Key Analysis Areas

The project focuses on understanding the following relationships:

**Gender and Survival:** Examines differences in survival rates between male and female passengers.

**Passenger Class and Survival:** Studies whether ticket class is associated with different survival rates.

**Age and Survival:** Explores the age distribution of passengers according to their survival status.

**Class and Gender Together:** Examines how these two characteristics relate to passenger survival when analysed together.

The project uses descriptive statistics and visualisations to explore these relationships. It does not establish causation or build a predictive model.

---

## 8. Installation Requirements

Before running the project, make sure Python is installed on your computer.

The following libraries are required:

- pandas
- matplotlib
- seaborn

Install all the required libraries using the following command:

```bash
pip install pandas matplotlib seaborn
```

---

## 9. How to Run the Project

Follow these steps to execute the project:

1. Download the project file or clone the project repository.
2. Open the project folder in Visual Studio Code, PyCharm, or any Python IDE.
3. Make sure Python is installed and configured.
4. Install the required libraries.
5. Open the terminal in the project directory.
6. Execute the following command:

```bash
python Final_project.py
```

7. The program will download the Titanic dataset from GitHub.
8. It will display the first five records, missing-value information, and statistical summaries.
9. Finally, the program will generate the data visualisation graphs.

**Important:** An active internet connection is required because the dataset is loaded directly from GitHub.

---

## 10. Applications of the Project

This project demonstrates several practical applications of data analysis:

- Understanding real-world datasets.
- Identifying and handling incomplete information.
- Analysing patterns and relationships in data.
- Comparing different categories using statistical methods.
- Presenting information through graphical visualisations.
- Developing a foundation for more advanced data science projects.

---

## 11. Future Scope and Improvements

Although the current project performs basic exploratory data analysis, it can be extended in several ways to make it more advanced and useful.

### 1. Advanced Data Cleaning
Additional data-cleaning techniques can be implemented to handle missing values in other columns, identify duplicate records, and detect unusual or outlier values.

### 2. Additional Data Visualisations
More graphs can be introduced to analyse relationships involving passenger fare, family size, embarkation port, and cabin information.

### 3. Correlation Analysis
A correlation heatmap can be added to identify relationships between numerical variables and understand how different passenger attributes are associated.

### 4. Machine Learning Integration
Machine learning algorithms such as Logistic Regression, Decision Tree, and Random Forest can be introduced to predict whether a passenger would survive based on their available information.

### 5. Model Performance Evaluation
If predictive models are added, their performance can be evaluated using accuracy, precision, recall, F1-score, and confusion matrices.

### 6. Interactive Dashboard
The project can be converted into an interactive dashboard using Streamlit or Dash. Users could select passenger characteristics and explore survival statistics dynamically.

### 7. Improved Data Analysis
More advanced statistical techniques can be introduced to study relationships between multiple passenger attributes and identify deeper patterns within the dataset.

These improvements would help transform the current basic data analysis project into a more comprehensive data science application.

---

## 12. Limitations

The current implementation has some limitations:

- The analysis depends on the available information in the Titanic dataset.
- Missing values are handled only for the Age and Embarked columns.
- The project mainly focuses on descriptive analysis and visualisation.
- No machine learning model is implemented.
- No survival prediction functionality is currently available.
- The graphs are static and do not provide interactive filtering.

These limitations provide opportunities for future development.

---

## 13. Conclusion

The Titanic Dataset Analysis project demonstrates the use of Python for exploratory data analysis and data visualisation.

By using Pandas, Matplotlib, and Seaborn, the project loads passenger information, identifies and handles missing values, generates statistical summaries, and visualises important survival patterns.

The five visualisations help explore the relationship between survival and passenger characteristics such as gender, age, and ticket class.

Overall, this project provides practical knowledge of data handling, statistical exploration, and graphical representation. It also establishes a foundation for further learning in data science, machine learning, and predictive analytics.

---

## 14. Project File Structure

```text
Titanic-Dataset-Analysis/
│
├── Final_project.py
│
└── README.md
```

## 15. Author

**Project Name:** Titanic Dataset Analysis Using Python

**Project Type:** Data Analysis and Visualisation

**Programming Language:** Python
