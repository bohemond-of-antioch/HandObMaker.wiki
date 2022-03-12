# Getting started
1. Load an image by clicking Load in Source image (BigOb) group
1. Set the grip/center of the item
    
    * One handed items usually work best with setting it at the handle
    * Two handed items work best with somewhere in the center
1. Set transformation options, the **Two handed** and **Horizontal** usually make sense in only one way for an image
1. Export in the palette of your choice
# Details
# Source image (BigOb)
### Supported images
PNG files with maximum dimensions of 32x48 pixels.
### Item size
This is the size of the item in game terms, it is automatically detected based on the image, but you can change it.
### Thickness
This is the base thickness of the rendered HandOb.
### Mirror, Flip
Makes a transformation on the source image. Can be useful with some images.
### Find center
Find the center of the image based on the bounding box calculated from pixels.
### [[Advanced options]]
You can set a more detailed 3d profile here and some additional textures.
# HandOb
## Transformation
### Two handed
This must be checked for two handed items, the HandObs for two handed items and one handed items are significantly different.
### Horizontal
Check this if your BigOb is drawn "Standing up".
### Scale
Keep it reasonable.
### Vertical aspect
This is in a sense a height of the eye point. The default 85% seems to work best, but not always.
## Masking
### Mask hand
Mostly useful for one handed items. It clears the pixels around the grip.
### Hand size
The height of the cleared Hand mask in pixels.
## Pixelation
### Coloring method
* Last
    
    Simply put, the last pixel transformed will be the one that is rendered. Fast and keeps the colors completely intact.
* Average

    The pixels colors are added up and averaged. Does not keep the palette colors, but may produce better result. Provided it holds after being converted back to XCom palette.
### Average options
How the Average method does its thing.
## Export
You can export either the 32bpp image, or in the UFO EU or TFTD palette. The export is a single file with the 8 rotations side-by-side.
## [[UnitSprite Studio Integration|Integration with UnitSprite Studio]]
If you load up a supported unit in UnitSprite Studio, you can view the results directly there.
# FloorOb
## Tranformation
### Scale
The vertical size is given by scale and original image. The horizontal size is given by Thickness. Don't be afraid to use different Thickness for HandOb and FloorOb.
### Horizontal
The appropriate value depends on the BigOb.
## Export
You can export either the 32bpp image, or in the UFO EU or TFTD palette. The export is a single file with the HandOb image.
# Files
This is a small feature to hold your settings. It saves all the settings that can be used, except Mirror and Flip. You can bring up the Recent projects by double clicking them in the list.