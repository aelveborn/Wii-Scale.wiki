This guide is intended for a Pi 3B, Pi 3B+, Pi 0W or 0WH. All of these models have integrated bluetooth hardware.

For the base configuration, we will assume that your pi has a pre-existing network configuration, and that you can access it via a browser using your existing DNS. We will also assume that you are using the pre-existing 'pi' user account.

## Pre-Configuration

Upgrade Raspberry Pi

    sudo apt-get update && sudo apt-get upgrade

Install dependency libraries:

    sudo apt-get install libxwiimote-dev libboost-program-options-dev libboost-system-dev libboost-date-time-dev libboost-random-dev libglibmm-2.4-dev libssl-dev cppcheck git cmake

Install node.js and node package manager:

    sudo apt-get install nodejs npm nodejs-legacy

## Install Wii-Scale:

Create an application folder, and grant permissions to the `pi` user.

    cd /opt
    sudo mkdir Wii-Scale
    sudo chown root:pi Wii-Scale
    sudo chmod 775 Wii-Scale
    cd Wii-Scale/

Clone the Wii-Scale software into the folder.

    git clone https://github.com/aelveborn/Wii-Scale.git --recursive --depth 1 .

Allow non-root users to access balance board:

    sudo cp wii-scale/70-wii-scales.rules /etc/udev/rules.d/

Run install:

    mkdir build && cd build
    cmake ../wii-scale && make
    npm install --production

Allow non-local web browsers to access the application:

    npm config set wii-scale:host 0.0.0.0

Before we start the application, we need to connect the Wii Balance Board:

    sudo bluetoothctl

Prepare the bluetooth controller for pairing:

    power on
    agent on
    default-agent
    scan on

At this point, we need to pair and connect the board. It is advised to keep the MAC address in the clipboard. If the connection fails, you must `delete` the pairing and run the sequence faster:

    <press red sync button>
    pair <MAC address of the discovered balance board>
    connect <MAC address of the discovered balance board>

Allow the balance board to connect by itself:

    trust <MAC address of the discovered balance board>

Close `bluetoothctl`:

    disconnect <MAC of the wiimote>
    scan off
    exit

The last task is to allow the pi user to control the bluetooth stack from inside the Wii-Scale application:

    sudo usermod -aG lp pi

Then log out and in, in order for the group change to take effect.

Now start Wii-Scale and test the website:

    npm start

## Run on boot

### WARNING: The following is currently not working correctly, respawning the process every few seconds. Please look at alternative methods such as systemd to manage this while we write a more up-to-date guide.

It is obviously more convenient to have the application start automatically on every boot.

Install forever:

    sudo -i npm install forever -g

Test to start Wii-Scale with forever.

    forever start -c "npm start" /opt/Wii-Scale/

Setup cronjob to run on boot, run:

     crontab -u pi -e

And select 'nano' as your editor. Add `@reboot /usr/bin/sudo -u pi -H /usr/local/bin/forever start -c "npm start" /opt/Wii-Scale/` to the document and save it by pressing `ctrl+x`, `y`.

Reboot and it should be up and running if everything worked out fine.
