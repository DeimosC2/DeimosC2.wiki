In order to provide some form of security to DeimosC2 administrators to the webserver have the ability to specify password length requirements for ALL users. This can be setup either on setting up the first time admin user, or can be done later by doing the following:

1. Select the top right DeimosC2 icon and select "Manage Users"

![Dropdown](https://user-images.githubusercontent.com/10518208/88307109-28070000-ccd1-11ea-85f1-5f7efd7db713.PNG)

2. Select the "Settings" button on the user management page in order to view the modal and edit password length requirements

![MFA and Pass Length Req Modal](https://user-images.githubusercontent.com/10518208/88307156-39500c80-ccd1-11ea-9f9f-b3f6f7992783.PNG)

It is important to note that even if you change the password length, unless you force the users to change their password by issuing a reset of their password and/or MFA then the new requirement won't be enforced. Or if the user tries to change their password then the requirement will be enforced.

If you try to create a user, they try to change their password, or they are forced to change their password, then the password requirement will be enforced and the users will see alert messages such as "Password does not meet required length."