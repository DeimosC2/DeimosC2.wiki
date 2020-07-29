The loot menu contains all the looted data for all agents and webshells operated by the C2.

![image](https://user-images.githubusercontent.com/28866353/88822150-20d86a00-d189-11ea-9e47-6c517294c32e.png)

The menu contains two tabs, one for looted data residing within the DB and the other being from what was saved to disk per agent. Similar to the agent menu page the table shows the looted data that was obtained from credential modules like samdump or were manually entered and are stored within the DB.

![image](https://user-images.githubusercontent.com/28866353/88822194-2b92ff00-d189-11ea-92ce-c46ea8205d5b.png)

The first button on the top left is for adding password data to the DB. The exciting part of this API call is if you enter a password for a already known hash it will updated every section with that hash with the added password. In order to do this enter the cracked password and enter the hash that password is related to.

NOTE: This is not to add a password discovered but more of a way to add passwords that were cracked

![image](https://user-images.githubusercontent.com/28866353/88822228-364d9400-d189-11ea-8283-c114d39f8b5c.png)

The second button allows the user to manually add loot that was discovered on the victim machine. None of the fields are required meaning if you just want to add a username and password you can. It is highly recommended that you choose an agent where the data was found so it can also be viewed on the agent info page.

![image](https://user-images.githubusercontent.com/28866353/88822275-42395600-d189-11ea-8c06-dac6d82ae243.png)

Finally, similar to the agent info page Loot Files section, this tab will show all the agents folders and the looted data within them.