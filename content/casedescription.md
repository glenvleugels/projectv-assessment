# INTRODUCTION

This assessment is part of the selection procedure for the Mass Market Analyst position. It will help us gain insight into your way of working, thinking, and your level of technical and tooling skills

Given the limited time, we understand that your analysis may not be exhaustive. Focus on the most relevant insights, explain your reasoning, and provide a data-driven recommendation.

# CASE

The case is within the marketing field where we are not looking for creatively designed campaigns, but a fact-based advice with regards to which groups to focus on.

For the online retailer ProjectV an intern already grouped the customer base into different RFM segments. Your task is to explore these segments, identify which groups ProjectV should focus on, and recommend how to increase their customer value. Present your findings in a format of your choice. Remember that your reasoning is most important.

# PRESENT YOUR RESULTS – ROLE-PLAY 
You have 90 minutes to work on the case. At the end of the case, you will present your findings in a role-play. You have 20 minutes to present your findings. 

You will be assessed on:
•	Soft Skills: Communication skills | Flexibility & Creativity | Presentation skills 
•	Analytics skills: Dealing with data | (statistical) Methods & Techniques 
•	Solution skills: Problem analysis | Customer focus | Results-oriented
 

# PROJECTV – RFM ANALYSIS

ProjectV is an online retailer that has been selling household products for five years. The market is highly competitive, with discount retailers such as Blokker, Xenos, and Action, international online stores such as AliExpress, and other retailers expanding their product ranges to remain competitive.

Although there are many competitors, ProjectV has a good reputation and a stable customer base. ProjectV’s unique selling point is its supply chain, which enables fast delivery. ProjectV also attracts customers with high discounts.

Although the market is highly competitive and it is very difficult to attract new customers, the CEO wants to increase the turnover by 5%. Management has agreed that this growth should come from existing customers and they are looking for ways how to achieve this.

To support this goal, the marketing director asked an intern to conduct an RFM analysis (Recency, Frequency, Monetary Value). The intern collected the transactional data, cleaned the data set and made the RFM classification based on all transactions of last two years. The marketing director believes the analysis could provide useful insights into how to increase customer value of ProjectV customers.

You promised the marketing director to have a look at the analysis and, based on your findings, to give advice on how to increase the customer value by targeting different subgroups.

## Some instructions for you:

1. Use the RFM variables and other variables to explore the customer base. 
2. Select one or two subgroups with potential for targeted marketing campaigns.
3. Come up with an idea for a targeted marketing campaign for each subgroup (remember what you want to achieve). 
4. Present your results in such a way that you can fact-based describe the characteristics of the sub groups (among others number of customers, value of orders, recency of last purchase and characteristics essential for the RFM classification). Recommend how the marketing director could target these segments to help achieve the revenue growth goal.

You will present your findings, recommendations, and approach to the marketing director and an analyst from ProjectV.

## Additional information

- ProjectV is constantly expanding their assortment. At this moment they have the following departments: Cooking & Dining, Home Decoration, Gardening, Cleaning, Appliance, Personal Care. Since 2 months they expanded with the department Toys.
- ProjectV has an online store and a shopping app, but no physical store.
- The email addresses of all customers are known and there is an opt-in for a part of the customer base for the monthly newsletter. 
- ProjectV invested heavily last year in the app for optimizing the customer journey and adding extra features (review community, wish list etc.)
- Recently, ProjectV launched premium membership. For a fixed annual fee, customers receive unlimited free shipping and returns on all orders. They also get exclusive early access to the sale, which takes place twice a year.

## ICE
If you encounter any difficulties, please contact us:
- Charlotte 	06-25051370
- Wilko   	    06-15489506

## DATA

## JupyterLite
The intern has collected and prepared the data for the RFM analysis. You can access the datasets containing relevant customer information in JupyterLite: https://glenvleugels.github.io/projectv-assessment/lab/.

The notebook runs entirely in your browser, and no data is stored on the server. At the end of the assessment, download your notebook and send all relevant documents to Charlotte (charlotte.lems@vodafoneziggo.com).

## Data description 
Please find below the data description of these three data sets:

### ProjectV_customerdata

<div style="display: inline-block; text-align: left;">

| VARIABLE | TYPE | DESCRIPTION |
| --- | --- | --- |
| Customer_id | int | Unique customer_id |
| Name | string | Customer Name |
| Street | string | Invoice address |
| Housenumber | string | Invoice address |
| ZIP_code | string | Invoice address |
| City | string | Invoice address |
| Gender | M/F/U | Gender filled in in account |
| Opt_in | 0/1 | Commerical Opt in for monthly newsletter |
| Age | int | Age filled in account |
| Current_record | 0/1 | Actual records |

</div>

### ProjectV_aggTransactions

<div style="display: inline-block; text-align: left;">

| VARIABLE | TYPE | DESCRIPTION |
| --- | --- | --- |
| Customer_id | int | Unique customer_id |
| NumberofWeeks | Int | Number of weeks since last order |
| Payment | Ideal/paypal/creditcard | Most used payment method |
| Indication_Mobile | Y/N | Last order done at mobile app |
| NumberDepartments | int | Total number of departments a customer has ordered items from |
| OrderValue | decimal | Average value of orders in last 2 years, minus returns |
| premium_member | Y/N | Is customer a Premium Member |
| NumberOfOrders | int | Number of Orders in last 2 years |

</div>

### ProjectV_RFMscores

<div style="display: inline-block; text-align: left;">

| VARIABLE | TYPE | DESCRIPTION |
| --- | --- | --- |
| Customer_id | int | Unique customer_id |
| R | int | R – group |
| F | int | F – group |
| M | int | M – group |

</div>

We recommend using the three datasets provided above as the starting point for your analysis. If preparing the data in Python takes too long, you may use the pre-combined dataset to leave sufficient time for analysis and recommendations.

### ProjectV_combined_data 

<div style="display: inline-block; text-align: left;">

| VARIABLE | TYPE | DESCRIPTION |
| --- | --- | --- |
| Customer_id | int | Unique customer ID |
| Name | string | Customer name |
| Street | string | Invoice address: street |
| Housenumber | string | Invoice address: house number |
| ZIP_code | string | Invoice address: ZIP code |
| City | string | Invoice address: city |
| Gender | M/F/U | Gender as filled in account |
| Opt_in | 0/1 | Commercial opt-in for monthly newsletter |
| Age | int | Age as filled in account |
| Current_record | Y/N | Actual records |
| R | 1/2/3 | Recency group (RFM) |
| F | 1/2/3 | Frequency group (RFM) |
| M | 1/2/3 | Monetary value group (RFM) |
| NumberofWeeks | int | Number of weeks since last order |
| Payment | ideal/paypal/creditcard | Most used payment method |
| Indication_Mobile | Y/N | Last order placed via mobile app |
| NumberDepartments | int | Total number of departments a customer ordered from |
| OrderValue | decimal | Average value of orders in last 2 years, minus returns|
| premium_member | Y/N | Is the customer a Premium Member |
| NumberOfOrders | int | Number of orders in last 2 years |

</div>
