### This process worked for me in late November 2021 using this:
  - Mid 2012 MacBook Pro running macOS 10.14.6
  - ESP32-D0WDQ6 (revision 1) Dev Module from [amazon](https://www.amazon.com/Teyleten-Robot-ESP-WROOM-32-Development-Microcontroller/dp/B09J93J1SV) (this apparently is an older chip, but was available, and the price/shipping seemed good and my needs modest)
  - 'fluidnc-v3.2.6', installing for English only (I would advise avoiding 3.2.5 as it didn’t work for me)

### Get the FluidNC software
  - Go to the FluidNC project [page](https://github.com/bdring/FluidNC) on Github
  - Click on the [releases link](https://github.com/bdring/FluidNC/releases) on the right side of the page.
  - Click on the release that you want.
  - Click on the fluidnc-v.X.X.X.zip file, (v.X.X.X is the version) to download it (I used 'fludidnc-v3.2.6').
  - Unzip it in a folder on the Desktop of your computer (this avoids problems with long paths or ones containing spaces)

~~~
211202_1626: this appears to no longer be necessary in v3.2.6
### Get the index.html.gz file
  This file provides the web interface.
  - Download the zipped file from [here](https://github.com/luc-github/ESP3D-WEBUI/releases) (the link downloads a file named 'ESP3D-WEBUI-2.1.zip')
  - unzip
  - When you later connect to the ESP32, you will be asked for the file '/ESP3D-WEBUI-2.1/languages/en/index.html.gz' (this is English only, and smaller in size to conserve memory, but you may want to choose a different file)
  - You will find it useful to make this file readily available as it probably will be needed in the future
~~~

### Get and Install the Silicon Labs Driver
  This is required in order to establish a serial connection from a Mac to the ESP32. It installed a serial port '/dev/cu.SLAB_USBtoUART', make a note of the path and name for future use.
  - download the driver from (https://www.silabs.com/documents/public/software/Mac_OSX_VCP_Driver.zip)
  - Install the driver with gui installer
    - <img width="600" alt="SilLabs1" src="https://user-images.githubusercontent.com/7087942/144320258-90d56d07-b5e2-48fc-8ed2-51584c1a15c9.png">
    - <img width="421" alt="SilLabs2" src="https://user-images.githubusercontent.com/7087942/144320449-c80e0efc-456b-427c-abc1-71717b6a4ed2.png">
    - <img width="600" alt="SilLabs3" src="https://user-images.githubusercontent.com/7087942/144320455-aa07a39c-b2da-4582-9392-3d368ab3a942.png">
    - <img width="600" alt="SilLabs4" src="https://user-images.githubusercontent.com/7087942/144320464-dd1223cc-fb91-4eaf-8ecd-67c6946b15e8.png">

﻿### Hardware Setup
  - install the esp32 in a breadboard (not absolutely necessary)
  - It is best to disconnect all other USB/Serial devices from the computer while installing, because the installer will attempt to connect to each one
  - connect ESP32 to Macbook Pro via USB cable

### Install the FluidNC firmware
  - in 'Terminal.app' `cd` to the location of WiFi installer for FluidNC: `cd /Users/your_username/Desktop/fluidnc-v3.2.6/wifi/`
    You must do this, as the current script is calling 'esptool', and expects it to be up one directory, then in the folder 'macos'. If you are in any other directory the script fails. The firmware is compiled in different ways depending on the wireless options you want. Bluetooth and WiFi both use code space and a little extra power. Most users would choose WiFi or BT. I used WiFi.

  - hold down the 'io0' button (next to the usb port) and in 'Terminal.app' run `/Users/your_username/Desktop/fluidnc-v3.2.6/wifi/install-macos.sh`
    This will try each of your available ports (I had 3) and when it finds the ESP32 it will install the firmware, ending thusly:
    ~~~
    Wrote 3072 bytes (129 compressed) at 0x00008000 in 0.1 seconds (effective 279.4 kbit/s)...
    Hash of data verified.

    Leaving...
    Hard resetting via RTS pin...
    ~~~


### Install UGP and Connect to the ESP32
  - Downloaded [Universal Gcode Platform](https://winder.github.io/ugs_website/download/) (this will provide a Console to send commands to the ESP32)
  - 211128_1650: Launch 'Universal Gcode Platform', set the 'Port:' to 'tty.SLAB_USBtoUART', and click the connect icon (looks like electrical connection that is not plugged in)
    ```
    **** Connected to tty.SLAB_USBtoUART @ 115200 baud ****
    [Reset]
    Grbl 3.2 [FluidNC v3.2.5 (wifi) '$' for help]
    >>> $$
    $$
    $10 = 1    (Status report options, mask)
    ok
    >>> $G
    $G
    [GC:G0 G54 G17 G21 G90 G94 M5 M9 T0 F0 S0]
    ok
    ```
  - Send command '$I' to get general information.
    ```
    >>> $I
    $I
    [VER:3.2 FluidNC v3.2.5:]
    [OPT:PHS]
    [MSG: Machine: Default (Test Drive)]
    [MSG: Mode=AP:SSDI=FluidNC:IP=192.168.0.1:MAC=78-E3-6D-18-4F-C9Mode=AP:SSDI=FluidNC:IP=192.168.0.1:MAC=78-E3-6D-18-4F-C9]
    ok
    ```

### Setup the ESP32 to join your WiFi network
  - Send command '$Sta' to get all the network settings
    ```
    >>> $Sta
    $Sta
    $Report/Status=1
    $Sta/SSID=
    $Sta/Password=******
    $Sta/IPMode=DHCP
    $Sta/IP=0.0.0.0
    $Sta/Gateway=0.0.0.0
    $Sta/Netmask=0.0.0.0
    ok
    ```
  - Send command '$Sta/SSID=name_of_your_wifi_network' to set the network name you want to join
    ```
    >>> $Sta/SSID=name_of_your_wifi_network
    $Sta/SSID=name_of_your_wifi_network
    ok
    ```
  - Send command '$Sta/Password=your_wifi_password' to set the password (this will not be available to read from the ESP32)
    ```
    >>> $Sta/Password=your_wifi_password
    $Sta/Password=your_wifi_password
    ok
    ```
  - To use a fixed IP address, send the command '$Sta/IPMode=Static' to set IP address type to fixed.
    ```
    >>> $Sta/IPMode=Static
    $Sta/IPMode=Static
    ok
    ```
  - Send command '$Sta/IP=192.168.0.44' to set the IP address.
    ```
    >>> $Sta/IP=192.168.0.44
    $Sta/IP=192.168.0.44
    ok
    ```
  - Send command '$Sta/Gateway=192.168.0.2' to set the IP address of your 'Router'.
    ```
    >>> $Sta/Gateway=192.168.0.2
    $Sta/Gateway=192.168.0.2
    ok
    ```
  - Send command '$Sta/Netmask=255.255.255.0' to set the 'Subnet Mask'.
    ```
    >>> $Sta/Netmask=255.255.255.0
    $Sta/Netmask=255.255.255.0
    ok
    ```
  - Send command '$Sta' to see all the settings.
    ```
    >>> $Sta
    $Sta
    $Report/Status=1
    $Sta/SSID=name_of_your_wifi_network
    $Sta/Password=******
    $Sta/IPMode=Static
    $Sta/IP=192.168.0.44
    $Sta/Gateway=192.168.0.2
    $Sta/Netmask=255.255.255.0
    ok
    ```
  - Send command '$Bye=RESTART' to restart the ESP32.
    ```
    >>> $Bye=RESTART
    $Bye=RESTART
    [MSG:INFO: Restarting]
    ok
    ets Jun  8 2016 00:22:57
    rst:0xc (SW_CPU_RESET),boot:0x13 (SPI_FAST_FLASH_BOOT)
    configsip: 0, SPIWP:0xee
    clk_drv:0x00,q_drv:0x00,d_drv:0x00,cs0_drv:0x00,hd_drv:0x00,wp_drv:0x00
    mode:DIO, clock div:1
    load:0x3fff0018,len:4
    load:0x3fff001c,len:1044
    load:0x40078000,len:10124
    load:0x40080400,len:5856
    entry 0x400806a8
    [MSG:INFO: FluidNC v3.2.6]
    [MSG:INFO: Compiled with ESP32 SDK:v3.3.5-1-g85c43024c]
    [MSG:ERR: Missing config file /config.yaml]
    [MSG:INFO: Using default configuration]
    [MSG:INFO: Axes: using defaults]
    [MSG:INFO: Machine Default (Test Drive)]
    [MSG:INFO: Board None]
    [MSG:INFO: SPI not defined]
    [MSG:INFO: Stepping:RMT Pulse:4us Dsbl Delay:0us Dir Delay:0us Idle Delay:255ms]
    [MSG:INFO: Axis count 3]
    [MSG:INFO: Axis X (-1000.000,0.000)]
    [MSG:INFO: Axis Y (-1000.000,0.000)]
    [MSG:INFO: Axis Z (-1000.000,0.000)]
    [MSG:INFO: Kinematic system: Cartesian]
    [MSG:INFO: Using spindle NoSpindle]
    [MSG:INFO: Connecting to STA SSID:name_of_your_wifi_network]
    [MSG:INFO: Connecting.]
    [MSG:INFO: Connecting..]
    [MSG:INFO: Connected - IP is 192.168.0.44]
    [MSG:INFO: WiFi on]
    [MSG:INFO: Start mDNS with hostname:http://fluidnc.local/]
    [MSG:INFO: SSDP Started]
    [MSG:INFO: HTTP started on port 80]
    [MSG:INFO: Telnet started on port 23]
    Grbl 3.2 [FluidNC v3.2.6 (wifi) '$' for help]
    >>> $$
    $10 = 1    (Status report options, mask)
    ok
    >>> $G
    [GC:G0 G54 G17 G21 G90 G94 M5 M9 T0 F0 S0]
    ok
    ```
  - For more commands, see [FluidNC Commands and Settings](https://github.com/bdring/FluidNC/wiki/FluidNC-Commands-and-Settings)

~~~
211202_1626: this appears to no longer be necessary in v3.2.6
### Login to your ESP32 via Wifi and upload index.html.gz
  - In 'Firefox' enter the location 192.168.0.44
    - The first window displayed reads "File index.html.gz is missing, please upload it".
      - <img width="600" alt="211201_1509 Screen Shot" src="https://user-images.githubusercontent.com/7087942/144328912-164cb4a1-ba91-401f-b2ea-d62b5d56ff9f.png">
    -  Click the [Choose Files] button in the section 'Flash Filesystem', and drag the 'index.html.gz' into the dialog window or navigate to the file
    - Click the [Upload] button.
    - Click the [Go to interface] button, the 'ESP3D for FluidNC' interface should now be shown
      - <img width="737" alt="211201_145332 Screen Shot" src="https://user-images.githubusercontent.com/7087942/144327495-a3a3697c-2434-4f60-bbf8-a11cb991604e.png">
~~~

### Make a Configuration Dump
  - In a browser, connect to 'ESP3D for FluidNC'
  - in the 'Commands' section
    - enter `$CD` to get a configuration dump
    - enter `$CD=211130_1745.yaml` to save a configuration file with the default settings to a file named '211130_1745.yaml' (I use date and time for the name to keep track of the changes)
  - In the 'FluidNC' tab
    - Click the green button, which will display 'FluidNC Local Filesystem'
    - Click on the configuration file and it will open with your selected app, or save the file, depending on your browser settings
    - You can also upload files here by choosing them with the [Upload files] button

### Install a settings file
  - In 'ESP3D for FluidNC' browser window, 'Commands' section
    - Enter `$Config/Filename=211130_1745.yaml` to make the file the active configuration (you can also do this in a more graphical manor in the 'FluidNC' tab).
    - Confirm it was set with `$Config/Filename`

### Connect from your phone
  - In your phone's browser use a simpler alternative form of the IP address you used before: 'name_of_your_wifi_network.local'

Now back to 6-Pack [Setup](https://github.com/Longus/6-Pack_CNC_Controller/wiki/Setup) to continue.

