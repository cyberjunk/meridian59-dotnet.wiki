## Description
BgfEditor is a tool designed to handle BGF files. BGF files are containers storing compressed images and additional data. 

<img src="https://googledrive.com/host/0B-6rsj6uHlolb1lQTG9ETUIyZ0E/bgfeditor1.png" alt="Screenshot" />

## Details
Offers the following features:

  * Load a BGF file
  * Edit the content of an BGF file
  * Create a new BGF
  * Save BGF in different versions (V9/CRUSH, V10/ZLIB)
  * Export to BMP/XML
  * Batch tasks for export/convert
  * View and compare Meridian's color palettes
  * Test an animation of this BGF

*Note*: You need a proprietary compression library file "crush32.dll" to handle older V9 files or to use any other crusher involving feature mentioned above. You can get this file from an old Meridian 59 client.

## Download
<table>
<tr>
  <td><b>Version</b></td>
  <td><b>Published</b></td>
</tr>
<tr>
  <td><a href="https://googledrive.com/host/0B-6rsj6uHlolTmt1ODUyQUM4RHM/1.2.0.0/net-4.0-x86/BgfEditor.zip">1.2.0.0</a></td>
  <td>2016/01/12</td>
</tr>
</table>

<a href="https://googledrive.com/host/0B-6rsj6uHlolTmt1ODUyQUM4RHM/">All downloads</a>

## GIMP palette
<a href="https://googledrive.com/host/0B-6rsj6uHlolV2ZGMjNQLUZiLXc/Meridian59.gpl">Download</a> the Meridian 59 default palette in GIMP palette format (.gpl).

## More Screenshots
<img src="https://googledrive.com/host/0B-6rsj6uHlolb1lQTG9ETUIyZ0E/bgfeditor2.png" alt="Screenshot" />

## Changelog
**1.2.0.0**
 * Added support for converting BGF from very early Vale of Sorrow edition.
 * Added support to import frames from various formats (JPG/PNG/BMP, 8-Bit/24-Bit/32-Bit)

**1.1.0.0**
 * Allow passing file to open by commandline argument (can use 'open with' double-click in explorer)
 * Added an icon to the exe file and window
 * Correctly recognize 'crush32.dll' file also if in system32 (x86) or syswow64 (x64) folder

**1.0.9.0**
 * Fixed issues with input controls such as 'Name' and others in the 'Settings'. These were not correctly loaded from file and not correctly saved.
 * Correctly unset old images from last file, when a new file is created or loaded.

**1.0.8.0**
 * Fixed mass-export to BMP/XML (thx to Keen)
 * Added "BGF name" textbox in "Settings" window (this is an internal name and usually only set for grdXXXXX.bgf files)
 * Fixed a bug preventing user from editing hotspot values

**1.0.7.0**
 * Added last 4 missing palettes (RAMP UP/DOWN)
 * Set BGF default shrink to a valid 1 instead of 0

**1.0.6.0**
 * Renamed menu entry "Tasks" to "Tools"
 * Added palette viewer/comparer (menu->tools->compare palettes). This tool shows two of the available palettes the game uses to colorize objects.
 * Improved color palette selection combobox (num + name)
 * Improved Animation Test: Added other animation types "None" and "Once".
 * Supports (almost?) all color palettes the game has.
 * Removed popup warning for missing crush32.dll (About box shows if it was found or not)
