# A Gentle Introduction to QMapShack

This tutorial is intended for those with no experience using QMapShack, and covers only the basic functionality that users will need to get started.  

Once you understand the basics here, you can then rely on the [QMapShack main wiki](https://github.com/Maproom/qmapshack/wiki) for detailed information about the application.


# Installing QMapShack

The QMapShack installer can be downloaded [from github](https://github.com/Maproom/qmapshack/releases).

Installation instructions are also [on github](https://github.com/Maproom/qmapshack/wiki/DocQuickStartEnglish#installation).

The **TL;DR** is to download the installer for the latest release for Windows or OSX and run it as usual (note that you will get lots of warnings about running unsigned applications).  For Linux, you can download a release and manually install it, or use your distro's installer, assuming QMapShack is available in your distro's software repo.


# Configure Window Layout

After you install and launch QMapShack, the first display looks like this:

![image](images/010_Initial_Display.png)

The default display shows all available sub-windows, which is a little overwhelming at first.  I suggest closing off all the sub-windows except for *"Maps"* and *"Workspaces"*.

![image](images/011_Closed_Subwindows.png)

Finally, drag the *"Workspaces"* sub-window over to the left, and position it under *"Maps"*.  

As shown in the "**Welcome**" text, you can grab the handle/titlebar of a sub-window and drag it to a different docking position.

![image](images/012_Drag_Workspace_Subwindow.gif)

With only the *"Maps"* and *"Workspaces"* sub-windows showing, the display is simpler, and includes only what we need to get started.

![image](images/013_Only_Map_and_Workspace_Panels.png)


# Activate Maps

At this point, you probably want to start showing some maps, similar to what you see in most online mapping applications. QMapShack supports several types of maps, though you have to tell it where to look for map files.  You can choose the *"Setup Map Paths"* option under the "**File**" menu, or click the blue link in the *"Give me a path..."* message in the "**Give it a home**" paragraph of the "**Welcome**" text in the main sub-window of the workspace.  

Once you pick a folder location, QMapShack will create several sub-folders it needs.  In the screenshot below, you can see that I chose to create a folder called *"qmapshack"* in my home folder, but you can name it whatever you like and place it wherever you want on your system.  As you can see in the screenshot, QMapShack creates several folders inside the main configuration folder.

![image](images/040_Folder_Config.PNG)

With the *"Maps"* folder configured, you can now use the quick setup feature to add some online maps such as OpenStreetMap.  Click the link *"for impatient users"* in the "**Maps!**" paragraph of the "**Welcome**" text; QMapShack will add some data files to your maps folder.

![image](images/041_Install_Online_Maps.gif)

Once QMapShack reloads the available maps, your display will look like this:

![image](images/042_Online_Maps_Installed_Disabled.png)

Next, right-click on the OpenStreetMap entry in the Maps sub-window and choose to activate it.  QMapShack will start fetching map "image tiles" from the OpenStreetMap server.  This may take a few seconds, but eventually it should load the entire map image.

![image](images/043_Activate_OpenStreetMap.gif)

Once that's working, you can zoom in and out with your mouse scroll wheel or the "+" and "-" keyboard shortcuts.  You can pan the map by clicking and dragging with your mouse, or by using the keyboard arrow keys.

---

**NOTE: The "WorldSat" map that is installed at the time I write this (2023/06/24) is broken!  Read the next section for an easy fix**

---


# Broken "WorldSat" Map

The *WorldSat.wmts* file that currently ships with QMapShack uses *"http"* URLs instead of *"https"* URLs, so it does not work.  To fix that, you can manually edit the *WorldSat.wmts* and *WorldTopo.wmts* files in your Maps folder, or [download replacement files here](https://github.com/Maproom/qmapshack/issues/522#issuecomment-1134207805).

You can edit the files in your *"Maps"* folder using any text editor.  If you really mess them up, just delete the files and have QMapShack reinstall them again.

If you download the *.zip* file from the link, you'll have to unpack the zipped files into your *"Maps"* folder.

In either case, you'll have to right-click the *"Maps"* window and have QMapShack reload the maps.

Once you have the corrected *WorldSat.wmts* map file in-place, you can activate it like any other map.

![image](images/050_Activate_WorldSat.gif)



# Multiple Active Maps

You can enable additional maps by right-clicking them in the *"Maps"* sub-window and choosing *"Activate"*.  

QMapShack layers multiples maps in the order shown in the *"Maps"* sub-window, so the ones lowest in the list are painted above the ones higher in the list. You can adjust the opacity of maps by clicking the black triangle on the left of the map name, and moving the slider as shown below:

![image](images/045_Activate_Multiple_Maps.gif)


# Adding a Garmin Map

If you have a Garmin GPS, you can use its maps with QMapShack.  Connect the GPS unit to your computer via USB and then copy the .img file from the *"Garmin"* directory to your *"Maps"* directory.  In the screenshots below, you can see the files on my Garmin, and the file named *"gmapsupp.img"* that I copied to my QMapShack *"Maps"* directory. 

![image](images/060_Garmin_Files.png)

![image](images/060_Add_Garmin_Map.png)

Once the map is copied into place, you must reload the maps list before you can activate your Garmin map:

![image](images/061_Activate_Garmin_map.gif)


# Adding Google Satellite Map Support

Google clearly forbids using redistributing their mapping data for commercial use, but you are probably okay to make personal use of it.  The WorldSat imagery is so good that you probably don't need to use Google data; however, if you want to use Google imagery, then add a file called something like *"google.tms"* to your *"Maps"* folder, and place this in the file:

    <TMS>
        <Title>Google</Title>
        <MinZoomLevel>1</MinZoomLevel>
        <MaxZoomLevel>22</MaxZoomLevel>
        <Layer idx="0">
            <Title>Google Sat Map</Title>
            <ServerUrl>https://mt.google.com/vt/lyrs=s&amp;x=%2&amp;y=%3&amp;z=%1</ServerUrl>
            <MinZoomLevel>1</MinZoomLevel>
            <MaxZoomLevel>22</MaxZoomLevel>
        </Layer>
        <Copyright>Google</Copyright>
    </TMS>

After you add the file, reload the maps and activate the Google map like any of the other maps discussed in this tutorial.

![image](images/070_Activate_Google_Map.gif)


# Maps For Other Regions

The QMapShack wiki has [map files for other regions](https://github.com/Maproom/qmapshack/wiki/DocMapDemSources#other-regions) that can be downloaded and added to your *"Maps"* folder.

And the QMapShack FAQ has a [great section on map files](https://github.com/Maproom/qmapshack/wiki/DocFaqMaps#user-content-how-to-build-the-url-when-using-wms-via-tms).


# API Key for OpenCycleMaps (and maybe others?)

The default *OpenCycleMap* map displays a watermark about a missing API key.  

![image](images/080_OpenCycleMap_Without_API_Key.png)

If that bothers you, sign up for a *"Hobby Project"* account at [Thunderforest](https://www.thunderforest.com/) and get your API key from your user dashboard.  Once you have the API key, edit the *"OpenCycleMap.tms"* file in your map folder and add the 32-character API key to the URL as shown below.  Note that *"abcdef01234567890123456789abcdef"* is not a real API key!

    <TMS>
        <Title>Opencyclemap</Title>
        <MinZoomLevel>1</MinZoomLevel>
        <MaxZoomLevel>1024</MaxZoomLevel>
        <Layer idx="0">
            <ServerUrl>https://tile.thunderforest.com/cycle/%1/%2/%3.png?apikey=abcdef01234567890123456789abcdef</ServerUrl>
        </Layer>
        <RawHeader>
            <Value name="User-Agent">QMapShack</Value>
        </RawHeader>
        <Copyright>Map data: (c) OpenStreetMap contributors, ODbL | Rendering: (c) OpenCycleMap , CC-BY-SA</Copyright>
    </TMS>

After you modify the *"OpenCycleMap.tms"* file, reload the maps folder as usual, and then activate the *OpenCycleMaps* map.  You should no longer have the API key watermark on the map tiles.

![image](images/080_OpenCycleMap_With_API_Key.png)

Thunderforest provides some other useful maps, and most of them also require an API key for clean map tiles.



# TO DO

- YouTube version of the tutorial
- Importing tracks from a Garmin GPS
- Editing imported GPS tracks
- Creating tracks from scratch
- Adding the Canadian topo map .tms file

