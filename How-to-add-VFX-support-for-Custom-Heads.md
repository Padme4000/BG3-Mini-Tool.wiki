Things like speak with dead, and other visual effects applied in the game are controlled by specific material override files. 

Sadly these files are currently as of Patch 6 incompatible with each other. However this tutorial will explain how to use the mini tool to add your custom heads to those files.

However you will want to tell your users to remove all head mods that show up orange in BG3MM + my VFX Head patch from their mods folder in order for your heads to work.

# Add VFX to Custom Heads

So once the tool is open, click on the Character Creation button, then in the new window click the Add VFX to Custom Heads button.

Now the VFX Custom Heads page will be open. You will notice the page has a few ? dotted around. These are tips to help you create your VFX files.

# One Head at a time

## Folder Path

So first we want to create the folder the files will be in. At the very top you will see the Folder path section (see image below)

![Folder Path](https://i.imgur.com/uYlWxrQ.png)

You can either make your own folders similar to the structure example given, or use fill in the Modname box and use create folders. Here is an example of what one of the question marks says, the one next to the create folders button:

> Search if the folders already exist and if not use the create button. It will add them to a Mods folder where the exe is. You can copy and paste those from there if you have another area you keep your mod folders.

## Name

![Name](https://i.imgur.com/IVTlPdb.png)

Can be anything, but I use the name of the head I am adding. This way it can be easily defined in the vfx files.

## VisualResource

![VisualResource](https://i.imgur.com/nPvboan.png)

Add the ID from your assets visualbank here and click update.

## Unique UUID

![Unique UUID](https://i.imgur.com/1sY3t4V.png)

This button generates unique UUIDs where they are needed.

## File Path

![File Path](https://i.imgur.com/PUqjZ4e.png)

Locate where your MaterialGroups folder is, so when using Add to your files it knows where to look

## Save

![](https://i.imgur.com/u5N1HUQ.png)

Use this to save the base files your entries need adding to if you don't already have them

Add the new entries we made via updating with the VisualResource and Generate unique UUIDs to the main files in our mod. If you don't have those files please use the Save button first

# Using your CharacterCreationAppearanceVisuals

![](https://i.imgur.com/fcUxl7T.png)

Use this if your CharacterCreationAppearanceVisuals already has a lot of entries. May need using more than once. If many entries it can take some time to finish. Have one of the MaterialGroups open in your editing software to watch them be added. A pop up message will appear when it has finished.

Due to using CCAV file it adds all from it at once, I use this naming for Mod Name + version number. So if adding new heads from update 1.0.1.0 I would write My Head Mod 1.0.1.0