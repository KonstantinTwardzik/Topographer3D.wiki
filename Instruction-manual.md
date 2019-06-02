# How to use Topographer3D?

If you start the application you will see the main window, displayed in the home section.
On the right side you will see your Terrain Settings Menu. Here you can set all parameters that describe your Terrain and make it Unique.

![Terrain Settings Menu](https://i.imgur.com/8jVO3rP.png) 

## Apply Noise
You will always start with applying a **Noise**, since it's the foundation of all Terrains. To change the parameters simply unfold the e.g OpenSimplexNoise tab. You will get all parameters as sliders you can simply adjust. To apply the noise hit the Noise button underneath the settings. 

## Apply Erosion
If you like the basic shape, the noise has generated, you want to do a **Erosion** on top of it. To do so you have to go through the same procedure as applying the noise. If you want to do multiple Erosions with different setting on top of each other, you can simply tick the **Erode on top of previous Erosion** Checkbox, which is the last option in Erosions tab.

## Apply Colors
If you like the terrain you got so far, you can finalize it by selecting a gradient in the Map Colors tab and applying it with the **Colorize** button. You have two options to adjust the colorization. First you can **Color Shift** through the selected gradient to get different shades and second you can Invert the Color application by ticking the checkbox ** Invert Color Application**

## Export Maps
If you like the result you got, you can export the height-map and the albedo-map as a PNG file through: **File->ExportMaps**

## Additional Settings
![Main Menu](https://i.imgur.com/gs3QSpD.png)

In the main menu u can additionally change the resolution of the Terrain: **Terrain->Detail Resolution->Resolution Size**
and the preview height (will not affect the resulting height-map): **Terrain->Detail Resolution->Height**

## List of Shortcuts:
* New file:       (Ctrl+N)
* Quit            (Ctrl+Q)
* Export Maps     (Ctrl+E)
* Noise           (Alt+N)
* Erode           (Alt+E)
* Colorize        (Alt+C)
* Generate All    (Alt+A)
* Resolution 256  (Ctrl+1)
* Resolution 512  (Ctrl+2)
* Resolution 1024 (Ctrl+3) (Experimental)
* Resolution 2048 (Ctrl+4) (Experimental)