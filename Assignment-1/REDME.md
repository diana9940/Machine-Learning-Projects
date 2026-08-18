### Task 1: Exploratory Data Analysis (EDA):
 this task is used to understand the dataset before any modeling , first we load the data and get general info about it , its shape is 72435 * 10 , has 4 category cols and 9 numeric , Number of duplicates: 366 .
Which features are numerical? Which are categorical? 
Numerical features: ['year', 'price', 'mileage', 'tax', 'mpg', 'engineSize']
Categorical features: ['model', 'transmission', 'fuelType', 'Make'].
then i did some Descriptive statistics to understand the numeric cols.
Are there any missing values? How many, and in which columns? there are about 3600 nulls in each cols in the data
distribution of car prices : i implement box plot & histogram to see distribution of price.

which features seem most related to price? i used Correlation Heatmap visualize to figure this out .
year , tax and engine size are positively correlated with price
mpg and mileage are negatively correlated with price
the most correlated col to the target is mileage 
### Task 2 : Data Preprocessing :
 first i did a 80/20 train test split on the data to prevent data leakage (every work i will do will be on each split alone), then i Remove rows where target (price) is missing , then i imputed the nulls in data using median in numeric cols and mode in category cols .
Feature Engineering : get car age from year.
i dropped all duplicates in data.
outlier detection : i used box plot then i handled outliers using iqr capping 
encoding: i applied one hot encoding on every category col because there are no order between categories.
scaling :i used StandardScaler to scale the numeric features.

### Task 3: Create Two Target Variables
This code demonstrates how to create two different target variables from the same dataset for both regression and classification tasks.
First, the dataset is loaded using pandas, and the feature set X is created by removing the price column. The original price column is kept as a regression target variable (y_reg).
To create a second target variable for classification, two thresholds are calculated using the 33rd and 66th percentiles of the price column. These thresholds are used to divide the prices into three categories.
A function is defined to convert each price value into:


Cheap, Moderate and Expensive
This function is applied to generate a new classification target variable (y_class).
Finally, the code prints the distribution of the three categories to show how the data is distributed.

### Task 4: Model 1: Linear Regression
a Multiple Linear Regression model was developed using all available features after applying the necessary preprocessing steps, including encoding categorical variables and scaling numerical features and fill nulls. The initial model achieved strong performance, with an R² score of 0.8759 and a Root Mean Squared Error (RMSE) of 3331.89, indicating that the model was able to explain a high percentage of the variance in car prices and produce relatively accurate predictions.
Task 6: Sensitivity Analysis
To further analyze feature importance, a heatmap and a Random Forest Regressor were used to identify the most influential feature in predicting the target variable. The analysis showed that engineSize has the strongest relationship with price, with a correlation of approximately 0.67. Based on this result, an experiment was conducted to evaluate the model’s dependency on this feature by removing engineSize from both the training and testing datasets and retraining the model.
After removing the feature, the model performance slightly decreased, where the R² score dropped from 0.8759 to 0.8611 (a decrease of approximately 1.69%), and the RMSE increased from 3331.89 to 3525.17 (an increase of approximately 5.8%). This indicates that while engineSize is an important feature, it is not solely responsible for the model’s performance. The relatively small change in performance suggests that other features in the dataset also contribute significantly to predicting the target variable, and there is some level of shared information among them.
Overall, the model demonstrates robustness, as it maintains a good level of performance even after removing the most influential feature, which highlights that the prediction task does not rely heavily on a single variable.

### Task 5: Model 2: KNN Classification
Since the KNN model was used for classification, the continuous target variable (price) was transformed into categorical labels.
I used LabelEncoder to convert these text categories into numerical values (0, 1, 2) that the model can process.
To ensure the best combination of parameters I used Grid Search and kfold k=5. And the best model was Manhattan and  k =15 with accuracy 0.8816.
After identifying the best configuration, the model was finalized and tested:
The predict() function was applied to the unseen test data (X_test). The model was evaluated using a Classification Report (Precision, Recall, F1-Score) and a Confusion Matrix to visualize how accurately it classified each price category.
Task 6: Sensitivity Analysis
The model's sensitivity was tested by:
 removing the engineSize feature. This allowed us to measure the impact of this specific variable on the model's overall accuracy.
running KNN without scaling.
Using different threshold 20/60/20 Instead of  33/33/33 .
Model Comparison:
Which model performed better, and what does better mean in each context?
The Linear Regression model performed better for this dataset, Because the primary goal of car price prediction is to estimate the exact value. While KNN might show a higher accuracy percentage, this is only because the task was simplified into categories. The Linear Regression model, with its R2 score, provides a more useful prediction.
Is classification easier than regression on this dataset? Why or why not?
Yes, classification is easier than regression on this dataset.
because In regression, the model must predict the exact price, which requires very high precision. However, in classification, the model only needs to place the car within a wide range (e.g., $10,000 to $20,000). Classification provides a "margin of error" that makes it much easier for the model to achieve high accuracy compared to the exact numerical prediction required in regression.
Does converting price into categories lose important information?
Yes, converting prices into categories leads to a significant loss of information.
because When dealing with large price ranges, two cars could have a price difference of 10,000 but still be placed in the same category (e.g., "Moderate"). For example, a car priced at 10,100 and another at $19,900 are both labeled "Moderate," even though their actual values are very different. This hides the true variance and detail in the data, making the model less sensitive to real price changes.

Task 7: Visualizations
1- Feature Impact Analysis (Correlation):
We analyzed the relationship between each feature and car price to find the most influential ones.
Features were ranked based on the strength of their correlation (positive or negative).
We used a bar chart:
Blue: features that increase the price (e.g., Engine Size, Year).
Red: features that decrease the price (e.g., Mileage).
Results:
Engine Size is the most important factor that increases price.
Mileage is the main factor that decreases price.
This visualization makes the data easier to understand.
2-  KNN Model Optimization:
We tested different values of K and two distance metrics: Euclidean, Manhattan
Then we compared the model accuracy.
Results:
Manhattan performed better than Euclidean.
The highest accuracy was at K = 15 (~88%).
We noticed that:
Accuracy increases until K = 15, Then it starts to decrease (over-smoothing)
Final Decision:
We chose: Manhattan distance with K = 15 Because they give the best performance and accuracy.
