In order to create a new Relation (A group of inputs), you need to click 
![image](https://user-images.githubusercontent.com/18192322/154967731-44e8eeba-346c-42e3-987c-6f2f755e57a9.png)
"Add Relations".
Then a window Opens
![image](https://user-images.githubusercontent.com/18192322/154967863-6d089cdb-18b5-4b4e-9567-c6172970df5a.png)

A Relation name, bust be unique and cannot be the same across multiple relation, as this is used as the Identifier throughout the program, for this specific relation. It must be at least 3 symbols long, and if possible not too many special characters. Otherwise when trying to write a file it might cause some Problems.

The search query is a search field. It searches the descriptions of the Inputs for the search query you have given. If you search for instance for "ITCH" then most likely the Pitch inputs will come up and those inputs containing the word switch.
![image](https://user-images.githubusercontent.com/18192322/154968543-01923f91-61ff-4db3-96f1-8d8ce9db6fbe.png)

The Results show you the ID that is given by the game. The Column Aircraft shows you, on which aircraft this id has been found on. The Column Description give you the full description of the input. The Column Game gives you from which Game the input is from. You can filter the displayed games by the Dropdown menu under the search result fields. The Axis fields tell you if you can only bind a DirectInput Axis to it or a DirectInput Button.

Once you have found the Input, Plane, Game, Axis Combo you were looking for you select it in the list with a left click and click then on Add Item.
![image](https://user-images.githubusercontent.com/18192322/154969322-d8b540ed-31c3-4593-8eed-33b124381c61.png)
Now you will see the Item being added to the lower part, which displays the collection of Input Items added to the Relation. 

In the added Item list you have the following columns. IDs are the IDs given by the game to address that input in the config. Delete, to have the Delete button to remove that row of Item from the Item collection. Select All for Selecting all unchecked checkboxes. Select None for unselecting all selected Checkboxes. To the right of it, you see each aircraft of each game. The Column contains a checkbox, if that ID was found on that specific aircraft. If there is no checkbox in that column, that means the database didn't found that input ID for that aircraft. 
Now make sure all the Checkboxes are checked for the Inputs that you want in that relation. And add other Input items you want to have grouped together. 
If you sometimes not take attention when making relations, you might keep something checked to which you bind a key to you didn't mean to. So please take care of what you check and don't check, as it leads to accidental binding of buttons. 
Also sometimes, especially when making relations for axis, it makes sense, to have for instant thrusts on several different Relations as you would want to have different input curvatures for that grouping of inputs.

Once you are happy with your selection click finish Relation. If you want to cancel the creation process click on Close.