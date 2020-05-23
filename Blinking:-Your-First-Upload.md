Your 8x8 matrix is wired, and now you want to see it come to life! Let's plug your microcontroller into the computer and launch the Arduino IDE.

Once it's launched, the first thing you want to do is head into Tools and select your board. Next, head to Tools > Port and select your port. Don't know which port? Easy - unplug your microcontroller, close the menu, and reopen it. Whichever port disappeared is the one you want to select.

![Selecting a board in Arduino IDE](https://i.postimg.cc/WzMF7kWx/screenshot-4.png)

At this point, if you haven't downloaded this repo, go ahead and do that. Extract the ZIP to somewhere suitable, then go to File > Open and browse to `arduino/blink/blink.ino`. In the software world, we have this program known as Hello World, every programmer's first program, that says hello. In the hardware world, the equivalent is a blinking LED.

![Changing the number of LEDs in an Arduino blink sketch](https://i.postimg.cc/8P4sPDqd/screenshot-5.png)

Find the line that says `#define NUM_LEDS 256` and change `256` to `64` (because that's how many LEDs are on your 8x8 board!), then hit the Upload icon. Once it's uploaded, you should see every LED light up, one after another. Take note of the path it traces, because we'll be using it really soon!

![Upload button in Arduino IDE](https://i.postimg.cc/C5FYWnM3/screenshot-6.png)

If your code DIDN'T upload and you hit an error, don't fret. Hit that "copy error message" button and create an [Issue](https://github.com/JaredTheWolf/OpenSourceProtogenCollection/issues) or message me on [Telegram](https://t.me/JaredTamana).

Alright. Ready for the next bit? See you on the next page!