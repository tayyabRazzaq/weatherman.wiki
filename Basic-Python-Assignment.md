# Weather Man

Write an application that generates the following reports.

1. For a given year display the highest temperature and day, lowest temperature and day, most humid day and humidity.

weatherman.py -e 2002 /path/to/files
### Highest: 45C on June 23
### Lowest: 01C on December 22
### Humid: 95% on August 14

2. For a given month display the average highest temperature, average lowest temperature, average humidity.

weatherman.py -a 2005/6 /path/to/files
### Highest Average: 39C
### Lowest Average: 18C
### Average Humidity: 71%

3. For a given month draw two horizontal bar charts on the console for the highest and lowest temperature on each day. The highest in red and lowest in blue.

weatherman.py -c 2011/03 /path/to/files
### March 2011
* 01 ++++++++++++++++++++++++ 25C
* 01 -------- 11C
* 02 +++++++++++++++++++++ 22C
* 02 -------- 08C

4. For a given month draw one horizontal bar chart on the console for the highest and lowest temperature on each day. The highest in red and lowest in blue.

weatherman.py -h 2011/3 /path/to/files
March 2011
* 01 -----------++++++++++++++++++++++++ 11C - 25C
* 02 --------+++++++++++++++++++++ 08C - 22C


make sure `-` should be in color blue and `+` should be in red color indicating blue `-` as the lowest temperature and red `+` as the highest temperature.

Outputs are not tested properly so it may vary with your result. The purpose of this assignment is to practice a better way of writing code. In some files, some data is missing so you have to set some default value in your code if the value doesn't exist in the file.

Use [weatherman](https://github.com/tayyabRazzaq/weatherman) for source code control. Please make sure to follow the instructions in repo's Readme file. 