DeimosC2 was written with a ton of user management functionality for admin users to use. By going to the top right icon and selecting "Manage users" an admin user can see a list of users that are registered to the webserver. The screen looks like and contains the following:

![Manage Users Screen](https://user-images.githubusercontent.com/10518208/88307484-9f3c9400-ccd1-11ea-8b52-20ddaf55597b.PNG)

* ID: UUIDv4 user ID that is unique per user
* Username: Custom username used for login (cannot be the same as any other user registered)
* Last Login: When has the user last logged in (if NULL then the user has never logged in and they will be asked to change their password on next login)
* Failed Attempts: How many times has the user failed to login (will reset to 0 when they finally login successfully)
* Actions: Buttons for resetting user password and/or mfa, edit user data, or deleting the user

## Creating a new user
To create a new user all an admin has to do is select the "Add User" button on the top right of the user management box. When that is selected a new modal shows up asking for the following:

* Username
* Password
* Admin Toggle

![Add User Modal](https://user-images.githubusercontent.com/10518208/88307613-c7c48e00-ccd1-11ea-8fb8-3df9f0f49b91.PNG)

The username must not be already taken and the password must meet the password length requirements. Once this is setup the user will be created and the user can now log in and change their password.

## Change user password
There are multiple ways to change a users password. The first method is when a user is created for the first time. You will see that the "Last Login" field is "NULL" which will force the user to change their password on the first login through the screen shown below.

![Change Password Screen](https://user-images.githubusercontent.com/10518208/88307552-b54a5480-ccd1-11ea-81f0-d8876369dc81.PNG)

Once they change their password they will need to login again and they will be good moving forward.

The second way to force a user to change their password is to select the left action button. That will force a reset of the users password and/or MFA.

![Reset User](https://user-images.githubusercontent.com/10518208/88307831-ffcbd100-ccd1-11ea-95aa-b5c55f200e98.PNG)

Once an admin selects that for a user the user will be forced to change their password and/or MFA on next login.

Finally, an admin can change the password on behalf of a user by selecting the middle action button. That button when selected will show the admin a edit user modal where they can change the username, password, or admin status of a user. It is important to note that the username cannot be already taken and the password must meet the password requirements.

![Edit User](https://user-images.githubusercontent.com/10518208/88307918-1540fb00-ccd2-11ea-90f5-2dbdacfc879a.PNG)

## Deleting users
An admin can also delete a user from the webserver if they are no longer needed. This can be done by selecting the far right action button that will show a delete user modal. Once selected by the admin the user will be removed and they will no longer be able to login.

![Delete User](https://user-images.githubusercontent.com/10518208/88307971-2427ad80-ccd2-11ea-945f-0e502f5cc508.PNG)