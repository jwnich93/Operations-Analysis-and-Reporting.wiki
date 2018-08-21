Harold Daniels has made an initial request.

See the link for the project: https://github.com/jwnich93/Operations-Analysis-and-Reporting/issues/2 

See the file for viewing the queries: https://github.com/jwnich93/Operations-Analysis-and-Reporting/blob/master/Porter_Analysis.ipynb 

### Preliminary Planning Steps

### ETL Process for SYS2 Data
import pandas as pd
import sqlalchemy
from sqlalchemy import create_engine


### SQL LITE CONNECTION
disk_engine = create_engine('sqlite:///U:/REPORTING AND ANALYSIS/SYS2.db')

### ETL Process for SYS2 Data

read_query = pd.read_csv('C:\\Users\ypv0rfh\Desktop\FILES\DATA\SYS2/2018_08_04_WeeklySys2.csv', dtype=object) #read csv file into memory

read_query2 = read_query.set_index('RRDD') # set index (just for data)

read_query2.to_sql('SYS2',disk_engine,if_exists='append') # send data to sql database


### Database Connection

### Query

### Output