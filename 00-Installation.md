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

2. Change into this directory and execute ```make python-package``` to build a python package with the base functionality of ROXcomposer.

3. 


Full installation guide: https://github.com/droxit/roxcomposer/blob/master/doc/installation.md

## Get and Run ROXcomposer GUI

## Connecting to ROXcomposer

## Importing your Services