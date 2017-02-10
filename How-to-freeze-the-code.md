This repository is provided with some files to freeze the Python code to executable Windows file (.exe) or Windows installer file (.msi).
Freezing is usefull when you want to execute the code on a non-Python machine. Like on your colleague's machine.

# Required : 
* Python 3.4 or higher
* Freeze (install it with : _pip install freeze_)
* PySerial (install it with : _pip install pyserial_)

# Settings :
The file called "setup.py" contains all the settings in order to freeze the code. Take a look at it if you want but it is functional as it is.
In this file, you can set the following :
* Icon

`icon = "icon.ico"`
* Name

`name = "(PS)²DAq"`
* Version

`version = "0.1b"`
* Description

`description = "Python Serial Power Supply Data Acquisition - (PS)²DAq ; Graphical interface to communicate with a power supply in order to acquire some data"`

# How to freeze
When all is done, you can now freeze the code in order to use it on a non-Python machine. For this, just use the ".bat" files associated.

Be careful if you use an other version of Python than 3.4, in this case you have to edit the ".bat" files with the right path.