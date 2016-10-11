Sagitta's tutorial wants help you to know the basic operations to find and downlaoad the files you need.

#First look
The basic operations are:  
1- python Sagitta.py config [-field value]*  (field can be 'user', 'passwd', 'host', 'db', 'table' and 'path')   
2- python Sagitta.py find [-field value]*    (field are all database fields)   
3- python Sagitta.py selectrow [number-row]* (select the dataset you need)   
4- python Sagitta.py download                (download the selected files)   
5- python Sagitta.py open                    (open the file.nc into download path, default path is /sagitta's path/Download)     
  
#Focus
### 1- Configuration info
To access with your database, sagitta needs know user-id, password, host, database and table to work correctly,
then you must use the 'config' operation using the right fields you want set.
For example, I want set user, db and table:   

      python Sagitta.py config -user mdcx000 -db medcordex -table MEDCORDEX  

to have confirm of that try:   

      python Sagitta.py getconfig  

to see all database access info.

### 2- Find a file.nc, it's easy   
First of find operation description, I want introduce you the 'describe' operation.If you try:   
   
      python Sagitta.py describe
   
you'll see all database fields, if you need or not remember any field value, for example the values of VariableName, then execute this:   

      python Sagitta.py describe VariableName   
   
If I need the files with tas as variableName and 3hr as Frequency then I'll use the 'find' operation in this way:   

      python Sagitta.py find -VariableName tas -Frequency 3hr

I can use also the alias of fields, for example i can change 'VariableName' with 'v' or 'Frequency' with 'f'.
All alias are into file 'alias.txt'. You can add other field or alias, to know how click at this [link]().
then I'll see a table like this:    


[![find_operation.png](https://s20.postimg.org/cn52d3sy5/find_operation.png)](https://postimg.org/image/69fz9uo21/)

    
The result say me how many files were found and how much are the size for all found datasets.   
In the left side it's reported the row for any datasets.    
One row for one dataset.    
### 3- Select the datasets you want
If I need a specific dataset (for example MED... at row = 3), do:   
      
      python Sagitta.py selectrow 3
    
I can insert more rows if I need select more datasets.   
### 4- Finally download
To download the files you want, just do:   
     
      python Sagitta.py download
   
This operation shows the status of download for all selected files.    
When the download have finished, the files are into download path. The default path is '/sagitta's path/Download/'.  
