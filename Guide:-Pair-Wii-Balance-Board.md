(This guide is not complete)

If you pair your wii balance board to your computer or Raspberry Pi you dont need to press the red sync button every time.

## Step by step guide:

Install dependencies (for bluez version 4.101):

    sudo apt-get install build-essential libdbus-1-dev libglib2.0-dev check checkinstall

SKIP: For v5

    sudo apt-get install libudev-dev libical-dev

SKIP: Get the source code for bluez:

    wget -O bluez-4.101.tar.xz http://www.kernel.org/pub/linux/bluetooth/bluez-4.101.tar.xz
    tar xf bluez-4.101.tar.xz

SKIP: Apply [this patch](https://github.com/pcacjr/bluez/commit/c70a4afe4328053f462d8e30a0a787245aa7b948) by doing the following: 

    cd bluez-4.101/src
    wget -O event.c https://raw.githubusercontent.com/pcacjr/bluez/c70a4afe4328053f462d8e30a0a787245aa7b948/src/event.c
    cd ..

Compile bluez:

    ./configure --enable-test
    make
    sudo checkinstall

Restart your computer.

Check your hci-number. Usually hci0:

    hcitool dev

If your hci0 address is `AA:BB:CC:DD:EE:FF` then your pin is `$FFEEDDCCBBAA`. 

### Connect to your Wii Balance Board

Now try to connect to your wii balance board with (replace hci0 and hash with your own):

    ./test/simple-agent hci0 AA:BB:CC:DD:EE:FF

The run Wii-Scale:

    npm config set wii-scale:address AA:BB:CC:DD:EE:FF
    npm start

If it doesn't work, run this command and try to connect again:

    ./test/simple-agent hci0 AA:BB:CC:DD:EE:FF remove

If everything worked out, add your wii balance board as a trusted device:

    bt-device --set AA:BB:CC:DD:EE:FF Trusted 1

