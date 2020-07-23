Agents have a set of commands that the user can run which execute certain functions that are supported. All of these commands are sent to the agent has a job and executed in the order it is received and a response is sent if one is expected. 

Job actions and responses may be delayed due to the agents jitter, live hours, delay, and if the agent is a pivot agent as that needs to go through multiple chains before reaching the agent the job is assigned to. 

Below is the list of all available commands. As more functionality is added and more commands are added this will be updated.

## List all commands
In order to list all available commands type the following:
```
help
```
or
```
?
```
TODO: Show image of output

## Basic Commands
* Shell: Executing shell commands based on the available shells for that agent. The list of available shells can be found in the drop down as shown in the image below along with setting the switches you want (e.g. cmd.exe /c)

TODO: insert image of how to select available shell and switch type

```
shell whoami
```

TODO: Show image of the command returning output

* Upload: uploading files to the victim machine running the agent to the location you wish to place the file.
```
upload <file to upload> <path on victim machine>
```
TODO: Insert image of an example

* Download: downloading files from victim machine to loot folder structure on the C2 server under the agents specific folder.
```
download <file from victim machine>
```
TODO: Insert image of an example

* Shellcode Injection (Working on Windows ONLY): Allows you to execute shellcode on the victim machine.
```
sc <shellcode> <pid to inject into>
```
TODO: Insert image of an example

* Options: set the options for the agent like jitter, delay, eol, and livehours.
```
options <option to change> <value>
```
TODO: Insert image of an example

## Module Commands
* List all available modules: allows the user to list all available modules to the user based on the operating system of the victim machine.
```
module list
```
TODO: Insert image of an example

* Module Help: show the help information for a specific module available to the user based on the OS.
```
module <module name> help
```

* Module Info: show the information about a module available to the user based on the OS.
```
module <module name> info
```
TODO: Insert image of an example

* Sending Module: Sending a module as a job to the agent for execution. Have the option to drop or inject on some modules (drop on disk vs. injecting into a process).
```
module inject <module name> <module arguments>
```
TODO: Insert image of an example