## Introduction
<a href="https://github.com/cyberjunk/meridian59-dotnet/wiki/Meridian59.Ogre.Client">The new 3D client</a> is able to load high-quality 32-Bit room-textures (stored in PNG) instead of the legacy 256 color textures (stored in BGF).

## Rules
 * Name your PNG correctly (see output files of tool below)
 * Must keep the aspect ratio and rotatation of the original BGF image
 * Use Power-Of-Two scaled widths and heights whenever possible
 * Put your PNG in the */resources/roomtextures* folder

## Tool: Texture Extracter
You can use this <a href="https://googledrive.com/host/0B-6rsj6uHlolV2ZGMjNQLUZiLXc/TexExtract-1.0.zip">Tool</a> to easily extract all textures referenced in a specific ROO file into a bunch of transparent 32-bit PNG images. The tool requires you to specify 3 paths:

 * Path of ROO file to work with
 * Path to a directory containing all "grdXXXXX.bgf" files 
 * Path where to store extracted PNGs

<img src="https://googledrive.com/host/0B-6rsj6uHlolV2ZGMjNQLUZiLXc/roomextracter.PNG" alt="Screenshot1" />

## Steps for replacing a texture
  * Chose a ROO file to create textures for.
  * Use the tool above to extract the textures.
  * Chose a texture which is not yet replaced.
  * Find a better, high quality variant from a free source (<a href="http://www.texturemate.com/">Link1</a> <a href="http://www.goodtextures.com">Link2</a> <a href="http://www.mb3d.co.uk/mb3d/maxTextures_Home_-_Free_Seamless_and_Tileable_High_Res_Textures.html">Link3</a>) that matches the style of the original image as much as possible.
  * Rotate the new image correctly (90°)
  * Cut or scale it to the aspect ratio of the original image.
  * Scale it to an appropriate size (~ <= 1024x1024)
  * Possibly turn it into a seamless texture (if repeated/tiled).

## Example
**Old BGF texture (grd09575-0.png)**<br>
Size: 64x64<br>
Ratio: 1:1<br>
<img src="https://googledrive.com/host/0B-6rsj6uHlolV2ZGMjNQLUZiLXc/grd09575-0.png" alt="Screenshot1" />

**Example replacement (untouched)**<br>
Size: 3888x2592<br>
Ratio: 1.5:1<br>
<img src="https://googledrive.com/host/0B-6rsj6uHlolV2ZGMjNQLUZiLXc/examplereplace.jpg" alt="Screenshot2" />

**Example replacement (cutted, rotated, scaled)**<br>
Size:1024x1024<br>
Ratio: 1:1<br>
<img src="https://googledrive.com/host/0B-6rsj6uHlolV2ZGMjNQLUZiLXc/examplereplacement2.png" alt="Screenshot2" />