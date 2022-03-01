Layouts referes to a file structure from a visual representation of your device to one where it tells the program, where your buttons on the Joystick are. This format allows you to export graphics for each plane to know what function sits where on which plane, but also to use the visual assigning mode.

Here an example printed image for the A10C module:
![A-10C II_Joystick](https://user-images.githubusercontent.com/18192322/156217488-2d914d53-3329-4bc7-8d54-ed156f2dff75.png)

In order to create a layout file, you need to have a base image which needs to be in png format. For Each Button and Axis and Modifier combination that you are going to use, it is going to need a text field you can assign. 
For most DirectInput Devices you find good stock photo footage of the sticks usually on the Manufactures website. Then you can use Photoshop, Gimp, or yEd to make boxes on an image and save it as a PNG. 

There are already some premade layout files for some joysticks, but for them to have the correct Buttons at the right location, you need a similar firmware configuration. For lower to mid tier sticks, the button mapping is either way not changeable and a premade layout file can be used with less thought. However the amount of configuration VPC VKB or other high end Manufacture Joysticks offers lead often to that the logical Button does not necessary share the same position as the physical button. 
You can find already made Layout files and also stock footage in this Folder: https://github.com/Holdi601/JoystickProfiler/tree/master/LayoutImages

Once you have a base stock footage with text fields and want to create your own layout file:
![image](https://user-images.githubusercontent.com/18192322/156220696-71bb9fd4-5ad0-4658-92b5-48d3b496e620.png)

It opens then a window with all the Joysticks within the current profile and connected sticks:
![image](https://user-images.githubusercontent.com/18192322/156222549-8dd73023-e01b-4bd3-9512-e7ba70bc8688.png)

The green highlighted one are the ones that are connected. Click on search to search either a .png file or a .layout file. If you don't want to export the bindings of a joystick or edit an existing Layout file, click on the right side on the path of the file. That will delete the referenced path to the file. Once you have selected all the Joystick image files either for export or for editing or creating a layout file. Select an output folder, to which JoyPro prints the final images to.
Once that is done as well click on continue.

Then the layout editor will open which will kinda look like this:
![image](https://user-images.githubusercontent.com/18192322/156223602-6e8c26ca-b474-413d-a6b6-b5f820abca24.png)

In the left List you see every possible combination of Buttons and Inputs. The Colors of the Labels in the List mean the following:
* Black: Already used in the Image
* Red: It is being used in a Relations but not yet put on the Image
* Pink: Neither used on the Image nor used in a relation. If you want to bind that button in future you should put it on the Image regardless.
Modified Buttons will be listed Separately as MODIFIERNAME+JOYBTN### or if its Multiple Modifiers you have it is MODIFIERNAME1+MODIFIERNAME2+JOYBTN###.

You place them on the right position by left clicking on your intended item in the List and then on the top left corner or the text field (as that is the anchor point of the text). You can change the Font family, the Font size and also the Font colour. For exports it will take then all those Values. 
Once you are happy or already put a lot of work into it, click on Save Layout and save the file, so if you re reworking it later you can use that file to continue working or altering without starting from scratch. 

If you want to export what is bound for each plane for each game on each button for that device click on Export Layouts. This will then Generate a folder structure so you can easily see what Action is on which button for which aircraft. That also done? Then Close it. 


