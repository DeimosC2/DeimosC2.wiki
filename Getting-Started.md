When you start the server and no database exists you are asked several questions in order to properly setup the server.

1. The first question asks if you would like to restore from archive. If you answer "Y" you will be asked to pass the full path of the archived zip file which will then stand back up the server and database. This option should only be used if you are wanting to "replay" a C2 engagement that you archived off. Normally you will type "N" to start a new database.

2. The next question will ask if you want to initialize the DB and webserver. Normally you will select "Y" here unless you want to put your own DB in place.

3. Finally, you will be asked if you have custom SSL certs to add. This is for the webserver. If you select "Y" you will be asked to pass the paths of your SSL certs for the webserver to use. If you select "N" the server will create it's own.

Once you answer all the questions the main.go code will set the custom GOPATHS, setup the DB tables, and spin up the Module RPC server. All that is left is navigating to https://[your ip]:8443/ and you will be taken to the first time setup page of the C2.