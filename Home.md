Welcome to my first project on GitHub, Sagitta.   
Sagitta is my thesis project in [RomaTre](http://www.uniroma3.it/) University, built for [Enea Casaccia](http://www.enea.it/it/centro-ricerche-casaccia/) employers and working on Windows, Linux and Mac OS systems.   
It has been developed to make faster and more effecient remote access to the climatic datasets. This wants create a different approach to [MedCordex](https://www.medcordex.eu) site.


This page is for people just getting started on Sagitta. 

This guide will give you the very basics about:

1.   what you need to start
2.   how to configure Sagitta at the first time
3.   what are the early operations to know

For all problems you can report the new issue on this [page](https://github.com/ClaudioR3/Sagitta/issues/new).

#Installation

[Here](https://codeload.github.com/ClaudioR3/Sagitta/zip/master), you can download Sagitta in Zip format.
###Linux
To use it, Sagitta needs:

- [python2.7](http://www.python.it/download/)
Check that your python is 2.7

         python --version

- mysql.connector, click [here](https://dev.mysql.com/downloads/connector/python/) to download

- netCDF4 for python, the guide in [this page](http://unidata.github.io/netcdf4-python/).
If you have any problems to install netCDF4 library, look this up:

         sudo apt-get install python-pip
         pip install cython
         pip install numpy
         pip install h5py
         pip install netCDF4

###Windows
To use it, Sagitta needs:

- [python2.7](http://www.python.it/download/) ([32 bit](http://www.python.org/ftp/python/2.7.12/python-2.7.12.msi), [64 bit](http://www.python.org/ftp/python/2.7.12/python-2.7.12.amd64.msi))
, during the installation select: "Add Python 2.7 to PATH"

[![installing_python.png](https://s20.postimg.org/kvblbua8d/installing_python.png)](https://postimg.org/image/5mlny2gjt/)

- mysql.connector, click [here](https://dev.mysql.com/downloads/connector/python/) to download
- netCDF4 for python, the guide in [this page](http://unidata.github.io/netcdf4-python/).
If you have any problems to install netCDF4 library, look this up:

         pip install cython
         pip install numpy

     For 32 bit systems:

         pip install h5py

     For 64 bit systems:
download [h5py](http://www.lfd.uci.edu/~gohlke/pythonlibs/dp2ng7en/h5py-2.6.0-cp27-cp27m-win_amd64.whl) at 64 bit then:

         pip install path/to/h5py-2.6.0-cp27-cp27m-win_amd64.whl

- Finally:

         pip install scipy
         pip install netCDF4

#Configuration

First you start, you must configure the informations to access into database or you'll have problems.
Open the terminal and digit:

    cd path/to/Sagitta

    python Sagitta.py config -user 'user-name' -passwd 'password'


At first, Sagitta knows the info to access into MedCordex database then just insert user-name and password.
If you are not a MedCordex user, you have to configure host, database and table, so:

    python Sagitta.py config -host 'host' -db 'database name' -table 'table of database'


#About early operations
***How can I search and download a file from my database?***
[Here](https://github.com/ClaudioR3/Sagitta/wiki/Tutorial) a massive guide page.

###First use
Try:

    python Sagitta.py find

to see if your configuration is all right.
If you have no problems, click [here](https://github.com/ClaudioR3/Sagitta/wiki/Tutorial).
Otherwise, check your configuration info with:

    python Sagitta.py getconfig

and if there are some problems, update with 'config' operation as written above, for example:
if you have inserted a wrong password, just digit

    python Sagitta.py config -passwd 'new password'

more info and options in _python Sagitta.py help config_


###Help
To know more informations about all operations, I recommend you:

    python Sagitta.py help (list of all operations)

and then 

    python Sagitta.py help 'operation' (description of 'operation' and all possible example)