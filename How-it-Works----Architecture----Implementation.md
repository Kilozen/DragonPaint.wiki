# How it Works 

This uses the **Löve2D (L2d)** framework for graphics and I/O.  
It is based on the LuaJIT compiler so the underlying language is **Lua 5.1** (current Lua is 5.4) 

When started, the L2d ~engine first calls a file, always named: **main.lua**  
We just use that as a stub, to call **our main** file:  **DragonPaint.lua**  

By default, L2d calls 3 main callback functions, which you can see in the code: 
* function **love.load()** -- this is where Love2D does it's FIRST initialization. (one time) 
* function love.update(dt) -- Love2D calls this 60 times per second. (currently NOT used in DragonPaint) 
* function **love.draw()** -- Love2D calls this 60 times per second. 

Other callbacks may also be used, such as: 
* function love.keypressed(key) -- to catch keyboard input, such as [esc] to exit. 

Pressing [space] randomly re-colors the regions of the dragon image. 

## How the images are colored. 
To "color" the image regions, EvaDevo drew a black outline dragon on a transparent background, in an ordinary drawing program. 
Then she created several image layers, and on the first layer, filled the "primary" body regions with white, and saved that image as ~"Primary.png"  
That process was repeated for the "Secondary" and "Tertiary" regions (white image region layers / separate .png files). 

When L2d "draws" an image, it uses the current setColor, so calling .setColor, followed by .draw will change the color of a white region:  
love.graphics.**setColor**( unpack(DraImgList.primary.color) )  
love.graphics.**draw**(DraImgList.primary.image, xloc, yloc, 0, xscale, yscale)  

So, the the image region objects, and the current color of each region must be stored in a table (**DraImgList**), and refreshed each 60Hz draw cycle. 
(This app does not really need 60Hz speed... perhaps we'll drop the framerate.) 

