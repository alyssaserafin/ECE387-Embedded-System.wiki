Welcome to the ECE387-Embedded-System wiki!

**Introduction**

In this project, I used the Arduino IDE and Arduino parts to prototype an ATM. The ATM performs basic bank transactions such as deposits, withdrawals, displaying balance, and transferring money. 

**Design**

[Schematic](https://hacksterio.s3.amazonaws.com/uploads/attachments/941470/atm_schematic_Mx5kD4T7yB.jpg)
The only thing I changed from this photo is that I used analog pin A4 instead of TX.

[How do keypads work?](https://www.electroschematics.com/arduino-with-keypad/)

[Arduino Board](https://cdn.sparkfun.com//assets/parts/6/3/4/3/11021-04.jpg)

[LCD](https://hackster.imgix.net/uploads/attachments/1112071/16x2_lcd_kwAbpGhqII.png?auto=compress%2Cformat&w=1280&h=960&fit=max)

Why do we need a potentiometer? It adjusts the bias level, or contrast/brightness, of the screen. 

**Libraries**

I had to install the Keypad library on Arduino. It is written by Mark Stanley and Alexander Brevig. It is a library for using matrix style keypads with the Arduino. It supports multiple keypresses and it was based on the Keypad Tutorial. It improves readability of the code by hiding the pinMode and digitalRead calls for the user. 

I also used the Liquid Crystal library. This library allows an Arduino board to control LCDs based on the Hitachi HD44780 (or a compatible) chipset, which is found on most text-based LCDs. The library works with in either 4- or 8-bit mode (i.e. using 4 or 8 data lines in addition to the rs, enable, and, optionally, the rw control lines).


**Demonstrations/How it Works**

When running the code, the first thing that shows on the LCD is "Welcome to the Bank" and it scrolls across the screen. The LCD then prompts the user to enter their pin number. I chose the pin number to be 5222, so if any other four digit number besides that is entered, the LCD shows "Incorrect pin" then asks the user to enter their pin again. 

[Incorrect Pin](https://youtu.be/yf9F3xKkavA)

After the correct pin is entered, the LCD display welcomes me and displays five options.
1. Withdrawal
2. Deposit
3. Balance
4. Transfer
5. Exit




