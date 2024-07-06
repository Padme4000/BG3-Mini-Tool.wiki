Things like speak with dead, and other visual effects applied in the game are controlled by specific material override files. 

Sadly these files are currently as of Patch 6 incompatible with each other. However this tutorial will explain how to use the mini tool to add your custom heads to those files.

However you will want to tell your users to remove all head mods that show up orange in BG3MM + my VFX Head patch from their mods folder in order for your heads to work.

# Before adding new heads to your VFX files

I added this as a new header as it is really important. Always make a copy of your MaterialGroups folder. As with anything errors can happen, so best to make a copy before adding to it. Once you have finished and are happy that it added them correctly you can delete your copied folder.

# Add VFX to Custom Heads

So once the tool is open, click on the Character Creation button, then in the new window click the Add VFX to Custom Heads button.

Now the VFX Custom Heads page will be open. You will notice the page has a few ? dotted around. These are tips to help you create your VFX files.

# One Head at a time

So the original method my tool allowed was one head at a time, and if you are only adding one head at a time, it is still very useful to use. However if you are adding more than a few heads I advise the method I describe at the end of this tutorial which encompass the last two buttons of the vfx tool page.

## Folder Path

So first we want to create the folder the files will be in. At the very top you will see the Folder path section (see image below)

![Folder Path](https://i.imgur.com/uYlWxrQ.png)

You can either make your own folders similar to the structure example given, or fill in the Modname box and use create folders. 

Here is an example of what one of the question marks says, the one next to the create folders button:

> Search if the folders already exist and if not use the create button. It will add them to a Mods folder where the exe is. You can copy and paste those from there if you have another area you keep your mod folders.

So if you use the create folders button it will create folders inside a folder called Mods within the same folder you put the Mini tool inside. You can then copy these folders to your workspace.

## Name

![Name](https://i.imgur.com/IVTlPdb.png)

Can be anything, but I use the name of the head I am adding. This way it can be easily defined in the vfx files. When adding singular heads I do personally find this easier to see whether I forgot a head or not. So using my own mod as an example I would call it "HEL Head E for TIF"

Click update when you are happy with the name. up until you save this to your file you can update the name as you want.

## VisualResource

![VisualResource](https://i.imgur.com/nPvboan.png)

Using an example from my mod. Open your charactercreationappearancevisual file. The very bottom attribute called `VisualResource` the uuid here is what you want to input on this part of the tool.

> 				<node id="CharacterCreationAppearanceVisual">
> 					<attribute id="BodyShape" type="uint8" value="0"/>
> 					<attribute id="BodyType" type="uint8" value="0"/>
>                     <attribute id="IconIdOverride" type="FixedString" value="1_Head_31749cbf-c860-4502-b4ff-17dd2283bb1e"/>
> 					<attribute id="DisplayName" type="TranslatedString" handle="h6d6b88f1gca9cg451ega91bg946ff266cfd4" version="1"/>
> 					<attribute id="RaceUUID" type="guid" value="45f4ac10-3c89-4fb2-b37d-f973bb9110c0"/>
> 					<attribute id="SlotName" type="FixedString" value="Head"/>
> 					<attribute id="UUID" type="guid" value="d4bcfac4-b864-4ea1-bf61-87ee2f9a9d88"/>
> 					<attribute id="VisualResource" type="guid" value="31749cbf-c860-4502-b4ff-17dd2283bb1e"/>
> 				</node>

> 					<attribute id="VisualResource" type="guid" value="31749cbf-c860-4502-b4ff-17dd2283bb1e"/>

This line. Once you pasted it into the box click the update button.

## Unique UUID

![Unique UUID](https://i.imgur.com/1sY3t4V.png)

This button generates unique UUIDs in the files the tool uses to add to the files in your mods workspace folders. As it needs a unique UUID per vfx file. You do not need to do anything except click this button to make sure it generates new uuids.

## File Path

![File Path](https://i.imgur.com/PUqjZ4e.png)

So when you have gotten to this step, you should have created the folders needed for the files, added a name you want to use to identify the head, added your heads VisualResource uuid and used the Generate unique uuid button.

If this is correct you can click on the `Locate MaterialGroups folder` this will open a File Dialog where you then need to locate that MaterialGroups folder your mod has or you made during the process of this tutorial.

Once found and you press okay it will copy the path to box below the button. This is what the tool then uses for other buttons on the same page.

## Save

![](https://i.imgur.com/UzcwSFU.png)

This button is used to save the base game files to your workspace folder. It will open a dialog asking you to locate where you want to save them to. This is just to make sure you are not accidentally saving over the files you specified in the file path we setup previously. 

As I know sometimes I accidentally click the wrong button, so wanted to make sure this step didn't use that same file path.

So if you do need to first save the base files use this button. Locate the MaterialGroups folder you want to save them to in the file explorer that opens, once found use the select folder button. This will save all 37 base files to the MaterialGroups folder you defined.

![](https://i.imgur.com/hUqTDz0.png)

Now you have your 37 base files setup, we can about adding the data we inputted at the beginning of this tutorial.

You can now click the "Add the new entries to your mod" button, this will add the VisualResource you defined + the name you gave it to all 37 files in the folder you defined in the File Path section.

# Adding multiple heads at a time

First like the first part of the tutorial we need to fill in the File Path. So this tiny section will be repeated.

## File Path

![File Path](https://i.imgur.com/PUqjZ4e.png)

So when you have gotten to this step, you should have created the folders needed for the files, added a name you want to use to identify the head, added your heads VisualResource uuid and used the Generate unique uuid button.

If this is correct you can click on the `Locate MaterialGroups folder` this will open a File Dialog where you then need to locate that MaterialGroups folder your mod has or you made during the process of this tutorial.

Once found and you press okay it will copy the path to box below the button. This is what the tool then uses for other buttons on the same page.

## Adding your heads via the CharacterCreationAppearanceVisuals

![](https://i.imgur.com/eZwCWgY.png)

First we want to fill this button in, it follows the same basis as the Name section. Except instead of per head, we name them after a group of heads. So if adding new heads from update 1.0.1.0 I would write My Head Mod 1.0.1.0

Once you have the name filled in, click the Add button. This will add that name to all the 37 vfx files in the MaterialGroups folder defined in your File Path.

![](https://i.imgur.com/OcsnXgW.png)

Now we can use this button, it will open a file explorer. Locate your CharacterCreationAppearanceVisuals file and click open once you have it selected and open.

This will filter through all the different sections in your CCAV file and compare it to the UUIDS it finds in the 37 vfx files, if it finds a VisualResource that is unique, it will add it to the 37 vfx files. 

Sometimes you may need to use it more than once if you have a lot of heads in your CCAV file. 

If many entries it can take some time to finish. You can have one of the MaterialGroups vfx files open in your editing software to watch them be added. A pop up message will appear when it has finished.