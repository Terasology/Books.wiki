# Books and Bookcases Test Plan and Instructions

### Controls

* Right-click to place an item and left click to destroy an item. Press W to move forward, A to move left, D to move right, S to move backward and Space Bar to jump. Use the number keys 0-9 to toggle through inventory.

### Setup 

1.	First, you will have to setup Terasology, the easiest way to do this and access modules is to download the Omega zip, extract the file and use either the x86 or x64 launcher
2.	Launch the game and select singleplayer, choose Core Gameplay from the drop down, click the advanced menu and in the middle menu scroll down (or up) until you find the Books and Bookcases module, left click on it. In the small window to the right click download if the module is not already downloaded (it should be with the omega zip) and then click activate if you haven’t. After that happens, click “Play”

### Setup Books and Bookcases Module

#### Verify the game does not crash or hang at any of the following steps:
1.	Create a new world with only Books and Bookcases and its dependencies active from the modules.
2.	Verify the world is created and loads.

### Bookcases Tests

###Searching for Items
<i>Pre Conditions</i>
You have a working game with the Books and Bookcases module working.

<i>Execution Steps</i>

To see the names of all spawnable items associated with the items you should first press F1 and then type “search Books” to be presented with the whole list of items.

<i>Post Conditions</i>

You are presented with a list of all spawnable items associated with the module

### Bookcase Blocks

<i>Pre Conditions</i>

You have a working game with the Books and Bookcases module working.

<i> Execution steps </i>

To get the bookcase blocks, press F1 and then type give Books:Bookcase to receive 16 blocks of Bookcase.

<i> Post conditions </i>   

After typing the above command once you have 16 Bookcase blocks in your inventory

[[images/image1.png]]

### Stacking

<i> Pre condition </i>

You have book case blocks in your inventory

<i> Execution steps </i>    

Place a bookcase on the ground, place another book case block on that one
Bookcase blocks should be able to be stacked on one another as well as on top of other solid blocks


<i> Post conditions</i>

You have a book case stacked on another 

[[images/image2.png]]

### Damage 
Bookcase blocks can take damage like traditional blocks. If broken, 1 Bookcase block will drop a single mini-bookcase block which can be picked up by the player again

<i> Pre conditions</i>

You have placed one bookcase block on the ground

<i> Execution steps </i>

Strike the block 4 times with the axe weapon

<i> Post conditions</i>

The block is destroyed, leaving behind a mini cube 

[[images/image3.png]]

### Storing items in a bookcase block

<i> Pre conditions</i>

You have placed one bookcase block on the ground

<i> Execution steps</i>

When adjacent to a block a player can press “E” to access the contents of a bookcase block. A bookcase block can hold up to 20 items and players can freely move items from their inventory into a Bookcase block and vice versa

<i> Post conditions </i>

A player has moved an item in or out of a bookcase

[[images/image4.png]]

### Surfaces and Stacking

<i> Pre Conditions </i>

You have placed one bookcase block on the ground

<i> Execution Steps </i>

Bookcases may be attached to other bookcases as well as any other solid block. Bookcases may also be adhered to vertical faces of blocks instead of stacking.

<i> Post conditions </i>

You have stacked bookcase structures similar to the screenshot below

[[images/image5.png]]

### Dropping 

<i> Pre Conditions </i>

You have a Book case block in your inventory

<i> Execution Steps </i>

Equipping the Bookcase blocks and pressing “Q” will drop 1 bookcase block from your inventory at your feet. You can get it back in your inventory by walking over it.

<i> Post Conditions </i>

The bookcase is removed from your inventory until you pick it up

[[images/image6.png]]

### Recipebook

<i> Pre Conditions </i>

You have a working game with the Books and Bookcases module working.

<i> Execution Steps</i>

You can get a Recipebook item by typing give Books:recipebook. Right clicking with a recipe book will give you a small pop up menu which can be exited by pressing the “Esc” key

<i> Post Conditions </i>

You have a blue recipe book in your inventory

[[images/image7.png]]

### Dropping

<i>  Pre Conditions </i>

You have a recipe book in your inventory

<i> Execution steps </i>

Equipping the recipebook and pressing “Q” will drop the book from your inventory at your feet. You can get it back in your inventory by walking over it.

<i> Post conditions </i>

Your inventory no longer contains the recipe book

[[images/image8.png]]

### Quill

<i> Pre conditions </i>

You have a working game with the Books and Bookcases module working.

<i> Execution Steps </i>

Typing give Books:quill will give the player the Quill item. Right clicking the item does nothing and left click can be used for attacks that deal as much damage as unarmed attacks.

<i> Post Conditions </i>

Your inventory now contains the quill

[[images/image9.png]]

### Dropping 

<i> Pre conditions </i>

You have a quill in your inventory

<i> Execution steps </i>

Equipping the quill and pressing “Q” will drop the book from your inventory at your feet. You can get it back in your inventory by walking over it.

<i> Post conditions </i>

You no longer have the quill in your inventory

[[images/image10.png]]

### Redbook

<i> Pre conditions </i>

You have a working game with the Books and Bookcases module working.

<i> Execution steps </i>

Pressing F1 and typing “give Books:redbook” places the redbook in the players inventory. Equipping the redbook and right clicking displays a red book popup which can be exited using the “Esc” key

<i> Post conditions </i>

Your inventory now contains the redbook

[[images/image11.png]]

### Dropping

<i> Pre conditions </i>

You have a redbook in your inventory

<i> Execution Steps </i>

Equipping the redbook and pressing “Q” will drop the book from your inventory at your feet. You can get it back in your inventory by walking over it.

<i> Post conditions </i>

You no longer have the redbook in your inventory

[[images/image12.png]]

### Bluebook

<i> Pre conditions </i>

You have a working game with the Books and Bookcases module working.

<i> Execution Steps </i>

Pressing F1 and typing “give Books:bluebook” places the bluebook in the players inventory. Equipping the bluebook and right clicking displays a blue book popup which can be exited using the “Esc” key

<i> Post Conditions </i>

You have the bluebook in your inventory

[[images/image13.png]]

### Dropping 

<i> Pre conditions </i>

You have the bluebook in your inventory

<i> Execution Steps </i>

Equipping the bluebook and pressing “Q” will drop the book from your inventory at your feet. You can get it back in your inventory by walking over it.

<i> Post Conditions </i>

You no longer have the bluebook in your inventory

[[images/image14.png]]

### Book

<i> Pre conditions </i>

You have a working game with the Books and Bookcases module working.

<i> Executon steps </i>

Pressing F1 and typing “give Books:book” places the book in the players inventory. Equipping the book and right clicking displays a brown book popup which can be exited using the “Esc” key

<i> Post Conditions </i>

You now have a brown book in your inventory

[[images/image15.png]]

### Dropping 

<i> Pre conditions </i>

You have a working game with the Books and Bookcases module working.

<i> Execution Steps </i>

Equipping the Book and pressing “Q” will drop the book from your inventory at your feet. You can get it back in your inventory by walking over it.

<i> Post Conditions </i>

You no longer have the book in your inventory 

[[images/image16.png]]
