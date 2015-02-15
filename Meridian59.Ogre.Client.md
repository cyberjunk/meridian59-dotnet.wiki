# Meridian59.Ogre.Client

## Description
A new 3D client for the classic MMORPG <a href="http://www.meridian59.com">Meridian 59</a> and <a href="http://openmeridian.org">OpenMeridian</a>. The client still has alpha state, but it has become almost fully playable by now. Except for a few 3D models (with particles) and some new roomtextures this client builds on the legacy (BGF, ROO, WAV) resources. Make sure to check out the <a href="https://github.com/cyberjunk/meridian59-dotnet/wiki/Videos">videos</a>.

<img src="https://googledrive.com/host/0B-6rsj6uHlolV2ZGMjNQLUZiLXc/ogreclient_newscreen1.PNG" alt="Screenshot" />

## Requirements
### Hardware / OS
  * Windows XP or later
  * A SSE2 capable CPU (Intel P4/AMD Athlon64 - or later)
  * 32-Bit color displaysettings
  * A moderate powerful GPU (Radeon HD / Geforce 8 / Intel HD)

### Software
You need to have at least Microsoft .NET 4.0 installed. Win8/8.1 have a decent version out of box installed. Windows 7 and Vista users may need to update their system to the latest version and for Windows XP <a href="http://www.microsoft.com/en-us/download/details.aspx?id=24872">this</a> is the last available one.

## Downloads
<table>
<tr>
<td>
  <b>OpenMeridian/103</b>
  <table>
  <tr>
    <td>Version</td>
    <td>Published</td>
  </tr>
  <tr>
    <td><a href="https://googledrive.com/host/0B-6rsj6uHlolUWdqRHFnWGNma2M/Meridian59.Ogre.Client/1.0.3.4/OgreClient.zip">1.0.3.4</a></td>
    <td>2015/02/15</td>
  </tr>
  </table>
</td>
<td>
  <b>Meridian59/101</b>
  <table>
  <tr>
    <td>Version</td>
    <td>Published</td>
  </tr>
  <tr>
    <td><a href="https://googledrive.com/host/0B-6rsj6uHlolUWdqRHFnWGNma2M/Meridian59.Ogre.Client/1.0.3.4/OgreClient-VANILLA.zip">1.0.3.4</a></td>
    <td>2015/02/15</td>
  </tr>
  </table>
</td>
</tr>
</table>

<a href="https://googledrive.com/host/0B-6rsj6uHlolX2pYSlVmV1BBdk0">All downloads</a>

## Changelog
See <a href="https://github.com/cyberjunk/meridian59-dotnet/wiki/Meridian59.Ogre.Client-ChangeLog">wiki</a>

## How-To Run
 + Make sure you fulfill the requirements (Software/Hardware). See above.
 + Download the latest available build for your server (101/102 or 103)
 + Extract the folder in the zip to a location your user has full access to (e.g. Desktop, Documents, ...)
 + Run *Meridian59.Ogre.Client.exe* from either *x86* or *x64* subfolder.
 + Click the "Options", go to *Engine* and make sure proper window dimensions are set.
 + Login and enjoy.
 + If you experience any issues, make sure to read the *Issues/FAQ* chapter below.

## Engine
This client builds upon an open-source engine stack which is hosted in another github <a href="https://github.com/cyberjunk/meridian59-engine">repository</a>.
It is linked as a submodule in folder *Engine*.

## Missing features (1.0.3.3)
This is a list of features still missing, incomplete or at least not 100% working.

 * Water wading (slow down, wading sound)
 * Mini-Games (chess)
 * Some weather effects (sandstorm)
 * Proper sector lightning
 * Lights in general
 * Object bouncing, flickering, blinking
 * Texture scrolling speeds
 * ...

## Issues / FAQ
  * If the game crashes at startup, it may tell you itself you are missing the _.NET Framework 4_ (or later) dependency.
  * If Windows prevents you from executing the exe with a warning about it being downloaded from the Internet, then right-click the exe, go to properties and allow it to run by using the checkbox there.
  * If the game crashes at game-window initialization, make sure your GPU/display is set/capable of 32-Bit colors (may be an issue on VMs).
  * If the game crashes early at initialization, make sure you have put the game folder in a trusted/writeable location like "Desktop" or "Documents" (if in doubt). No UNC paths like \\server\\folder for example!.
  * If you run your own builds from the SVN respository structure, make sure you have copied the not included BGF files. They are shipped with downloads, but are not stored in this repository!
  * Moving the game-window across displays will create a big lagspike.
  * If you crash the loading-bar end. Try to disable the new-sky in the Options.
  * If you have some heavy texture issues. Try disabling mipmaps in the Options.

If you still experience issues, please open an *issue* here in github with detailed info about the crash. Include your file *Ogre.log* and *CEGUI.log* from the application directory. Also attach the errormessages from OgreClient in your windows <a href="http://en.wikipedia.org/wiki/Event_Viewer">application log</a>.

