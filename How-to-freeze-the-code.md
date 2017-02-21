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


# Freeze with openpyxl
We had some hard trouble to freeze the code when using the openpyxl library so we found some stuff to do before freezing code. 

Go to the openpyxl package, C:\Python34\Lib\site-packages\openpyxl. In this folder there is a __init__.py file. This file read the .constants.json file in order to define these in python. When compiled, it doesn't do it any more...

Solution:

In the __init__.py file juste add the following lines after the `except IOError`:

     __author__ = "See AUTHORS"
     __author_email__ = "eric.gazoni@gmail.com"
     __license__ = "MIT/Expat"
     __maintainer_email__ = "openpyxl-users@googlegroups.com"
     __url__ = "http://openpyxl.readthedocs.org"
     __version__ = "2.4.2"
     #pass


So, the file looks like this : 
     import json
     import os

     try:
         here = os.path.abspath(os.path.dirname(__file__))
         src_file = os.path.join(here, ".constants.json")
         with open(src_file) as src:
             constants = json.load(src)
             __author__ = constants['__author__']
             __author_email__ = constants["__author_email__"]
             __license__ = constants["__license__"]
             __maintainer_email__ = constants["__maintainer_email__"]
             __url__ = constants["__url__"]
             __version__ = constants["__version__"]
     except IOError:
         # packaged
         # ADDED by Maxim Dumortier 2017/02/21. In order to make it freeze
         __author__ = "See AUTHORS"
         __author_email__ = "eric.gazoni@gmail.com"
         __license__ = "MIT/Expat"
         __maintainer_email__ = "openpyxl-users@googlegroups.com"
         __url__ = "http://openpyxl.readthedocs.org"
         __version__ = "2.4.2"
         #pass

     """Imports for the openpyxl package."""
     from openpyxl.compat.numbers import NUMPY, PANDAS
     from openpyxl.xml import LXML

     from openpyxl.workbook import Workbook
     from openpyxl.reader.excel import load_workbook

