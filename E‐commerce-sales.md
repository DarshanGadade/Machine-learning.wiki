import numpy as np  
import pandas as pd  
import matplotlib.pyplot as plt  

" Generate random data for e-commerce sales and advertising costs"  
np.random.seed(0)  
months = ["Jan", "Feb", "Mar", "Apr", "May", "Jun", "Jul", "Aug", "Sep", "Oct", "Nov", "Dec"]  
sales = np.random.randint(8000, 20000, 12)  
ad_costs = np.random.randint(1500, 3500, 12)  

"Create a Pandas DataFrame"  
data = pd.DataFrame({'Month': months, 'E-Commerce Sales ($)': sales, 'Advertising Costs ($)': ad_costs})  

"  Print the dataset"  
print(data)   

" Create a scatter plot to visualize the relationship"  
plt.figure(figsize=(10, 6))  
plt.scatter(data['Advertising Costs ($)'], data['E-Commerce Sales ($)'], c='b', label='Data Points')  
plt.xlabel('Advertising Costs ($)')  
plt.ylabel('E-Commerce Sales ($)')  
plt.title('Relationship Between Monthly E-Commerce Sales and Advertising Costs')  
plt.grid(True)  

"Show the plot"  
plt.show()  

"Output"  
|S.No| Month|  E-Commerce Sales ($)|  Advertising Costs ($)|
|____|______|______________________|_______________________|
0    Jan                 10732                   3010
1    Feb                 18799                   2051
2    Mar                 17845                   1587
3    Apr                 11264                   1674
4    May                 12859                   3124
5    Jun                 17225                   2349
6    Jul                 15891                   3201
7    Aug                 12373                   2037
8    Sep                 13874                   2345
9    Oct                 14744                   1572
10   Nov                 11468                   2277
11   Dec                  8705                   3440
