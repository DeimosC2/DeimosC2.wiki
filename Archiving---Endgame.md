A feature we wanted to add to this C2 was the ability to conduct backup's which can be found [here](https://github.com/DeimosC2/DeimosC2/wiki/Scheduled-Backups), and a way to tear down the C2 and archive all the data for historical purposes or for later use.

![image](https://user-images.githubusercontent.com/28866353/88823261-7bbe9100-d18a-11ea-934b-05daf37d555f.png)

In order to support this we added the `Endgame` feature which will do the following:
* Backup all the files on the C2 server related to the engagement like logs, database, looted data, listener resources, agent binaries, and more
* Save that to the C2 server under the `archives` folder

If you want to backup first and have the archived zip folder on your machine all you have to do is hit "Backup Now" which will zip everything up and download it.

After you hit `End Game` the webserver will be shut down. 

In order to replay the engagement all you have to do is run the C2 server binary again and pass the archive zip folder full path when asked if you wish to replay the engagement. This will tell the C2 server to move the files contained within the zip file to be moved back to their original position. This also includes agent binaries that were compiled during the engagement.

![image](https://user-images.githubusercontent.com/28866353/88824529-153a7280-d18c-11ea-9aa7-41c643f6af99.png)