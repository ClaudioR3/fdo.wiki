Sagitta's tutorial wants help you to know the basic operations to find and downlaoad the files you need.

#First look
The basic operations are:  
1- python Sagitta.py config [-field value]*  (field can be 'user', 'passwd', 'host', 'db', 'table' and 'path')   
2- python Sagitta.py find [-field value]*    (field are all database fields)   
3- python Sagitta.py selectrow [number-row]* (select the dataset you need)   
4- python Sagitta.py download                (download the selected files)   
5- python Sagitta.py open                    (open the file.nc into download path, default path is /sagitta's path/Download)     
  
#Focus
 1- Configuration info
To access with your database, sagitta needs know user-id, password, host, database and table to work correctly,
then you must use the 'config' operation using the right fields you want set.
For example, I want set user, db and table:   
   **_python Sagitta.py config -user mdcx000 -db medcordex -table MEDCORDEX_**     
to have conferm of that try:   
   **_python Sagitta.py getconfig_**    
to see all database access info.

 2- Find a file.nc, it's easy
If I need the files with tas as variableName and 3hr as Frequency then I'll use the 'find' operation in this way:   
   **_python Sagitta.py find -VariableName tas -Frequency 3hr_**
