Welcome to the CraftBeerPi wiki!

LCD_Display Video:
https://www.youtube.com/watch?v=DHbLBTRpTWM

### Setup I2C
1. Enable i2C-Bus in `pi@craftbeerpi:~ $ sudo raspi-config`
2. Install i2c-tools with: `pi@craftbeerpi:~ $ sudo apt-get install i2c-tools`
3. Check the adress of the LCD-Display: `pi@craftbeerpi:~ $ sudo i2cdetect -y 1`
4. Install python libary for i2c: `pi@craftbeerpi:~ $ sudo apt-get install python-smbus`
5. Install python libary for LCD Discplay: `pi@craftbeerpi:~ $ sudo pip3 install RPLCD`
6. Read the manual fpr PRLCD: [https://rplcd.readthedocs.io/en/stable/installation.html#from-pypi](https://rplcd.readthedocs.io/en/stable/installation.html#from-pypi)