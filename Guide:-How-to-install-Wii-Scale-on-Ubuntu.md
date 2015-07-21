This guide is written for Ubuntu 15.04

## Dependencies

Install python and pythons pip package manager:

    sudo apt-get install python
    sudo apt-get install python-dev
    sudo apt-get install python-pip
    sudo apt-get install python-bluez

Install node.js with node package manager (npm):

    sudo apt-get install nodejs

## Install Wii-Scale

This will install Wii-Scale with only the files you need to run it. For developer install, check the readme.md.

    sudo python setup.py install
    sudo npm install --production

If you whant to be able to access Wii-Scale from other devices like your mobile, tablet or other you'll need to open this up by specifying 0.0.0.0 as host.

    npm config set wii-scale:host 0.0.0.0

## Run

    npm start

Now the web server and Wii-Scale should be up and running at http://localhost:8080