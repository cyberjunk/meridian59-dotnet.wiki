##Description
<a href="https://github.com/cyberjunk/meridian59-dotnet/tree/master/Meridian59">This</a> core-library (shipped as *Meridian59.dll*) can be considered a .NET based framework for <a href="http://www.meridian59.com">Meridian 59</a> and <a href="http://openmeridian.org">OpenMeridian</a>. It's a C# port of the protocol-, client- and other parts of the official C codebase. It is linked by all the other applications to provide a shared and portable core.

  * **Namespace Meridian59.Protocol**: <br> A network interface to connect and talk to a M59 server from a C# application. *ServerConnection* class has its own workthread and communicates with the server by exchanging GameMessages. Classes *MessageParser* and *MessageController* implement the parsing of GameMessage instances from raw TCP stream, while classes *CRCCreator* and *PIDecoder* implement the protocol protection. The class *MessageEnrichment*, which als has its own workthread, can be used in a pipe between your client app and the NetworkClient, to do message/model enrichment (resource-loading and other preprocessing steps).

  * **Namespace Meridian59.Data**: <br> A data/models layer including various model classes like class *RoomObject* and list classes for them, like *RoomObjectList*. The class *DataController* can be used to store and update all necessary information at runtime, it basically includes instances of all list classes and is ment to handle all flowing GameMessages by its Message handlers. The properties (and their datatypes) of the model classes mostly derive from what is transferred in the protocol. Most models and lists support two-way binding by <a href="http://msdn.microsoft.com/en-us/library/system.componentmodel.inotifypropertychanged.aspx">INotifyPropertyChanged</a> and <a href="http://msdn.microsoft.com/en-us/library/system.componentmodel.ibindinglist.listchanged.aspx">IBindingList.ListChanged</a> interfaces/events, so you can make your UI element (View) automatically respond to changes in a datasource (Model). The serialization and deserialization from and to raw bytes is done by implementing IByteSerializable.cs interface.

  * **Namespace Meridian59.Files**: <br> Classes to read, manipulate and save resource files. Class *RooFile* allows to read, manipulate and write the contents of a ROO file. Also provides easy access to vertexdata like Points (3D) and UV-coordinates (2D) of any room element (sectors, wallparts). Class *BgfFile* implements loading, manipulating and saving the contents of a BGF file. Class *RsbFile* let's you load and save the game's string-dictionary. And finally class *BsfFile* allows extracting and merging the PNG files from the BSF containers. The class *ResourceManager* is made to easily access and manage a full set of resource files.

  * **Namespace Meridian59.Client** <br> *BaseClient* class is an abstract implementation of a game client. It uses all the components described above to provide an easy-to-extend skeleton of a custom client (also see variants *RootClient* and *SingletonClient*).

## Dependencies
 + .NET 4: <a href="http://msdn.microsoft.com/en-us/library/system.aspx">System</a>
 + .NET 4: <a href="http://msdn.microsoft.com/en-us/library/system.xml.aspx">System.Xml</a>
 + .NET 4: <a href="http://msdn.microsoft.com/en-us/library/system.drawing.aspx">System.Drawing</a> (can be disabled)
 + crush32.dll (optional) 

## Platforms
This library was successfully tested with the following CLR:
 * <a href="https://en.wikipedia.org/wiki/.NET_Framework">Microsoft .NET</a> (Windows)
 * <a href="https://en.wikipedia.org/wiki/Mono_%28software%29">Mono</a> (Linux)
 * <a href="http://xamarin.com/monoforandroid">MonoDroid</a> (Android)

### Default preprocessor symbols on builds
<table>
<tr>
  <td><b>BUILD/SYMBOLS</b></td>
  <td><b>X86</b></td>
  <td><b>X64</b></td>
  <td><b>ANYCPU</b></td>
  <td><b>WINCLR</b></td>
  <td><b>DRAWING</b></td>
  <td><b>CONCURRENT</b></td>
  <td><b>VANILLA</b></td>
</tr>
<tr>
  <td><b>X86</b></td>
  <td>x</td>
  <td>-</td>
  <td>-</td>
  <td>x</td>
  <td>x</td>
  <td>x</td>
  <td>-</td>
</tr>
<tr>
  <td><b>X64</b></td>
  <td>-</td>
  <td>x</td>
  <td>-</td>
  <td>x</td>
  <td>x</td>
  <td>x</td>
  <td>-</td>
</tr>
<tr>
  <td><b>ANYCPU</b></td>
  <td>-</td>
  <td>-</td>
  <td>x</td>
  <td>-</td>
  <td>-</td>
  <td>(x)*</td>
  <td>-</td>
</tr>
</table>

'*' subject to change

### Symbols
<table>
<tr>
  <td><b>SYMBOL</b></td>
  <td><b>Description</b></td>
</tr>
<tr>
  <td>X86</td>
  <td>For x86 builds only! Enables crush32 support (if WINCLR is also set)</td>
</tr>
<tr>
  <td>X64</td>
  <td>For x64 builds only! No effect currently.</td>
</tr>
<tr>
  <td>ANYCPU</td>
  <td>For ANYCPU builds only! No effect currently.</td>
</tr>
<tr>
  <td>WINCLR</td>
  <td>Indicates a Windows platform and enables certain WinAPI wrapping.</td>
</tr>
<tr>
  <td>DRAWING</td>
  <td>Enables or disables classes and methods using System.Drawing namespace.</td>
</tr>
<tr>
  <td>CONCURRENT</td>
  <td>Enables or disables classes and methods using System.Collections.Concurrent namespace.</td>
</tr>
<tr>
  <td>VANILLA </td>
  <td>Must set this for compatibility with the vanilla/official branch.</td>
</tr>
</table>

### Build: Any CPU
This buildvariant is for maximum portability, it does not have WINCLR set. Use it for anything else than a Windows application (monodroid..). It does not use the code from System.Drawing which is not available on mobile platforms and it does not include the code to access crush32.dll. You may want to remove the reference to System.Drawing before compiling.

### Build: x86 / x64
These variants are ment to be used on Windows for x86 or x64 applications. They are basically equal to each other except that x86 supports crush32.dll while x64 doesn't. Both use System.Drawing and provide more features related to BGF/Bitmaps.