# Diwali_sale_Analysis
I performed basic Exploratory data analysis for uderstanding the crux of data.


import pandas as pd
import numpy as np
import seaborn as sns
import matplotlib.pyplot as  plt
Diwali_sale = pd.read_csv(r"C:\Users\user\Downloads\Diwali Sales Data.csv",encoding='latin1')
Diwali_sale.drop(columns =[ "Status","unnamed1"],inplace = True)
Diwali_sale.head()
User_ID	Cust_name	Product_ID	Gender	Age Group	Age	Marital_Status	State	Zone	Occupation	Product_Category	Orders	Amount
0	1002903	Sanskriti	P00125942	F	26-35	28	0	Maharashtra	Western	Healthcare	Auto	1	23952.0
1	1000732	Kartik	P00110942	F	26-35	35	1	Andhra Pradesh	Southern	Govt	Auto	3	23934.0
2	1001990	Bindu	P00118542	F	26-35	35	1	Uttar Pradesh	Central	Automobile	Auto	3	23924.0
3	1001425	Sudevi	P00237842	M	0-17	16	0	Karnataka	Southern	Construction	Auto	2	23912.0
4	1000588	Joni	P00057942	M	26-35	28	1	Gujarat	Western	Food Processing	Auto	2	23877.0
Diwali_sale.info()
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 11251 entries, 0 to 11250
Data columns (total 13 columns):
 #   Column            Non-Null Count  Dtype  
---  ------            --------------  -----  
 0   User_ID           11251 non-null  int64  
 1   Cust_name         11251 non-null  object 
 2   Product_ID        11251 non-null  object 
 3   Gender            11251 non-null  object 
 4   Age Group         11251 non-null  object 
 5   Age               11251 non-null  int64  
 6   Marital_Status    11251 non-null  int64  
 7   State             11251 non-null  object 
 8   Zone              11251 non-null  object 
 9   Occupation        11251 non-null  object 
 10  Product_Category  11251 non-null  object 
 11  Orders            11251 non-null  int64  
 12  Amount            11239 non-null  float64
dtypes: float64(1), int64(4), object(8)
memory usage: 1.1+ MB
Diwali_sale.columns = Diwali_sale.columns.str.replace(" ","_")
Diwali_sale.columns = Diwali_sale.columns.str.lower()
Diwali_sale.head()
user_id	cust_name	product_id	gender	age_group	age	marital_status	state	zone	occupation	product_category	orders	amount
0	1002903	Sanskriti	P00125942	F	26-35	28	0	Maharashtra	Western	Healthcare	Auto	1	23952.0
1	1000732	Kartik	P00110942	F	26-35	35	1	Andhra Pradesh	Southern	Govt	Auto	3	23934.0
2	1001990	Bindu	P00118542	F	26-35	35	1	Uttar Pradesh	Central	Automobile	Auto	3	23924.0
3	1001425	Sudevi	P00237842	M	0-17	16	0	Karnataka	Southern	Construction	Auto	2	23912.0
4	1000588	Joni	P00057942	M	26-35	28	1	Gujarat	Western	Food Processing	Auto	2	23877.0
Diwali_sale.shape  # To check rows and columns
(11251, 13)
round(Diwali_sale.describe(include = "number"))
user_id	age	marital_status	orders	amount
count	11251.0	11251.0	11251.0	11251.0	11239.0
mean	1003004.0	35.0	0.0	2.0	9454.0
std	1716.0	13.0	0.0	1.0	5222.0
min	1000001.0	12.0	0.0	1.0	188.0
25%	1001492.0	27.0	0.0	2.0	5443.0
50%	1003065.0	33.0	0.0	2.0	8109.0
75%	1004430.0	43.0	1.0	3.0	12675.0
max	1006040.0	92.0	1.0	4.0	23952.0
Diwali_sale.isnull().sum()
user_id              0
cust_name            0
product_id           0
gender               0
age_group            0
age                  0
marital_status       0
state                0
zone                 0
occupation           0
product_category     0
orders               0
amount              12
dtype: int64
Diwali_sale.dropna(inplace = True)
Diwali_sale.isnull().sum()
user_id             0
cust_name           0
product_id          0
gender              0
age_group           0
age                 0
marital_status      0
state               0
zone                0
occupation          0
product_category    0
orders              0
amount              0
dtype: int64
Diwali_sale.head()
user_id	cust_name	product_id	gender	age_group	age	marital_status	state	zone	occupation	product_category	orders	amount
0	1002903	Sanskriti	P00125942	F	26-35	28	0	Maharashtra	Western	Healthcare	Auto	1	23952.0
1	1000732	Kartik	P00110942	F	26-35	35	1	Andhra Pradesh	Southern	Govt	Auto	3	23934.0
2	1001990	Bindu	P00118542	F	26-35	35	1	Uttar Pradesh	Central	Automobile	Auto	3	23924.0
3	1001425	Sudevi	P00237842	M	0-17	16	0	Karnataka	Southern	Construction	Auto	2	23912.0
4	1000588	Joni	P00057942	M	26-35	28	1	Gujarat	Western	Food Processing	Auto	2	23877.0
Diwali_sale["marital_status"] = Diwali_sale["marital_status"].replace({0:"Unmarried",1:"Married"})
Diwali_sale.head(2)
user_id	cust_name	product_id	gender	age_group	age	marital_status	state	zone	occupation	product_category	orders	amount
0	1002903	Sanskriti	P00125942	F	26-35	28	Unmarried	Maharashtra	Western	Healthcare	Auto	1	23952.0
1	1000732	Kartik	P00110942	F	26-35	35	Married	Andhra Pradesh	Southern	Govt	Auto	3	23934.0
Exploratory Data Analysis-- Basic
plt.figure(figsize=(8,5))
plt.title("Total_order by Gender")
gen = sns.countplot(data = Diwali_sale,x = "gender",hue = "gender")
for i in gen.containers:
    gen.bar_label(i)

