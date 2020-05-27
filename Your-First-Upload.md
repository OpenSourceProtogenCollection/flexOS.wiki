Your 8x8 matrix is wired, and now you want to see it come to life! 

First, if you bought one of the Arduino "knockoffs" that I recommended, you'll need to install the CH340 driver so your computer will recognize the microcontroller. [Drivers can be found on this page.](https://sparks.gogo.co.nz/ch340.html)

Let's plug your microcontroller into the computer and launch the Arduino IDE.

Once it's launched, the first thing you want to do is head into Tools and select your board. Next, head to Tools > Port and select your port. Don't know which port? Easy - unplug your microcontroller, close the menu, and reopen it. Whichever port disappeared is the one you want to select.

![Selecting a board in Arduino IDE](https://i.postimg.cc/WzMF7kWx/screenshot-4.png)

At this point, if you haven't downloaded this repo, go ahead and do that. Extract the ZIP to somewhere suitable, then go to File > Open and browse to `arduino/blink/blink.ino`. In the software world, we have this program known as Hello World, every programmer's first program, that says hello. In the hardware world, the equivalent is a blinking LED.

![Installing the FastLED library from the Library Manager](https://i.postimg.cc/kGKR53CW/screenshot-16.png)

Head up into Tools > Manage Libraries and search for and install the FastLED library. This library does a lot of the heavy lifting in our code.

Now, head over to [this GitHub repo](https://github.com/Jorgen-VikingGod/LEDMatrix) as well as [this one](https://github.com/AaronLiddiment/LEDText). On each of them, click "Clone or download" and then "Download ZIP". Once they're downloaded, open up the ZIP files and extract the CONTENTS of the folder inside to your IDE's libraries folder, usually found at `{your-user-directory}\Documents\Arduino\libraries` on Windows or `/home/{user}/Arduino/libraries` on \*nix. macOS users, you'll have to figure that one out for yourself by going to Sketch > Show Sketch Folder and then going up one level.

![The folder structure of the Arduino IDE libraries folder on Windows](https://i.postimg.cc/d0PX7GGd/screenshot-17.png)

Your paths should look like `Arduino\libraries\LEDMatrix` and `Arduino\libraries\LEDText`.

![Changing the number of LEDs in an Arduino blink sketch](https://i.postimg.cc/8P4sPDqd/screenshot-5.png)

Find the line that says `#define NUM_LEDS 256` and change `256` to `64` (because that's how many LEDs are on your 8x8 board!), then hit the Upload icon. Once it's uploaded, you should see every LED light up, one after another. Take note of the path it traces, because we'll be using it really soon!

![Upload button in Arduino IDE](https://i.postimg.cc/C5FYWnM3/screenshot-6.png)

If your code DIDN'T upload and you hit an error, don't fret. Hit that "copy error message" button and create an [Issue](https://github.com/JaredTheWolf/OpenSourceProtogenCollection/issues) or message me on [Telegram](https://t.me/JaredTamana).

Alright. Ready for the next bit? See you on the next page!