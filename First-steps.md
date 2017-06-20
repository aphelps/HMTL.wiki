These instructions are really very first draft, as I haven't tried them myself on a clean system...

## Development Environment

* Arduino IDE
* [platformio](http://platformio.org/get-started/cli): While the code here is designed such that it should build correctly within the Arduino IDE, using the platformio CLI is strongly encouraged as it allows compiler options to be set depending on a board's hardware and how its being used.
* python: The [python code](https://github.com/aphelps/HMTL/tree/master/python) is used to initially configure and then to send commands to the boards.  I've been using python 2.7.10 as when I initially started writing this the pyserial module didn't work quite right, although its probable that its been resolved in the mean time.  I haven't properly set it up with virtualenv or such, so I would suggest using pyenv or virtualenv set to 2.7.10 if things don't seem to be workign out of the box.

## Arduino libraries

There are a bunch of Arduino libraries required for all this, which should be installed in your Arduino local library directory.

* [FastLED](http://fastled.io/)
* [Nick Gammon's RS485 library](http://www.gammon.com.au/Arduino/RS485_non_blocking.zip): http://www.gammon.com.au/forum/?id=11428
* [My ArduinoLib libraries](https://github.com/aphelps/ArduinoLibs): There's a setup.py script that might install all the libraries in this repo, if you happen to be in the right place while running it
* [The framework's libraries](https://github.com/aphelps/HMTL/tree/master/Libraries): There's not a script to install these yet...

## Python library and scripts

* There is python code for interacting with these modules in https://github.com/aphelps/HMTL/tree/master/python, which should be installable via the usual 'pip install .' (etc).
  * If this installed correctly, try using the 'TailArduino' utility.  It will scan for serial devices and allow you to attach to one of them (with the correct baud, etc)

## Initial board configuration

There is a firmware sketch combined with a python script that is used to upload a configuration (defined in JSON) to be stored in the board's EEPROM.

### Upload the firmware
```
$ cd HMTL/platformio/HMTLPythonConfig
$ platformio run -t upload --upload-port <port> -e <mcu>
(<mcu> is likely "nano" or "mini" depending on the arduino variant on the board)
```

### Upload a configuration file

There are a number of JSON config files in https://github.com/aphelps/HMTL/tree/master/python/configs.

* For the trigger boards: https://github.com/aphelps/HMTL/blob/master/python/configs/HMTLTriggerBoard_r3.json
* For the LED controller boards: https://github.com/aphelps/HMTL/blob/master/python/configs/HMTLBoard_v4.json

```
$ HMTLConfig -f <JSON file> -i <device ID> -a <device address>
```

This should connect to the serial port, do a brief handshake to verify the connection, read the current config (if any) and then convert the JSON file into the binary format that is sent to the board.  By default this configuration isn't stored on the board, to cause it to be written add the `-w/--write` option.  To only read and display (in poorly format text) the current configuration specify use `-p/--print' without the '-f' option.

### Upload the test bringup script

The [bringup script](https://github.com/aphelps/HMTL/blob/master/setup/HMTL_Bringup/HMTL_Bringup.ino) will flash any configured LEDs through a R/G/B/Wh cycle as well as send and listen to messages over the RS485 interface

```
$ cd HMTL/platformio/HMTL_Bringup
$ platformio run -t upload --upload-port <port> -e <mcu>
$ TailArduino -d <port>
```