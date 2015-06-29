(This guide is not complete)

If you pair your wii balance board to your computer or Raspberry Pi you dont need to press the red sync button every time.

## Step by step guide:

Install dependencies:

    sudo apt-get install build-essential libdbus-1-dev check checkinstall

Get bluez source code:

    mkdir bluez
    cd bluez

Download the source:

    apt-get source bluez

Apply [this patch](https://github.com/pcacjr/bluez/commit/c70a4afe4328053f462d8e30a0a787245aa7b948) by doing the following: 

    cd bluez-4.101/src
    wget -O event.c https://raw.githubusercontent.com/pcacjr/bluez/c70a4afe4328053f462d8e30a0a787245aa7b948/src/event.c
    cd ..

Install bluez:

    ./configure --enable-test
    make
    sudo checkinstall

Restart your computer.

Check your hci-number. Usually hci0:

    hcitool dev

If your hci0 address is 'AA:BB:CC:DD:EE:FF' then your wii balance board bluetooth pin i '$FFEEDDCCBBAA'. 

### Connect to your wii balance board

Now try to connect to your wii balance board with (replace hci0 and hash wth your own):

    /test/simple-agent hci0 AA:BB:CC:DD:EE:FF

The run Wii-Scale:

    npm start -a "AA:BB:CC:DD:EE:FF"

If it doesn't work, run this command and try to connect again:

    /test/simple-agent hci0 AA:BB:CC:DD:EE:FF remove

If everything worked out, add your wii balance board as a trusted device:

    bt-device --set AA:BB:CC:DD:EE:FF Trusted 1

