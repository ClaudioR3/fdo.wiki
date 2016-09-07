Hi and welcome to my first project on GitHub.

Sagitta is a project for my thesis in [RomaTre](http://www.uniroma3.it/) university, built for [Enea Casaccia](http://www.enea.it/it/centro-ricerche-casaccia/) employers or clients of [MedCordex](https://www.medcordex.eu/) and working on Linux system.

This page is for people just getting started on Sagitta. 

This guide will give you the very basics to know:

1. What you need to start;
2. How to configure Sagitta at the first time;
3. What are the early operation to know.

For all problems you can report the issue on this [page](https://github.com/ClaudioR3/Sagitta/issues) and then click on New Issue at right side.

#Installation

For first use, Sagitta needs:

1. [python2.7](http://www.python.it/download/)
2. mysql.connector for python, click [here](https://dev.mysql.com/downloads/connector/python/) to download
3. netCDF4 for python, the guide in [this page](http://unidata.github.io/netcdf4-python/).

#Configuration

First you start, you must configure the informations to access into database or you'll have problems.

At first, Sagitta knows the informations to access into MedCordex database then just insert user-name and password, if you are a Medcordex client, in this way:

***_cd 'path of Sagitta'/Sagitta/src_***

***_python Sagitta.py config -user 'your user-name' -passwd 'your password'_***

or if you aren't a MedCordex user, you have to configure host, database and table then complete with:

***_python Sagitta.py config -host 'your host' -db 'your database name' -table 'table of database'_***