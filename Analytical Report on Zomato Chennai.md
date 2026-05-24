###### ***Analytical Report on Zomato Chennai Restaurant Dataset 2020***



***Introduction:***

&#x20;    *The food industry in Chennai has experienced rapid growth due to increasing urbanization, changing lifestyles, and the popularity of online food delivery platforms. Restaurants are no longer competing only on food quality; factors such as pricing, customer reviews, delivery services, and location also play a major role in business success.*



&#x20;    *This analytical report is based on the Zomato Chennai Listing 2020 dataset. The dataset contains information about restaurants in Chennai, including their cuisines, ratings, pricing, locations, delivery performance, and customer review counts.*



&#x20;    *The main objective of this analysis is to understand restaurant trends in Chennai and identify patterns that influence customer preferences and restaurant popularity using data visualization techniques.*



###### ***Objectives of the Analysis***



***The major objectives of this project are:***



* *To analyze restaurant distribution across Chennai locations.*
* *To identify the most popular cuisines.*
* *To study customer rating behaviour.*
* *To compare dining and delivery performance.*
* *To analyze pricing patterns among restaurants.*
* *To identify factors influencing restaurant popularity.*
* *To visualize restaurant business trends using Seaborn and Matplotlib.*



***Dataset Description:***



&#x20;    *The dataset contains restaurant-related information collected from Zomato listings in Chennai.*



###### ***Important Columns Used***



***Column Name**	                       **Description***

*Name of Restaurant	          Restaurant name*

*Location	                  Restaurant area/location*

*Cuisine	                          Types of cuisine served*

*Price for 2	                  Approximate dining cost for two people*

*Dining Rating	                  Customer dining experience rating*

*Delivery Rating	                  Customer delivery rating*

*Dining Rating Count	          Number of dining reviews*

*Delivery Rating Count	          Number of delivery reviews*

*Features	                  Restaurant facilities and services*



###### ***Data Preprocessing:***



&#x20;    *Before visualization and analysis, several preprocessing steps were performed to improve data quality.*



***1. Handling Missing Values***



*Some columns contained:*



1. *missing ratings*
2. *empty review counts*
3. *invalid entries*



*These missing values were removed to avoid inaccurate visualizations and misleading insights.*





***2. Cleaning Price Column***



&#x20;    *The “Price for 2” column originally contained currency symbols and commas such as:*



&#x20;    *₹1,200*



&#x20;    *These symbols were removed and the column was converted into numerical format for proper analysis.*



***3. Converting Ratings into Numeric Values***



*Some rating columns contained:*



* *NEW*
* ***.***
* *blank entries*



*These were converted into numeric format using pd.to\_numeric() to ensure proper statistical analysis.*



***4. Removing Duplicate Records***



&#x20;    *Duplicate restaurant entries were removed to avoid biased counts and inaccurate conclusions.*

###### 

###### ***Exploratory Data Analysis***





###### ***1. Restaurant Distribution Across Chennai***



&#x20;    *A countplot was used to identify the locations with the highest number of restaurants.*



***Observation***



*Certain areas such as:*



* *Velachery*
* *T Nagar*
* *Anna Nagar*
* *OMR*



*contained a significantly higher number of restaurants compared to other areas.*



***Interpretation***



&#x20;    *These locations are major commercial and residential hubs with high customer demand and intense restaurant competition.*



***Business Insight***



*Restaurant businesses prefer areas with:*



* *higher population density*
* *office spaces*
* *strong delivery demand*

###### 

###### ***2. Cuisine Popularity Analysis***



&#x20;     *countplot was used to analyze the most common cuisines available in Chennai restaurants.*



*Observation*



*The most popular cuisines included:*



* *South Indian*
* *Chinese*
* *North Indian*
* *Fast Food*
* *Biryani*
* *Interpretation*



*Customers in Chennai prefer both traditional South Indian foods and modern fast-food options.*



***Business Insight***



&#x20;    *Restaurants offering multi-cuisine services may attract larger customer groups and increase business opportunities.*



###### ***3. Price Distribution Analysis***



&#x20;    *A histogram was used to study restaurant pricing patterns.*



***Observation***



&#x20;    *Most restaurants were concentrated in the affordable and mid-range pricing categories.*



&#x20;    *Only a small percentage of restaurants belonged to the premium pricing segment.*



***Interpretation***



&#x20;    *The Chennai restaurant market is highly price-sensitive.*



***Business Insight***



&#x20;    *Affordable pricing plays a major role in attracting customers and maintaining competitive advantage.*



###### ***4. Dining Rating Distribution***



