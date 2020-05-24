Say you want to create a particle effect on your display. There are a couple of ways of doing this:

- LEDMatrix has a function called `DrawPixel` which takes x and y coordinates along with the pixel colour
- FastLED can assign individual pixels using `CRGB[index]`
- I've also created a wrapper function, `singleLED`, that can use LEDMatrix's implementation but accepts the index instead of coordinates, and can also delay at the same time. This makes for neat and efficient code.

```
// Purpose: Draws a single LED, then delays. Good for particle effects.
// Accepts: int index of LED, long int hex code, int time to delay after drawing (optional)
// Returns: Nothing
void singleLED(int number, long int colour, int delaytime = 0) {
  ledmatrix.DrawPixel(floor(number / 8), (number % 8), colour);
  FastLED.show();
  delay(delaytime);
}
```

So, if I wanted to draw a pixel at `2, 3` (index `13`), I can use one of the following.

`ledmatrix.DrawPixel(2, 3, 0xFFFFFF);`

`leds[13] = 0xFFFFFF;`

`singleLED(13, 0xFFFFFF);`