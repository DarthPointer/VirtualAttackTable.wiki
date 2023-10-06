Prior to using the attack table itself, you have to create an attack entry via an identification tab. See [this](Identifying-a-ship) page for instructions.

## Units Selection Header
Attack table allows to choose between sets of units for each numeric data column of it. You can change those the way it will be easier for use with your game and party to communicate. Changing the units of a column will not change the internally stored data and will update the displayed values accordingly.

## Target Parameter Cell
![image](https://github.com/DarthPointer/VirtualAttackTable/assets/48957477/62daf566-5edf-4e4a-9d6c-915aa884fc20)

A regular parameter cell consists of a combobox to choose active definition and an input field to display and input values. Each parameter has an `Arbitrary` definition which stands for the user being able to input its value directly. Other definitions make the input field read-only to display the calculated value based on other parameters. Hovering over a definition option in the expanded combobox will show a brief description of the definition.

![image](https://github.com/DarthPointer/VirtualAttackTable/assets/48957477/54787894-f0a6-471b-a23c-d5ea2cb0b575)

If the value you input could not be parsed as a valid value, the input field will be lit with yellow background.

![image](https://github.com/DarthPointer/VirtualAttackTable/assets/48957477/c1e1f322-6681-454d-a87a-19a21b94883b)


## AoB
Angle on Bow is one of the numeric parameters of an attack target. In order to reflect a "typical" AoB TDC dial

![image](https://github.com/DarthPointer/VirtualAttackTable/assets/48957477/80524ab9-bc25-416a-91ed-8d0b8a26169f)

the parameter cells of AoB are coupled with a side/quarter selector. The angle values displayed are angles "from bow" within 0 to 0.5 of full turn, either left or right of bow - depending on what side or quarter is selected. AoB 30 port:

![image](https://github.com/DarthPointer/VirtualAttackTable/assets/48957477/b856a415-079d-44a2-bbb9-901ce67e622c)

AoB 30 stb:

![image](https://github.com/DarthPointer/VirtualAttackTable/assets/48957477/2697241c-f1f2-4e0f-9714-d0287d8eb483)

When the AoB cell is in arbitrary definition mode, the selector switches between sides. If you switch to a calculated definition that relies on other parameters and defines the angle within an AoB quarter, the selector will determine for which quarter the value is calculated.

## Saving calculated data

![image](https://github.com/DarthPointer/VirtualAttackTable/assets/48957477/b78af36a-a7cd-4324-90af-1dff745be96d)

Every parameter cell that has at least one arbitrary and one calculated definition has an "extra" option in the definition selection list. `Save to Arbitrary` copies the calculated value over to the arbitrary definition and switches the cell to it.

![image](https://github.com/DarthPointer/VirtualAttackTable/assets/48957477/18eec494-db67-42d6-ba70-61ebd13face6)
![image](https://github.com/DarthPointer/VirtualAttackTable/assets/48957477/5c635019-0037-4ebb-9d27-393fdc88292d)


## Setting arbitrary reference dimensions with ship image dialog

Apart from being able to input the reference absolute length and height directly as numbers, you can also click the ship image in the attack table row to open a special dialog.

![image](https://github.com/DarthPointer/VirtualAttackTable/assets/48957477/7f5123d8-4bf9-4a27-8aa5-721cc4ad5a72)

![image](https://github.com/DarthPointer/VirtualAttackTable/assets/48957477/e9039015-29eb-427e-a14c-108ff101f3ce)

The ship is outlined in a rectangle with 2 vertical and 2 horizontal lines (displayed to make sure the app sees the bow, stern, highest tips and waterline correctly). The other 2 lines follow your cursor. Move them to delimit the reference dimensions you want and mouseclick to stop tracking your cursor. If you want to adjust the position of the reference dimensions crosshair, click the image again. Once you set the cursor to delimit the reference points you wish, use the 4 buttons on the right of the image to select which dimensions to set into attack table data. This will both change the arbitrary value of height/length and set the corresponding table cell to use it.