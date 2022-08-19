# 3D printing

## Items used
- I printed everything on an Ender3 v1 Pro.  There is nothing specific to that printer so any filament printer with a sufficient bed size should would.
- [Clear PLA filament](https://www.amazon.com/gp/product/B07ZNG4L9P/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1) for the "backing"/"backlit" area.
  - The specific one I used is not listed on Amazon anymore.  But I suspect that any 'clear' PLA should be ok.  None of them will print "crystal" clear.  But we want some diffusion to make the lights look better.
- [Black PLA](https://www.amazon.com/gp/product/B00J0ECR5I/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1) for the "hexagon inserts".
  - I think you could use just about any color you wanted here.
- Clear Gorilla Glue
- Hot glue

## Assembly

The panel itself is made of 3 different types of pieces.

- The "backing" / backlight

This makes up most of the actual "panel".  They print in tiles and you glue them together to make a panel that is the size you want.

<a href="media/prototype/backplane.jpg"><img src="media/prototype/backplane.jpg" width=500/></a>

- The hexagon inserts

These insert into the holes in the panels to finish off the front of the panel itself.
<a href="media/prototype/hexagon_insert_top.jpg"><img src="media/prototype/hexagon_insert_top.jpg" width=500/></a>
<a href="media/prototype/hexagon_insert_bottom.jpg"><img src="media/prototype/hexagon_insert_bottom.jpg" width=500/></a>

- The connectors

These are 'lego brick' looking tabs.  They are used to anchor two 'backing' panels together so they stay flat.  I used clear gorilla glue to attach the tabs to panel tiles.

<a href="media/prototype/connector.jpg"><img src="media/prototype/connector.jpg" width=500/></a>
<a href="media/prototype/backplane_connected.jpg"><img src="media/prototype/backplane_connected.jpg" width=500/></a>

You connect the tiles to form rows and columns.

<a href="media/prototype/backplane_row.jpg"><img src="media/prototype/backplane_row.jpg" width=500/></a>

# Electronics

## Items used

- [Teensy 2.0 micro controller](https://www.pjrc.com/store/teensy.html)
  - They seem to be out of stock from the main website.  But you could use any of the regular [Arduino Dev Boards](https://store-usa.arduino.cc/collections/boards)
- [LEDs for the light strips](https://www.amazon.com/dp/B01DC0J0WS?psc=1&ref=ppx_yo2ov_dt_b_product_details)
  - This is the most painful part of the prototype.  I hand soldered all these individual LEDs into custom strips.  If you don't know how to solder, this is not a good project to start with.  If you do know how to solder, then you know how much work this is, so use your best judgement!
- Power for the project
  - I followed the [Adafruit Neopixel guide](https://learn.adafruit.com/adafruit-neopixel-uberguide/powering-neopixels) to power the board.
  - I purchase the stuff I needed from AdaFruit

## Firmware
There is no precompiled firmware for the board.  The Arduino IDE sketch is in the project repo.  The code is not extensive and should be pretty easy to modify.

# Physical Assembly

- I glued the entire "backing" panels together to create a panel about 2 feet x 2 feet (See [Assembly](#Assembly))
- I inserted all my "hexagon inserts" into the panel and used some hot glue to secure them to the panel.
<a href="media/prototype/hot_glue_application.jpg"><img src="media/prototype/hot_glue_application.jpg" width=500/></a>

- I used some "JB Weld" epoxy to glue some square dowels along the 4 edges of the printed panel.
  - This gave the panel some extra structural strength
  - This also gave a good place to add a hook for hanging the panel
- Stand-off hooks for the LED strips
  - I made some simple standoff hooks from modeling wired found at a local craft store.
  - I hot glued them to the center of each of the "hexagon inserts".
- Routing the LEDs
  - The LEDs start with your first led in the "top left" corner if you are looking at the front of the panel.
    - You mount them on the back, so if the panel is face down the "top right" corner is where you start.
  - The strip just zig-zags back-and-forth for each row
<a href="media/prototype/wired_rows.jpg"><img src="media/prototype/wired_rows.jpg" width=500/></a>

- "Cabinet"
  - I added some [Shelf L-brakets](https://www.homedepot.com/p/Everbilt-8-in-x-10-in-White-Shelf-Bracket-15252/202034282?source=shoppingads&locale=en-US&&mtc=SHOPPING-CM-CML-GGL-D25H-025_004_BUILDER_HARD-NA-Kwikset-NA-Smart-2998718-NA-NA-NA-NBR-NA-NA-NA-BuildersHardware_PL1&cm_mmc=SHOPPING-CM-CML-GGL-D25H-025_004_BUILDER_HARD-NA-Kwikset-NA-Smart-2998718-NA-NA-NA-NBR-NA-NA-NA-BuildersHardware_PL1-71700000097018949-58700007901752696-92700071840655411&gclid=CjwKCAjw6fyXBhBgEiwAhhiZsnWf1H-IfmHSBjDYQ5eew4-MSksgoSaBnngT6u2fEUrx0g6bDAFZMxoCl8UQAvD_BwE&gclsrc=aw.ds) to my wall.
  - The panel just hangs off the front of that 'shelf'.