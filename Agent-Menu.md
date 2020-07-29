Initially when selecting the agent menu tab you are shown a overview of all agents that have not been manually killed.

![image](https://user-images.githubusercontent.com/28866353/88820476-fa193400-d186-11ea-9764-1f028a429ca9.png)

The two tabs on top will either show the list of all agents, or a graphical view of all the agents and listeners of the C2.

On the list page it shows the agent's data. By default it is sorted by agent key but that can be changed by clicking a column name. The action buttons stand for:
* Interact - Takes you to the agent info page
* Delete - Delete the agent from the UI (will remain in the DB)
* Kill - Send a kill request to the agent. This will cause the agent to kill it's own process and the C2 will mark the agent as inactive and remove it from the list

When you select an agent to view, you can see several boxes and areas for interaction. The following is what the data is and what they are used for:

![image](https://user-images.githubusercontent.com/28866353/88818840-cb9a5980-d184-11ea-945e-518d87f50203.png)

The top left section of the agent info page contains:
* Key - This is the unique key for the agent
* Name - This is an area where the user can change the name of the agent to a more human readable format. By default this is the agent key
* OS - The operating system of the victim along with the PID of the agent
* Hostname - The hostname of the victim
* Username - The username of the user running the agent
* Local IP - The local IP of the victim machine
* External IP - The external IP of the victim machine (NOTE: it is 127.0.0.1 as this was run on a box with no outbound access)
* Agent Path - The path on the victim machine where the agent is running from
* Root Access - Shows if the agent is running with elevated privileges or not

The top right section of the agent is the a graphical representation on the agent's check-ins.

Right below the heard beat is the upload box. This is used to upload files to the victim machine. This will only upload files to the same path of the agent. If you want another path you can do so via the CLI.

Moving to the bottom half of the agent info page we get a box containing several tabs.

![image](https://user-images.githubusercontent.com/28866353/88819462-a22dfd80-d185-11ea-9a45-f3727dd838c9.png)

The agent terminal supports user interaction with the victim machine through a [CLI](https://github.com/DeimosC2/DeimosC2/wiki/Agent-Terminal-Commands). The top of the tab has:
* Shell - This is the available shells on the victim machine identified during first checkin. 
* Switches - This is the second argument passed to the shell type. It is used to execute commands than terminate.

![image](https://user-images.githubusercontent.com/28866353/88820972-a0fdd000-d187-11ea-93fe-8fa964dc7ef6.png)

The next tab is the FileBrowser. When selecting this tab a job will be sent to the agent to list the current directories files and sub directories. In order to change the directory either select the up arrow on the far left or enter a directory in the `Goto folder` textbox.

On the far right of each directory and file will give an option to either upload to that directory or download a file. This will depend on the rights the agent has.

![image](https://user-images.githubusercontent.com/28866353/88821158-ef12d380-d187-11ea-893e-596d18cafffc.png)

Next is the Loot tab. This will show all the data that is in the `Loot` table in the DB for the agent you are on. The columns are:
* Username - The username for that specific looted data hash or password
* Password - The cleartext password discovered
* Hash - The hash discovered
* Cred Type - The location the credential was found (e.g. SAM for found in the SAM DB or LSA if found in LSA Secrets)
* Is Webshell - If the loot was discovered from a C2 webshell (will discuss in another section of the wiki)
* Host - The host it was discovered on if returned from the credential module or if manually entered
* Domain - The domain it was found on if returned from the credential module or if manually entered

![image](https://user-images.githubusercontent.com/28866353/88821445-49139900-d188-11ea-8215-8875f91d0ec3.png)

Next is Loot Files. This section will load any looted data that was taken from the victim machine and stored on the C2 server such as files downloaded, memory dumps, and more.

![image](https://user-images.githubusercontent.com/28866353/88821571-76604700-d188-11ea-90eb-06023d5878c3.png)

Finally is the Comments tab. This tab allows users on the C2 platform to save important data for that agent that they may have copied from command output. It is also a location where users can leave notes for other testers. It is a free-form text field that can be used for whatever you want.