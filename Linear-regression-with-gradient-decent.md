import numpy as np  
import pandas as pd  
import matplotlib as plt  
data = pd.read_csv('/kaggle/input/auto-insurance-in-sweden/swedish_insurance.csv')  
data.head()  
data.shape  
data. isnull().sum()  
X = data['X'].values  
Y = data['Y'].values  
X.shape  
X = X.T  
"Hypothesis/predictions"  
def compute_Hypothesis(params,X)  
predictions = np.matmul(X,errors)  
return predictions  

"compute error(MSE/cost/loss)"  
def compute_cost(predictions,actual)  
   m = len(actual)  
   errors = predictions - actual  
   sqaured_error = errors*errors  
   mse = np.sum(squared_errors)/(2*m)  
   return mse  

def gradient_descent()  
    actual = Y  
    costs = []  
    params = np.zeros(X.shape[0])  
    m = len(actual)  
for i in range(iterations)  
    predictions = compute_hypothesis(params,X)  
    errors = predictions - actual  
    cost.append (compute_cost(predictions,actual))  
    gradient = (1/m)*np,matmul(X,errors)  
    params = params - (learning_rate*gradients)  
    
return params,costs  