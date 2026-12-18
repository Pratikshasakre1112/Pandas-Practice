```python
import pandas as pd
print(pd.__version__)
```

    3.0.5
    


```python
#How to create a basic Pandas Series.
import pandas as pd
data=[10,20,30,40,50]
series=pd.Series(data)
print(series)
```

    0    10
    1    20
    2    30
    3    40
    4    50
    dtype: int64
    


```python
#Real-life example of a pandas Series
import pandas as pd
months=["January","February","March","April","May","june","July","August","September","october","November","December"]
sales_data=[12000,13500,14200,12800,14000,15500,16200,15800,16500,17800,18500,17200]
#Create a pandas Series with months as the index
sales_series=pd.Series(sales_data,index=months,name="Monthly Sales")
print(sales_series)
```

    January      12000
    February     13500
    March        14200
    April        12800
    May          14000
    june         15500
    July         16200
    August       15800
    September    16500
    october      17800
    November     18500
    December     17200
    Name: Monthly Sales, dtype: int64
    


```python
#How to create DataFrame
import pandas as pd
data={
    "Student_id":[101,102,103,104],
    "FName":["Alice","Bob","Charlie","David"],
    "Age":[30,35,40,45],
}
df=pd.DataFrame(data)
print(df)
```

       Student_id    FName  Age
    0         101    Alice   30
    1         102      Bob   35
    2         103  Charlie   40
    3         104    David   45
    


```python
#Adding a new column
df["Gender"]=["Female","Male","Male","Female"]
print(df)
```

       Student_id    FName  Age  Gender
    0         101    Alice   30  Female
    1         102      Bob   35    Male
    2         103  Charlie   40    Male
    3         104    David   45  Female
    


```python
#Adding Multiple Columns
new_columns={
    "City":["New York", "Los Angeles", "Chicago", "Houston"],
    "Marks":[44,66,78,80],
    "Result":["Fail","Pass","Pass","Pass"]
}
df["City"]=new_columns["City"]
df["Marks"]=new_columns["Marks"]
df["Result"]=new_columns["Result"]
print(df)
```

       Student_id    FName  Age  Gender         City Result  Marks
    0         101    Alice   30  Female     New York   Fail     44
    1         102      Bob   35    Male  Los Angeles   Pass     66
    2         103  Charlie   40    Male      Chicago   Pass     78
    3         104    David   45  Female      Houston   Pass     80
    


```python
#Adding a column at a specific index

new_column=["Johnson","Smith","Brown","wilson"]
column_name="LName"
insert_index=2
df.insert(insert_index,column_name,new_column)
print(df)
```

       Student_id    FName    LName  Age  Gender         City Result  Marks
    0         101    Alice  Johnson   30  Female     New York   Fail     44
    1         102      Bob    Smith   35    Male  Los Angeles   Pass     66
    2         103  Charlie    Brown   40    Male      Chicago   Pass     78
    3         104    David   wilson   45  Female      Houston   Pass     80
    


```python
#DataFrame
import pandas as pd
data={
    "FName":["Alice","Bob","Charlie","David"],
    "LName":["Johnson","Smith","Brown","wilson"],
    "Age":[30,35,40,45]
}
df=pd.DataFrame(data)
print(df)
```

         FName    LName  Age
    0    Alice  Johnson   30
    1      Bob    Smith   35
    2  Charlie    Brown   40
    3    David   wilson   45
    


```python
#Adding a row at the end of the DataFrame
new_row=pd.DataFrame([{"FName":"Eva","LName":"Smith","Age":24}])
df=pd.concat([df,new_row],ignore_index=True)
print(df)
```

         FName    LName  Age
    0    Alice  Johnson   30
    1      Bob    Smith   35
    2  Charlie    Brown   40
    3    David   wilson   45
    4      Eva    Smith   24
    


```python
#Adding a multiple at the end of the DataFrame
new_rows=pd.DataFrame([
{"FName": "Ana", "LName":"Shah","Age":24},
{"FName": "Frank","LName":"Johnson","Age":32},
{"FName": 'Grace',"LName":"Brown","Age":29}
])
df=pd.concat([df,new_rows],ignore_index=True)
print(df)
```

         FName    LName  Age
    0    Alice  Johnson   30
    1      Bob    Smith   35
    2  Charlie    Brown   40
    3    David   wilson   45
    4      Eva    Smith   24
    5      Ana     Shah   24
    6    Frank  Johnson   32
    7    Grace    Brown   29
    


```python
#Adding a row at a specific index
new_row={"FName":"Piuu","LName":"Thakre","Age":20}
insert_index = 1.5 
df.loc[insert_index]=new_row
df = df.sort_index().reset_index(drop=True)
print(df)
```

         FName    LName  Age
    0    Alice  Johnson   30
    1      Bob    Smith   35
    2     Piuu   Thakre   20
    3  Charlie    Brown   40
    4    David   wilson   45
    5      Eva    Smith   24
    6      Ana     Shah   24
    7    Frank  Johnson   32
    8    Grace    Brown   29
    


```python

```
