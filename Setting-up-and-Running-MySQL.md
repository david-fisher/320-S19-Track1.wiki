This will serve as the guide for installing the required software and getting the database instance up and running for testing preperation. 

## File prep and setup
The first step is downloading the files required to run the DBAdapter and the MySQL Database. 

From the **database_rewrite** branch, only the following files are required: **DBAdapter.java** and **DBTrackOne.sql**. Place those in your src directory. They will be used later.

The DBAdapter requires the use of one external .jar file in order to run: the MySQL wrapper library. This file can be downlaoded [here.](https://downloads.mysql.com/archives/utilities/) Once unzipping these files, the .jar file can be found inside. Add that to your build path.

## Configuring Up MySQL
The second step is downloading MySQL version 8.0. The link to do so can be found [here.](https://dev.mysql.com/downloads/mysql/) Download the recommended installer (this guide assumes you are using Windows). Proceed through the installer, selecting the recommend option for everything you want to download. 

At the end, you will be prompted with a variety of missing dependencies. This is because the recommended install installs a bunch of wrappers and functionality for languages as well as extensions for code editors. If you are missing any of these languages or editors, you will be prompted with an error. **SO LONG AS MySQL OR MySQL WORKBENCH IS NOT IN ERROR, YOU'RE GOOD.** You will then be prompted with the kind of server you wish to run. Select the "classic" option.

Then, head to the install folder in command prompt where MySQL was installed, and head to the **bin** directory. Enter the following commands:

`mysqld --install`
and then
`mysqld --initialize`

When that is complete, open up MySQL Workbench. This is a GUI for MySQL which makes setting stuff up a lot easier. You will initially be prompted for a username and password upon startup. For the purpose of today's demo, we are using "root" for both username and password. 

Once that is set up, open up **run** and run **services.msc**. Find MySQL and enable it as a service (you may have to do this as an administrator.) Then, go back to MySQL Workbench, and attempt to establish a connection to the database by selecting the **Database** tab. In the window that pops up, select the stored connection to **Local Instance MySQL**. Once you're fully connected, open up the TrackOneDB.sql file in Workbench, and run that script. If all goes well, it should now be up and running on your machine.

