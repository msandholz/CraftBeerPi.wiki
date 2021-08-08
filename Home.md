Welcome to the CraftBeerPi wiki!

LCD_Display Video:
https://www.youtube.com/watch?v=DHbLBTRpTWM

### Setup I2C
1. Enable i2C-Bus in `pi@craftbeerpi:~ $ sudo raspi-config`
2. Install i2c-tools with: `pi@craftbeerpi:~ $ sudo apt-get install i2c-tools`
3. Check the adress of the LCD-Display: `pi@craftbeerpi:~ $ sudo i2cdetect -y 1`

`     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:          -- -- -- -- -- -- -- -- -- -- -- -- -- 
10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
20: -- -- -- -- -- -- -- 27 -- -- -- -- -- -- -- -- 
30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
70: -- -- -- -- -- -- -- --    `

4. Install python libary for i2c: `i@craftbeerpi:~ $ apt-get install python-smbus`