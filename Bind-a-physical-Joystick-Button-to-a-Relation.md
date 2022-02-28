In table mode it is rather simple to connect a simple physical Joystick Input to a relation.

In the table mode, you have a column which contains a Button which Label says None, if it has no previous Binds. If it already has a Binding It says the Button Press in it. In the Column left of it, you see the Device listed as you would see it in DCS World.
![image](https://user-images.githubusercontent.com/18192322/155907317-64b0412b-95cc-4848-a1f1-47248fa91552.png)

If you left click now the button in the Axis/Btn Name Column it waits for you for 10 Seconds to make an Input. Once it detected an Input it will write it in there. The detection Settings can be tweaked, but please look therefore in the Settings wiki.
If you left click it and then don't press anything, then the key gets unbound, or if you press escape while it waits for an input. Then it also gets unbound.

If the Relation you try to bind is an axis you have the boolean options available to you, whether the Axis should be inverted or a slider or have a simple or a custom user curve. The 4 columns right of it is first the Deadzone, how much wobble in center or sides the stick allows before it gets activated.
Saturation X, the Saturation in X axis, if it shouldn't be from 0-100% and instead something fewer. Saturation Y the same in the DCS Output Axis.
The last column is the user curve. If you selected user curve as the boolean, a button instead will appear, where you can put in all the 11 values from 0 to 100% in 10% steps in. 

If you assign a Button relation all these 4 fields are drop down lists for Modifiers. If you want to assign a Modifier you would need to go first in the Modifier Manager, create it there and then select it in the Dropdown menu. As it is 4 fields it allows you to maximum have 4 modifiers per relation. 

If you are in Visual mode and want to come back. Either restart the program (after you saved your progress obviously ;) ) or simply click on Table Mode:
![image](https://user-images.githubusercontent.com/18192322/155908929-801b489c-432c-4658-a137-23c7df58859f.png)
