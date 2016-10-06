Welcome to my first project on GitHub, Sagitta.   
Sagitta is my thesis project in [RomaTre](http://www.uniroma3.it/) University, built for [Enea Casaccia](http://www.enea.it/it/centro-ricerche-casaccia/) employers and working on Linux, Mac OS systems.   
It has been developed to make faster and more effecient remote access to the climatic datasets. This wants create a different approach of [MedCordex](https://www.medcordex.eu) site.


This page is for people just getting started on Sagitta. 

This guide will give you the very basics about:

1.   what you need to start
2.   how to configure Sagitta at the first time
3.   what are the early operations to know

For all problems you can report the new issue on this [page](https://github.com/ClaudioR3/Sagitta/issues/new).

#Installation

[Here](https://codeload.github.com/ClaudioR3/Sagitta/zip/master), you can download Sagitta in Zip format.

To use it, Sagitta needs:

1. [python2.7](http://www.python.it/download/)
2. mysql.connector for python, click [here](https://dev.mysql.com/downloads/connector/python/) to download
3. netCDF4 for python, the guide in [this page](http://unidata.github.io/netcdf4-python/).  
If you have any problems to install netCDF4 library, look [this](https://github.com/ClaudioR3/Sagitta/wiki/NetDF4-mini-guide) up.

#Configuration

First you start, you must configure the informations to access into database or you'll have problems.
Open the terminal and digit:

***_cd 'path of Sagitta'/Sagitta/src_***

***_python Sagitta.py config -user 'user-name' -passwd 'password'_***

At first, Sagitta knows the info to access into MedCordex database then just insert user-name and password.
If you are not a MedCordex user, you have to configure host, database and table, so:

***_python Sagitta.py config -host 'host' -db 'database name' -table 'table of database'_***


#About early operations
***How can I search and download a file from my database?***
[Here](https://github.com/ClaudioR3/Sagitta/wiki/Tutorial) a massive guide page.

###First use
Try:

***_python Sagitta.py find_***

to see if your configuration is all right.
If you have no problems, click [here](https://github.com/ClaudioR3/Sagitta/wiki/Tutorial).
Otherwise, check your configuration info with:

***_python Sagitta.py getconfig_***

and if there are some problems, update with 'config' operation as written above, for example:
if you have inserted a wrong password, just digit

***_python Sagitta.py config -passwd 'new password'_***

more info and options in _python Sagitta.py help config_


###Help
To know more informations about all operations, I recommend you:

***_python Sagitta.py help_*** (list of all operations)

and then 

***_python Sagitta.py help 'operation'_*** (description of 'operation' and all possible example)