&#x20;    *A histogram was used to analyze dining ratings.*



***Observation***



*Most dining ratings were concentrated between:*



* &#x20;*3.5 and 4.5*



&#x20;   *Very few restaurants had extremely low or extremely high ratings.*



***Interpretation***



&#x20;   *Most restaurants provide satisfactory dining experiences.*



***Business Insight***



&#x20;   *Customer expectations in Chennai are relatively high, making it difficult for restaurants to maintain exceptional ratings.*



###### ***5. Delivery Rating Analysis***



&#x20;   *Delivery ratings were analyzed separately.*



***Observation***



&#x20;   *Delivery ratings were generally higher than dining ratings for many restaurants.*



***Interpretation***



&#x20;   *Online food delivery services have become a critical success factor for restaurants.*



***Business Insight***



&#x20;   *Restaurants with efficient delivery systems are more likely to attract customer engagement and repeat orders.*



###### ***6. Price vs Dining Rating Analysis***



&#x20;    *A scatterplot was used to study the relationship between pricing and dining ratings.*



***Observation***



&#x20;    *No strong positive relationship was found between expensive pricing and higher ratings.*



&#x20;    *Some low-cost restaurants achieved excellent customer ratings.*



***Interpretation***



&#x20;    *Higher pricing alone does not guarantee customer satisfaction.*



***Business Insight***



&#x20;    *Food quality, service experience, and consistency are more important than premium pricing.*



###### ***7. Cuisine vs Average Rating Analysis***



&#x20;    *A barplot was used to compare average ratings across cuisines.*

&#x20;

***Observation***



&#x20;    *Certain cuisines consistently maintained higher ratings than others.*



***Interpretation***



&#x20;    *Customer satisfaction varies depending on cuisine quality and popularity.*



***Business Insight***



&#x20;    *Restaurants specializing in highly rated cuisines may gain competitive advantages in customer retention.*

###### 

###### ***8. Cuisine Pricing Analysis***



&#x20;    *A boxplot was used to analyze pricing variation among cuisines.*



***Observation***



*Certain cuisines showed:*



* *higher median pricing*
* *wider price ranges*
* *more pricing outliers*
* *Interpretation*



*Some cuisine categories target premium customer segments while others focus on affordability.*



***Business Insight***



&#x20;    *Restaurants can strategically position themselves as:*



* *budget-friendly*
* *premium dining*
* *family-oriented*
* *luxury brands*



###### ***9. Correlation Analysis***



&#x20;    *A heatmap was used to study correlations between numerical variables.*



***Observation***



&#x20;    *A positive relationship was observed between:*



* *review counts*
* *customer ratings*



*Restaurants with higher visibility and engagement generally received better ratings.*



***Interpretation***



&#x20;    *Customer interaction strongly influences restaurant popularity.*



***Business Insight***



&#x20;    *Maintaining customer engagement and online presence is important for restaurant growth.*



***Key Findings***



*The major findings from the analysis are:*



1. *Chennai restaurant businesses are heavily concentrated in urban commercial locations.*
2. *South Indian cuisine remains dominant, but fast food and Chinese cuisine also have high demand.*
3. *Most customers prefer affordable and mid-range restaurants.*
4. *Delivery services significantly influence restaurant popularity.*
5. *Premium pricing does not guarantee better customer ratings.*
6. *Review counts and customer engagement strongly impact restaurant visibility.*
7. *Customer satisfaction depends more on service quality and consistency than pricing.*
8. *Challenges Faced During Analysis*



*Several challenges were encountered during the project:*



1. *Missing rating values*
2. *Mixed data types*
3. *Inconsistent cuisine formatting*
4. *Duplicate entries*
5. *Multiple cuisines within single rows*



*These issues were resolved through data preprocessing and cleaning techniques.*



###### ***Conclusion***



&#x20;    *The Zomato Chennai restaurant dataset provides valuable insights into customer preferences, restaurant competition, pricing strategies, and delivery trends within Chennai’s food industry.*



&#x20;    *The analysis clearly shows that affordability, service quality, customer engagement, and delivery performance play a major role in restaurant success. While premium restaurants exist, the majority of customers prefer reasonably priced restaurants with consistent food quality and reliable delivery services.*



&#x20;    *Data visualization techniques using Seaborn and Matplotlib helped uncover meaningful patterns and relationships within the dataset. The project demonstrates how analytical methods can support business decision-making in the restaurant industry.*



&#x20;    *Overall, this analysis highlights the growing importance of data-driven strategies in understanding customer behavior and improving restaurant performance.*























































































































