# out of  Total order, Female has  ordered highest. so it reflected to the sale amount also.
gender_amount = Diwali_sale.groupby("gender")["amount"].sum().reset_index()   
plt.figure(figsize=(8,6))
plt.title("Gender Wise sale Distribution")
plt.xlabel("Gender")
plt.ylabel("Amount")
gen_2 = sns.barplot(gender_amount,x = "gender",y = "amount",hue = "gender")
for i in gen_2.containers:
    gen_2.bar_label(i)

plt.show()

From above analysis purchasing power of female is higher, so the order also high compare to male.
Diwali_sale["amount"].sum()
106249132.43
marital_amount = Diwali_sale.groupby(["marital_status","gender"])["amount"].sum().reset_index()   
sns.barplot(data = marital_amount,x = "marital_status",y = "amount",hue = "gender")

plt.title("Total_Sales by Marital_status")
Text(0.5, 1.0, 'Total_Sales by Marital_status')

# unmarried customer has the higher the sale.
plt.figure(figsize=(7,5))
plt.title("age_group distribution by gender")
age_ = sns.countplot(data = Diwali_sale, x = "age_group",hue = "gender")

for i in age_.containers:
    age_.bar_label(i)
    

age_grp = Diwali_sale.groupby(["age_group","gender"])["amount"].sum().sort_values(ascending =False).reset_index()

plt.figure(figsize = (7,5))
plt.title("Total_Sale by gender in age_group")
sns.barplot(data = age_grp,x = "age_group",y = "amount",hue = "gender")
plt.show()

Diwali_sale["product_category"].unique()
array(['Auto', 'Hand & Power Tools', 'Stationery', 'Tupperware',
       'Footwear & Shoes', 'Furniture', 'Food', 'Games & Toys',
       'Sports Products', 'Books', 'Electronics & Gadgets', 'Decor',
       'Clothing & Apparel', 'Beauty', 'Household items', 'Pet Care',
       'Veterinary', 'Office'], dtype=object)
product_category_orders = Diwali_sale.groupby("product_category")["orders"].sum().reset_index()
plt.figure(figsize=(30,15))
plt.title("Total_order by Product_category",fontsize = 25)
plt.xlabel("product_category",fontsize = 25)
plt.ylabel("orders",fontsize = 25)
pc = sns.barplot(data = product_category_orders,x = "product_category",y = "orders",color = 'b',palette = "viridis")
plt.xticks(fontsize=24)
plt.yticks(fontsize=24)
plt.xticks(rotation = 90)
plt.show()
C:\Users\user\AppData\Local\Temp\ipykernel_2284\3786124000.py:6: FutureWarning: 

Passing `palette` without assigning `hue` is deprecated and will be removed in v0.14.0. Assign the `x` variable to `hue` and set `legend=False` for the same effect.

  pc = sns.barplot(data = product_category_orders,x = "product_category",y = "orders",color = 'b',palette = "viridis")

# Clothing and Apparel has the highest order placed by customer---followed by food and Electronic& gadgets
 
product_category_sale = Diwali_sale.groupby("product_category")["amount"].sum().reset_index()
plt.figure(figsize=(30,15))
plt.title("Total_sale by Product_category",fontsize = 25)
# plt.xlabel("product_category",fontsize = 25)
# plt.ylabel("amount",fontsize = 25)
pc = sns.barplot(data = product_category_sale,x = "product_category",y = "amount",palette = "viridis")
plt.xticks(fontsize=24)
plt.yticks(fontsize=24)
plt.xticks(rotation = 90)
plt.show()
C:\Users\user\AppData\Local\Temp\ipykernel_2284\3544508899.py:6: FutureWarning: 

Passing `palette` without assigning `hue` is deprecated and will be removed in v0.14.0. Assign the `x` variable to `hue` and set `legend=False` for the same effect.

  pc = sns.barplot(data = product_category_sale,x = "product_category",y = "amount",palette = "viridis")

