ROXcomposer-GUI communicates with a running ROXcomposer instance using a REST-API to display available and running services and pipelines, sends messages to pipelines and keeps track of the status and logs of the messages and services.

To use the ROXcomposer-GUI and explore it's capabilities you need to have a working installation of ROXcomposer on your system. ROXcomposer orchestrates the communication between microservices that process incoming data using pipelines.

## Requirements

To install ROXcomposer and ROXcomposer-GUI make sure that you have the following requirements installed:

* a Linux/Unix based deployment environment
* Python version >= 3.6 (https://www.python.org)
* pip3 (usually provided alongside Python on most distributions)
* NodeJS >= 6.x (the NodeJS executable is expected to be called node. If this is not the case please make sure to create a symlink or bash alias to the real executable under that name)
* npm (https://www.npmjs.org)

Make sure that you have a clean Python 3 installation. For properly installing Python, follow this guide: https://docs.python-guide.org/starting/install3/linux/

## ROXcomposer Installation

1. First, download the ROXcomposer from here: https://github.com/droxit/roxcomposer and unpack it into a directory on your machine (or use `git clone`)

2. Change into this directory and execute `make python-package` to build a python package with the base functionality of ROXcomposer.

3. Execute `make demo-package` which downloads and builds ROXconnector needed for ROXcomposer automatically and creates a package with a completely runnable ROXcomposer.

4. If `make demo-package` fails to find ROXconnector or asks for an artifact repository, perform steps 5-7. Otherwise skip to step 8.

5. Download or clone ROXconnector from https://github.com/droxit/roxconnector and change into the directory.

6. Execute `npm pack` and move the resulting roxconnector*.tar into the ./build folder of ROXcomposer.

7. Execute `make demo-package`

8. To install ROXcomposer to a specific location use `make deploy-demo`. If this doesn't work change into ./build/roxcomposer* and execute the `install.sh` script either by using `./install.sh --user` if you want to install ROXcomposer for this user only or execute the script with super-user rights if you want to install ROXcomposer globally.

9. Done. You can test if ROXcomposer is correctly installed by executing the `./start_server.sh` script in the installation destination directory

Full installation guide: https://github.com/droxit/roxcomposer/blob/master/doc/installation.md

## Get and Run ROXcomposer GUI

You can download trhe ROXcomposer-GUI from this GitHub page: https://github.com/droxit/ROXcomposer-gui

The installation of ROXcomposer-GUI is done in two easy steps:

1. Download and extract or clone ROXcomposer-GUI into a directory
2. Execute the `./install.sh` script in the directory

To run the GUI you need to have a running instance of ROXcomposer. To do this, change into the installation directory of ROXcomposer, execute the `./start_server.sh` script and wait for the server to start.
Then change back into the directory where the GUI is located at and run `./manage.py runserver`.

If the server has started successfully you can access the GUI by entering `http://localhost:8000` into your browser.


Have fun using ROXcomposer-GUI!


***

[Next Page](How-to-Write-a-Service) \
[Previous Page](Home)


***