# INTRODUCTION

This assessment is part of the selection procedure for the Junior B2C Analyst vacancy and will help us to get an insight in your way of working and thinking and your level of technical and tooling skills.

Therefore we don’t expect you to do the cases flawless, with a perfect presentation. It’s not a big issue if you make a mistake, but it’s important that you take us along in your line of thoughts. By doing this assessment we get a better understanding of your level of hard & soft skills and where you can improve. This will help to select the best fitting person for our team.

# CASE

The case is within the marketing field where we are not looking for creatively designed campaigns, but a fact-based advice with regards to which groups to focus on.

For the online retailer ProjectV an intern already grouped the customer base into different RFM segments. It’s up to you to get insights from the different groups and determine which groups we should focus on and how to increase the customer value of these groups. We ask you to present your results; the way you present it to us is up to your own choice. Remember that your reasoning is most important.

# PROJECTV – RFM ANALYSIS

ProjectV is an online store and have been selling their household products for five years. The market is challenging due to many other discount stores (like Blokker, Xenos, Action), foreign webshops (like AliExpress) and other shops expanding their assortment in order to stay competitive.

Although there are many competitors, ProjectV has a good reputation and a stable customer base. ProjectV’s unique selling point is their supply chain management so that it will be possible to deliver fast. Furthermore, ProjectV offers high discounts which attracts customers.

Although the market is highly competitive and it is very difficult to attract new customers, the CEO wants to increase the turnover by 5%. Management has agreed that the increase in turnover should be realized within the current customer base and they are looking for possibilities how this can be accomplished.

In order to make a plan how to increase the turnover within the current customer base, the marketing director asked the intern to perform an RFM analysis (Recency, Frequency, Monetary Value). The intern collected the transactional data, cleaned the data set and made the RFM classification based on all transactions of last 2 years. The marketing director believes that this analysis could be very interesting to increase the customer value of ProjectV customers.

You promised the marketing director to have a look at the analysis and, based on your findings to give advice on how to increase the customer value by targeting different subgroups.

## Some instructions for you:

1. Use the RFM variables and other variables to explore the data set.
2. Choose one or two subgroups in which you see potential for marketing campaigns.
3. Come up with an idea for a target marketing campaign for each subgroup (remember what you want to achieve).
4. Present your results in such a way that you can fact based describe the characteristics of the sub groups (among others number of customers, value of orders, recency of last purchase and characteristics essential for the RFM classification) and advise on how the marketing director could use these groups in a targeted marketing campaign which contributes to the goal.

You will present your findings, advice and way of working to the marketing director and an analyst of ProjectV.

## Extra information

- ProjectV is constantly expanding their assortment. At this moment they have the following departments: Cooking & Dining, Home Decoration, Gardening, Cleaning, Appliance, Personal Care. Since 2 months they expanded with the department Toys
- ProjectV has an online store and a shopping app, but no physical store
- The email addresses of all customers are known and there is an opt-in for a part of the customer base for the monthly subscription
- ProjectV invested heavily last year in the app for optimizing the customer journey and adding extra features (review community, wish list etc.)
- Recently, ProjectV started with a premium membership. For a fixed amount per year customers will get unlimited free shipment for all their orders and returns. Furthermore, the premium customers will have exclusively access to buy first before the sale period start (twice a year)

## Data description

The intern gathered and processed all the data for the RFM. In BigQuery you will find 3 data sets with relevant information about customers. Plesae find below the data description of these 3 data sets:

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
