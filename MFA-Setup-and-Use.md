Similar to password length requirements setup, MFA can be setup either on first time admin setup or through the manage users setup modal as shown below. By flipping the toggle the webserver will setup the requirement for all users to setup and use MFA.

![MFA and Pass Length Req Modal](https://user-images.githubusercontent.com/10518208/88307156-39500c80-ccd1-11ea-9f9f-b3f6f7992783.PNG)

Once that toggle is flipped to "on" then the next time a user logs in they will be presented with the below screen which contains a QR code and token text box which is for the 6 digit token. This is using Google's MFA.

![MFA Setup](https://user-images.githubusercontent.com/10518208/88307309-66042400-ccd1-11ea-9e37-eaf89885e1b3.PNG)

After the user scans the QR using an app like [Authy](https://authy.com/) they need to enter the first token that comes up and they will be logged in. Now every time the user logs in they will be presented with a page asking for their token.

![MFA Token Page](https://user-images.githubusercontent.com/10518208/88307316-68667e00-ccd1-11ea-90cb-94cb57885e36.PNG)

If a user looses their phone, changes phones and looses their 2FA app, or just needs to reset their MFA an admin can select to reset the users password AND MFA. At this time it will force reset both and the user will be prompted to change password and then setup MFA again.