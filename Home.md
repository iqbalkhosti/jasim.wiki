## Table of Contents
1. [What is Car Database?](## What is Car Database?)
2. [Functions/Features] (## Functions/Features)
3. [How to Use] (## How to Use)

## What is Car Database?
Car Database is, as the name describes, a car database program. The general purpose of this program is to allow users to upload cars to a database, such that other users can view information on these stored cars. Note that this is just for viewing car information, as there is no pricing information or option to purchase vehicles. The purpose of this program is solely to store and index information on cars.

## Functions/Features
Below is a list of all major features of this program:
- Cars and their respective characteristics can be uploaded to the database.
- Cars can have their characteristics edited after being uploaded to the database.
- Cars can be deleted from the database.
- Drop-down filters and a keyword search bar for searching for cars based on their characteristics.
- Creation of user accounts, which allows users to save cars to a favourites list, which can be accessed later.
- Creation of admin accounts, which allows admins to add, remove, or edit entries in the database.

## How to Use
### How to Run:
To just run this program, simply follow the instructions below:
1. Clone repo
2. Run frontend.py (Just double click running works)

### How to Run the Build Script:
To run the Makefile, run `make` in your terminal. You may need to install the following to run the Makefile:
- `make`
- `PyInstaller`

Other commands:  
- `clean` remove built files
- `rebuild` cleans, then builds

The build script will only run if all dependency have been installed on your desired python version. Currently, tkVideoPlayer is not updated for the latest version of python and as such this build script requires python 3.10.9 in order for tkVideoPlayer to function.