# From the above analysis of Product_category --- we can say that Clothing and apparel has the highest order placed product.but in terms of highest 
# is Food because high selling value compare to clothing and apparel.
Diwali_sale.head(1)
user_id	cust_name	product_id	gender	age_group	age	marital_status	state	zone	occupation	product_category	orders	amount
0	1002903	Sanskriti	P00125942	F	26-35	28	Unmarried	Maharashtra	Western	Healthcare	Auto	1	23952.0
state_wise_sale = Diwali_sale.groupby("state")["amount"].sum().sort_values(ascending =False).reset_index()
plt.figure(figsize =(27,7))
plt.title("State wise Sale Distribution",fontsize = 25)
plt.xlabel("Sales",fontsize = 30)
plt.ylabel("State",fontsize =30)
sns.barplot(data = state_wise_sale,x ="state",y ="amount",color = "purple")
plt.xticks(rotation = 90)
plt.xticks(fontsize = 25)
plt.yticks(fontsize = 25)
(array([       0.,  2500000.,  5000000.,  7500000., 10000000., 12500000.,
        15000000., 17500000., 20000000., 22500000.]),
 [Text(0, 0.0, '0.00'),
  Text(0, 2500000.0, '0.25'),
  Text(0, 5000000.0, '0.50'),
  Text(0, 7500000.0, '0.75'),
  Text(0, 10000000.0, '1.00'),
  Text(0, 12500000.0, '1.25'),
  Text(0, 15000000.0, '1.50'),
  Text(0, 17500000.0, '1.75'),
  Text(0, 20000000.0, '2.00'),
  Text(0, 22500000.0, '2.25')])

Diwali_sale
user_id	cust_name	product_id	gender	age_group	age	marital_status	state	zone	occupation	product_category	orders	amount
0	1002903	Sanskriti	P00125942	F	26-35	28	Unmarried	Maharashtra	Western	Healthcare	Auto	1	23952.0
1	1000732	Kartik	P00110942	F	26-35	35	Married	Andhra Pradesh	Southern	Govt	Auto	3	23934.0
2	1001990	Bindu	P00118542	F	26-35	35	Married	Uttar Pradesh	Central	Automobile	Auto	3	23924.0
3	1001425	Sudevi	P00237842	M	0-17	16	Unmarried	Karnataka	Southern	Construction	Auto	2	23912.0
4	1000588	Joni	P00057942	M	26-35	28	Married	Gujarat	Western	Food Processing	Auto	2	23877.0
...	...	...	...	...	...	...	...	...	...	...	...	...	...
11246	1000695	Manning	P00296942	M	18-25	19	Married	Maharashtra	Western	Chemical	Office	4	370.0
11247	1004089	Reichenbach	P00171342	M	26-35	33	Unmarried	Haryana	Northern	Healthcare	Veterinary	3	367.0
11248	1001209	Oshin	P00201342	F	36-45	40	Unmarried	Madhya Pradesh	Central	Textile	Office	4	213.0
11249	1004023	Noonan	P00059442	M	36-45	37	Unmarried	Karnataka	Southern	Agriculture	Office	3	206.0
11250	1002744	Brumley	P00281742	F	18-25	19	Unmarried	Maharashtra	Western	Healthcare	Office	3	188.0
11251 rows × 13 columns

pivot_table = Diwali_sale.pivot_table(index = "age_group",values = "amount",columns = "marital_status",aggfunc = "sum",sort = False)
pivot_table
marital_status	Unmarried	Married
age_group		
26-35	25008749.95	17604693.99
0-17	1655299.00	1044354.00
18-25	9781617.00	7459115.00
55+	2451998.00	1628989.00
46-50	5472555.00	3735289.00
51-55	4884765.00	3376712.00
36-45	12870402.49	9274593.00
zones = Diwali_sale.groupby("zone")["amount"].sum().sort_values(ascending = False).reset_index()

plt.figure(figsize=(25,6))
plt.title("Zone wise Sale",fontsize = 25)
plt.xlabel = "Zone"
plt.ylabel = "Total_Sale"
sns.barplot(data = zones,x = "amount",y = "zone",orient = "h",color = "purple")
plt.xticks(fontsize = 15)
plt.yticks(fontsize = 15)
([0, 1, 2, 3, 4],
 [Text(0, 0, 'Central'),
  Text(0, 1, 'Southern'),
  Text(0, 2, 'Western'),
  Text(0, 3, 'Northern'),
  Text(0, 4, 'Eastern')])

customer_top_10 = Diwali_sale.groupby("cust_name")["amount"].sum().sort_values(ascending = False).head(10).reset_index()

plt.figure(figsize = (8,8))
plt.title("Top 10 customer by Total_Sale")
sns.barplot(data = customer_top_10,x = "cust_name",y = "amount")
plt.show()

product_top_10 = Diwali_sale.groupby("product_id")["amount"].sum().sort_values(ascending = False).head(10).reset_index()

plt.figure(figsize = (12,8))
plt.title("Top 10 product by Total_Sale")
sns.barplot(data = product_top_10,x = "product_id",y = "amount")
plt.show()

# Conclusion ----  1.Central region has the highest sale 
                   2.product p00265242 -- has the highest 
                   3.Vishakha  --- is Top customer.
                   4.Uttar pradesh made highest sale,followed by maharashtra.
                   5.Female has high purchase power and also highest orders (26-35).
                   6.umarried male and  female has high purchasing power.
