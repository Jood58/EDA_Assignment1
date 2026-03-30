# Food Delivery Dataset

## Dataset Description
This dataset contains information about food delivery orders, including details about delivery personnel, restaurant and customer locations, weather conditions, traffic levels, vehicle types, order types, and delivery times. It is designed to provide a realistic scenario for analyzing relationships between delivery performance and various factors.

## Columns

| Column | Description |
|--------|-------------|
| `Order_ID` | Unique identifier for each delivery order |
| `Delivery_Person_Age` | Age of the delivery person |
| `Delivery_Person_Rating` | Rating given to the delivery person by customers |
| `Restaurant_Latitude` | Latitude coordinate of the restaurant |
| `Restaurant_Longitude` | Longitude coordinate of the restaurant |
| `Delivery_Latitude` | Latitude coordinate of the delivery location |
| `Delivery_Longitude` | Longitude coordinate of the delivery location |
| `Weather` | Weather condition during delivery (e.g., Sunny, Rainy, Fog, Cloudy) |
| `Traffic_Level` | Traffic condition during delivery (e.g., Low, Medium, High, Jam) |
| `Vehicle_Type` | Type of vehicle used for delivery (Bike, Scooter, Car) |
| `Order_Type` | Type of food order (Snack, Meal, Drink, Dessert) |
| `Distance_km` | Distance from restaurant to delivery location (in kilometers) |
| `Delivery_Time_Minutes` | Total time taken for the delivery (in minutes) |

## Objective
The goal of this dataset is to perform **Exploratory Data Analysis (EDA)** to:

- Identify missing values and other data quality issues  
- Understand distributions of delivery times and distances  
- Explore relationships between delivery time and factors like traffic, weather, vehicle type, and order type  
- Detect patterns, trends, and correlations in the dataset  
- Provide actionable insights for improving food delivery operations  

EDA helps uncover errors, identify trends, and discover relationships, allowing for informed data-driven decisions before building predictive models.

## How to Use This Notebook
1. Clone this repository or download the dataset.  
2. Open `EDA_Food_Delivery.ipynb` in Jupyter Notebook.  
3. Load the dataset into a Pandas DataFrame.  
4. Perform data inspection, cleaning, and exploratory analysis.  
5. Visualize insights with charts and plots.  
6. Summarize findings and actionable insights.
