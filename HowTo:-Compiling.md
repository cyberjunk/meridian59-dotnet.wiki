# Preparing environment

To compile this project I've used a Microsoft Visual Studio (C#) 2012 in Ultimate edition, but I think this could be done with Express one. Once you downloaded the Visual Studio (links at bottom of this Wiki-page), you have to dump the project from GitHub to your localhost machine. To do this, simply click on [this](https://github.com/cyberjunk/meridian59-dotnet/archive/master.zip), [this](https://github.com/cyberjunk/meridian59-engine/archive/master.zip) and this [this](https://github.com/cyberjunk/meridian59-resources/archive/master.zip). All of these archives weight about 1GB, so be ensure that your ISP didn't block a huge traffic. Once you downloaded, unarchive **meridian59-dotnet-master.zip** in any directory you need. Then, jump in that directory and you'll find few more folders. You exactly need the **Resources** and **Engine** one. Extract the contain of **meridian59-engine-master.zip** to Engine and **meridian59-resources-master.zip** to Resources folder. When you finished, follow to home directory of source code and you'll find a file called **Meridian59.sln**. Open it.

# Compiling the source code

When the solution is loaded-up, the first thing you need to do is to compile the **Meridian 59 Library**. On your right you will find the folder-like thing called **Meridian59**. Right click on it and choose **Build**. The Library should be compiled now. The exactly thing you need, is to verify if there any errors on compiling. If their persist, check your **Build Config** and if it setted to **Any CPU**, change it to **x86** or **x64** dependecates on machine you running on. Repeat this action with all of the folders you see on your right. If you won't do that, you can use another way. Just press right click on the home project folder you'll see on your right and choose **Build All**. The compilation is now finished.

# Links and downloads

[Microsoft Visual Studio 2012 Ultimate (30-day trial)](https://microsoft.com/en-us/download/confirmation.aspx?id=30678)

[Microsoft Visual Studio 2012 Express (Free)](https://microsoft.com/en-us/download/details.aspx?id=34673)

_Wroten by Purixi in 2015 year. All rights on source code going to Sha'Krune and Meridian 59 team for publishing source code of game._