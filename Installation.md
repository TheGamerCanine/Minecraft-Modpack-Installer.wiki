# **Installation on Windows 7+**

Python 3 and Java both need to be installed before you can run the install script for the modpack. Once they are installed, running the script is as easy as unpacking the release zip and running the **install.bat** file included. If you don't have have file extensions made visible on your computer (default), then the file should just appear as "install."
## Installing Python
Python 3 can be downloaded from here: https://www.python.org/ftp/python/3.10.4/python-3.10.4-amd64.exe

When installing python, make sure everything in the image below looks the same for you. Make sure the second box to add python to your PATH is checked off. Then click install now.

![Capture](https://user-images.githubusercontent.com/73976060/171323073-43ae5d92-801b-4c3b-a66a-0adc89334bc8.PNG)
## Installing Java
Java will also need to be installed if not already, you can download that from here: https://www.java.com/download/ie_manual.jsp

***

# **Installation on Linux**

As many Linux distributions already come preinstalled with python 3, pip and java, installing the prerequisites may not be necessary. If you are unsure, you can install everything necessary to run the script with the following commands.
## Ubuntu/Debian
`sudo apt install python3 python3-pip openjdk-8-jdk`

`python3 main.py`
## Arch
`sudo packman -S python python-pip jdk-openjdk`

`python3 main.py`

***

# **Installation on MacOS**
_**DISCLAIMER**_: _MacOS is technically supported but it's hard for me to support on account of the fact that I don't own a Mac and the extent of my testing is done through my friend streaming the program to me over Discord._

The installation process on MacOS should be mostly the same as installing on Linux aside from the fact that you will need to install Python 3 externally instead of through the terminal. You can install the program by first navigating to the folder the program exists in through your terminal and executing the provided shell script with `./install.sh`