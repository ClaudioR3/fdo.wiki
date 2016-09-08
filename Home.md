Hi and welcome to my first project on GitHub.

Sagitta is a project for my thesis in [RomaTre](http://www.uniroma3.it/) university, built for [Enea Casaccia](http://www.enea.it/it/centro-ricerche-casaccia/) employers and users of [MedCordex](https://www.medcordex.eu/) and working on Linux system.

This page is for people just getting started on Sagitta. 

This guide will give you the very basics about:

1.   what you need to start
2.   how to configure Sagitta at the first time
3.   what are the early operations to know

For all problems you can report the new issue on this [page](https://github.com/ClaudioR3/Sagitta/issues/new).

#Installation

To use it, Sagitta needs:

1. [python2.7](http://www.python.it/download/)
2. mysql.connector for python, click [here](https://dev.mysql.com/downloads/connector/python/) to download
3. netCDF4 for python, the guide in [this page](http://unidata.github.io/netcdf4-python/).

#Configuration

First you start, you must configure the informations to access into database or you'll have problems.

At first, Sagitta knows the informations to access into MedCordex database then just insert user-name and password, if you are a Medcordex client, in this way:

open the terminal and digit

***_cd 'path of Sagitta'/Sagitta/src_***

***_python Sagitta.py config -user 'your user-name' -passwd 'your password'_***

or if you aren't a MedCordex user, you have to configure host, database and table, so:

***_python Sagitta.py config -host 'your host' -db 'your database name' -table 'table of database'_***


#About early operations

When you inserted the info on Sagitta, you'll want to use it searching your files, then try:

***_python Sagitta.py find_***

now you should see table