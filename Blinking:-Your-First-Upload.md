Your 8x8 matrix is wired, and now you want to see it come to life! Let's plug your microcontroller into the computer and launch the Arduino IDE.

Once it's launched, the first thing you want to do is head into Tools and select your board. Next, head to Tools > Port and select your port. Don't know which port? Easy - unplug your microcontroller, close the menu, and reopen it. Whichever port disappeared is the one you want to select.

At this point, if you haven't downloaded this repo, go ahead and do that. Extract the ZIP to somewhere suitable, then go to File > Open and browse to `arduino/blink/blink.ino`. In the software world, we have this program known as Hello World, every programmer's first program, that says hello. In the hardware world, the equivalent is a blinking LED.

Find the line that says `#define NUM_LEDS 256` and change `256` to `64` (because that's how many LEDs are on your 8x8 board!), then hit the Upload icon. Once it's uploaded, you should see every LED light up, one after another. Take note of the path it traces, because we'll be using it really soon!

If your code DIDN'T upload and you hit an error, don't fret. Hit that "copy error message" button and create an [Issue](https://github.com/JaredTheWolf/OpenSourceProtogenCollection/issues) or message me on [Telegram](https://t.me/JaredTamana).

Alright. Ready for the next bit? See you on the next page!