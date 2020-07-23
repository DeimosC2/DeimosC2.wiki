In order to start a listener you can either go to https://[your ip]:8443/listeners or select "Listeners" on the navigate menu. Once there you will see a box that has a button for adding a listener and a list of listeners if any exist.

![Listeners main page](https://user-images.githubusercontent.com/10518208/88308514-bb8d0080-ccd2-11ea-85f8-ff82e6e7dce4.PNG)

That page has the following information:
1. Name of listener (this is custom)
2. Listener Type showing what communication method leveraged for listeners and agents
3. Listener IP where the agent will talk to (usually the C2 server unless redirectors are used)
4. Listener port where the agent will talk to
5. End of Life when the listener will die
6. Actions (go to listener overview page, edit the listener, kill the listener)

In order to create a listener the first thing you must do is click the "Add Listener" button which will show a modal.

![Choose Listener Type](https://user-images.githubusercontent.com/10518208/88308558-c9db1c80-ccd2-11ea-957d-4a655e1f7e60.PNG)

As you can see in the image above you can choose several different type of listener communication methods to leverage. In this example we will be selecting QUIC.

Once you select the communication type to use, you will see a list of settings you can change to customize your listener. The first set of items you can change are:

![Settings](https://user-images.githubusercontent.com/10518208/88308575-d3fd1b00-ccd2-11ea-8777-616ac041bc2a.PNG)

1. Name: This can be custom
2. Port: Port the listener and agents will use to communicate
3. Host: Host the listener and agents will use to communicate
4. Eol: End of life for the listener
5. Key: [chase?]

Next you can set some advanced options for the listener which are:

![Advanced Settings](https://user-images.githubusercontent.com/10518208/88308614-e0817380-ccd2-11ea-817c-0172c67226ec.PNG)

1. Existing Cert: [chase?]
2. Paths for the job types:
    * Register (first time the agent registers with the C2 server)
    * Checkin (the path to use when checkin jobs are sent)
    * Module (the path to use when executing modules)
    * Pivot (the path to use when executing pivots off of the agent)

Doing this makes looking for standard network patterns more difficult since they can be changed on every listener

Next, we can set agent options that will be passed down to the agent source code prior on compiling as agents are compiled once the listener is created.

![Agent Settings](https://user-images.githubusercontent.com/10518208/88308617-e0817380-ccd2-11ea-9774-9f1270f3ab1a.PNG)

Finally, we can specify compiling options such as do we want to agent binary to be obfuscated or the OS type we want to compile for.

![Compile Settings](https://user-images.githubusercontent.com/10518208/88308618-e11a0a00-ccd2-11ea-8604-2ec2b9165802.PNG)

After this is all done and we select "Send" the listener will be created, added to the DB, and agents will start compiling. You will get a UI notification when the agent is done compiling and ready to be downloaded for usage.