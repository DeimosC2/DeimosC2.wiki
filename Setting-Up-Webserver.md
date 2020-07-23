Once you answer the questions asked on the first time you run the DeimosC2 binary and you navigate to https://[your ip]:8443/ you will redirected to https://[your ip]:8443/setup and be presented with a "SetUp Admin Account" screen that will ask you for the following:

* Username (first admin username)
* Password (first admin password)
* Password Length (server settings for password length on ALL users)
* MFA (T/F for ALL users)

It is important to note that the password length is only going to force the requirement on all future users, not for the first admin. This was done by design. Also, if the MFA is selected to "True" then the first admin user will need to setup their MFA (which is Google 2FA) after first login.

![First Time Admin User Setup](https://user-images.githubusercontent.com/10518208/88306967-fee66f80-ccd0-11ea-9fba-aa9c1c164e6e.PNG)