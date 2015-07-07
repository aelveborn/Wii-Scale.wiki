We will be using a Raspberry Pi model B for this guide with Raspbian (Debian Wheezy).

## Install Wii-Scale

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
    sudo python setup.py install
    sudo npm install --production

Lets open upp the Wii-Scale to be accessable from the outside. Since it's a Raspberry you probably run it headless:

    npm config set wii-scale:host 0.0.0.0

Now start Wii-Scale and test the website:

    npm start

## Run on boot

Install forever:

    sudo -i npm install forever -g

Test to start Wii-Scale with forever. Replace the path with your actual path to Wii-Scale:

    forever start /home/pi/Wii-Scale/scripts/start.js

Setup cronjob to run on boot, run:

     crontab -u pi -e

Add `@reboot /usr/bin/sudo -u pi -H /usr/local/bin/forever start -c "npm start" /home/pi/Wii-Scale/` to the document and save it by pressing `ctrl+x`, `y`.

Reboot and it should be up and running if everything worked out fine.

## Installing Bluetooth dongle

If it wont find your Wii Balance Board it either not compatible with your bluetooth dongle or it's not installed correct. This is a universal solution, it may not apply to your device.

    sudo apt-get install -y bluetooth bluez-utils blueman

Optional - There is other driverpacks and I needed to install 'firmware-atheros' for my Trust Bluetooth 3.0 usb dongle:

    sudo apt-get install firmware-atheros

Run `hcitool dev` to see if you have any working bluetooth devices.

    sudo apt-get install rfkill
    rfkill list
    hciconfig hci0 up