## Camera / Mouse
The game is switchable between 1. person and 3. person cameramode by zooming in and out (mouse-wheel). You can enable mouse-look by keeping the left (orbit around you) or right (turn with camera) mousebutton pressed. Press both to move forward and turn with camera. Click the left button to target something in the world or use it in the overlay UI as expected. Click the right button to perform the assigned action on the currently mouseover/highlighted object (this action is assignable in launcher options).

## Keybinding
The keybinding is highly customizable. By default movement and rotation is done by W,A,S,D,Q,E keys. You can select the next attackable target by TAB and open doors (mapchange) by N.

The row of numeric keys (1-0) on the keyboard is assigned to ActionButtons 1-10 which are unset by default. These are ment to be used with the 'average' kind of spells (like super-strength, eagle eye etc.).

<table>
<tr>
  <td><b>Action Num</b></td>
  <td><b>Key</b></td>
  <td><b>Performs</b></td>
  <td><b>Notes</b></td>
</tr>
<tr>
  <td>1 - 10</td>
  <td>1-10</td>
  <td>free</td>
  <td>default spellbuttons</td>
</tr>
<tr>
  <td>11 + 12</td>
  <td>H</td>
  <td>free</td>
  <td>double assigned (ex: robe+ivy)</td>
</tr>
<tr>
  <td>13</td>
  <td>SPACE</td>
  <td>Attack</td>
  <td>This might feel strange, alternatively CTRL?</td>
</tr>
<tr>
  <td>14</td>
  <td>R</td>
  <td>Rest</td>
  <td></td>
</tr>
<tr>
  <td>15</td>
  <td>G</td>
  <td>Get</td>
  <td></td>
</tr>
<tr>
  <td>16</td>
  <td>I</td>
  <td>Inspect</td>
  <td></td>
</tr>
<tr>
  <td>17</td>
  <td>U</td>
  <td>Use/Activate</td>
  <td></td>
</tr>
<tr>
  <td>18</td>
  <td>B</td>
  <td>Buy</td>
  <td></td>
</tr>
<tr>
  <td>19</td>
  <td>T</td>
  <td>Trade</td>
  <td></td>
</tr>
<tr>
  <td>20</td>
  <td>F</td>
  <td>free</td>
  <td>good hotkey</td>
</tr>
<tr>
  <td>21</td>
  <td>C</td>
  <td>free</td>
  <td>good hotkey (ex: dazzle)</td>
</tr>
<tr>
  <td>22</td>
  <td>V</td>
  <td>free</td>
  <td>good hotkey (ex: purge)</td>
</tr>
<tr>
  <td>23 + 24</td>
  <td>J</td>
  <td>free</td>
  <td>double assigned (ex: armor+helm)</td>
</tr>
</table>

<img src="https://googledrive.com/host/0B-6rsj6uHlolV2ZGMjNQLUZiLXc/defaultbinding.PNG" alt="DefaultKeyBinding ActionButtons" />

## Reference system table
<table>
<tr>
  <td><b>TYPE</b></td>
  <td><b>CPU</b></td>
  <td><b>RAM</b></td>
  <td><b>GPU</b></td>
  <td><b>OS</b></td>
  <td><b>WORKS</b></td>
</tr>
<tr>
  <td>Desktop</td>
  <td>AMD FX-4100 4GHZ</td>
  <td>16GB</td>
  <td>NVIDIA GTX660</td>
  <td>WIN8.1 x64</td>
  <td>Perfect</td>
</tr>
<tr>
  <td>Notebook</td>
  <td>INTEL CORE2DUO 2GHZ</td>
  <td>4GB</td>
  <td>ATI X1700</td>
  <td>WIN7 x64</td>
  <td>Heavy Texture issues on NonPow2 textures</td>
</tr>
<tr>
  <td>Netbook</td>
  <td>INTEL ATOM DUAL 1.5GHZ</td>
  <td>1GB</td>
  <td>NVIDIA ION2</td>
  <td>WIN7 x64</td>
  <td>Slow but basically OK</td>
</tr>
<tr>
  <td>Netbook</td>
  <td>INTEL ATOM SINGLE 1.66GHZ</td>
  <td>1GB</td>
  <td>INTEL GMA945</td>
  <td>WINXP x86</td>
  <td>Runs, but too slow, also texture issues on NonPow2</td>
</tr>
</table>

## More Screenshots

<img src="https://googledrive.com/host/0B-6rsj6uHlolV2ZGMjNQLUZiLXc/ogreclient_newscreen2.PNG" alt="Screenshot" />


[![Analytics](https://ga-beacon.appspot.com/UA-42144650-1/meridian59-dotnet/Meridian59.Ogre.Client?pixel)](https://github.com/cyberjunk/meridian59-dotnet)