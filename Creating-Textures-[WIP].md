## Getting Started
List of Free image editing programs
* [Gimp](https://www.gimp.org/)
The most well known free image editing program
* [Krita](https://krita.org/en/)
My personal recommendation for image editing and drawing
* [Pixlr](https://pixlr.com/) Browser based image editing program
* [Inkscape](https://inkscape.org/en/) Free vector based drawing program

## Terminology
`Texture`: Pictures used in rimworld will mostly be referred to as textures both in this guide and in the game code.

`Draw/Drawing`: When its referred to "Rimworld drawing the image" it means that Rimworld is generating the image for you to see.

`px`: Unit of measurement for picture size. Stands for pixel. Pixels are each individual coloured square which a digital picture comprises of.


## Format
Rimworld only recognizes `.png` files. If you try and use any other file format for your mod textures, Rimworld won't be able to read it and will throw up an error. 

## Shape & Size
Rimworld Textures are usually either 1x1 (e.g. 64x64px) or 2x1 (e.g. 64x128px) in dimension. A majority of vanilla textures have a width/length of either 64, 128, 256 or 512px. Unless specified otherwise with xml, most texture will be resized to the size of a single item/tile/square in rimworld. However feel free to go larger than rimworld vanilla texture sizes, as this tends reflect in quality in-game.
>Todo: Insert comparison of vanilla sizing verse upscaling

## Outlines
>Todo: research lines

## Opacity Glitch Solutions
>Todo: Insert comparison of no solution vs 1% opacity vs blur solution
This glitch doesn't occur in terrain textures.

## Terrain Textures
Floor based textures and ground are referred to as terrain. Terrain textures need to be at least 1024x1024px big or else they will be stretched. When terrain is drawn in game, unlike all other textures which are rescaled, you see 1/16th of the terrain texture per square. For example when you put down tile floor you see this
>insert cropped floor tile
which is actually a small part of the whole texture
>insert full floor tile
<h6 align="right">Written by Sera</h6>