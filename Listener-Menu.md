When you select a listener to view, you can see several boxes and data that walk through what the listener is and agent information. The following is what the data is and what they are used for:

![Listener Menu](https://user-images.githubusercontent.com/10518208/88308747-0575e680-ccd3-11ea-9011-8adacddaac2f.PNG)

The upper left box "Listener Info" has data about the chosen listener. The data represents:
1. Name: Name of the listener
2. Listener Type: Communication method
3. Socket: IP and port of the listener that the agent leverages to communicate back
4. End of life: When the listener should die
5. UUID: UUIDv4 unique name of the listener

The upper right box "Listener Actions" has a button named "Private Key" which will allow the user to download the RSA Private Key used to decrypt communication from the agent.

The box right below "Listener Actions" named "Agents" contains the following information and actions:
1. A list of compiled agent binaries, agent source code, and keys used for communication over HTTPS and QUIC that can all be downloaded
2. A "Generate Agent" button that allows users to compile agents for that specific listener

The bottom box named "Pivot Graph" contains a interactive graph of agents tied to that listener that are clickable and will take you into that specific agent. 