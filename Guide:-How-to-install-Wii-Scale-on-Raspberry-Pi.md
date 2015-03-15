We will be using a Raspberry Pi model B for this guide.

Upgrade Raspberry Pi

    sudo apt-get update && sudo apt-get upgrade

Install node.js and node package manager:

    wget http://node-arm.herokuapp.com/node_0.10.36_armhf.deb
    sudo dpkg -i node_0.10.36_armhf.deb

Install python-pip:

    sudo apt-get install python-pip
    sudo apt-get install python-bluez

Clone Wii-Scale git repository:

    git clone https://github.com/aelveborn/Wii-Scale.git

Install Wii-Scale:

    cd Wii-Scale/
    npm install
    sudo python setup.py install

