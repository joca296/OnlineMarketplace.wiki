# Account creation

The command is executed when the client sends a POST request to the /api/Users route. It takes the "CreateUserDTO"
> ![](https://i.imgur.com/Sc2QGCC.png)

If the DTO passed has the valid format, it's sent to the server for further validation. The given email address must be unique in the database and the RoleId in the DTO must exist in the database. After that, in the execution method of the "EfCreateUserCommand", a user is created in the database. Initially, the user isn't active and is given a unique key. An email has been sent to the user with the unique key to activate the account.

## Returns
* Status code: 200 - User is successfully created
* Status code: 400 - One or more fields in the DTO is invalid, incorrect format or null if the field is required
* Status code: 404 - The RoleID in the DTO doesn't exist in the database
* Status code: 409 - The email address in the DTO already exists in the database.
* Status code: 500 - Other server errors

# Account activation

The command is executed when the client makes a GET request to the api/Users/Activate/{key} route. The key corresponds to the key sent to the user via email in order to activate their account. When executed, a user is being searched with the given key. If found, the user is activated and the key field is set to null.

## Returns
* Status code: 200 - User activated
* Status code: 404 - A user with the given key parameter doesn't exist in the database
* Status code: 500 - Other server errors

# Fetching users

You can fetch users by making a GET request to the api/Users route and it can be done in two ways:
1. By adding "/{userID}" at the end of the URL and it returns a single GetUserDto
2. By sending search parameters and it returns a collection of GetUserDto-s

Search parameters are the users First name (FirstName), Last name (LastName) or Email address (Email). The names of the search parameters are in brackets. If no users are found based on the search criteria a Http Response Code 404 is returned, otherwise Http Response Code 200 is returned.

GetUserDto:
>![](https://i.imgur.com/s4rBK7d.png)

# Deleting users

User deletion is initiated by sending a DELETE request to the api/Users route and adding /{userID} parameter at the end. When initiated and if the user with the given ID exists, all of the users shipping addresses and orders are also deleted.

## Returns
* Status code: 200 - User is successfully deleted
* Status code: 404 - User with given ID doesn't exists in the database
* Status code: 500 - Other server errors

# Changing user password

Changing user passwords is initiated by sending a PUT request to the api/Users/{id}/ChangePasswords. Where the id parameter corresponds to a user ID in the database. It also takes a ChangePasswordDto as an argument.

>![](https://i.imgur.com/kyIW0KH.png)

## Returns
* Status code: 200 - User is successfully changed password
* Status code: 404 - User with given ID doesn't exists in the database
* Status code: 500 - Other server errors

# Changing user email address

Changing user email addresses is initiated by sending a PUT request to the api/Users/{id}/ChangeEmail. Where the id parameter corresponds to a user ID in the database. It also takes a ChangeEmailDto as an argument. The new email address must be unique in the database.

>![](https://i.imgur.com/SS43AIS.png)

## Returns
* Status code: 200 - User is successfully changed email address
* Status code: 404 - User with given ID doesn't exists in the database
* Status code: 500 - Other server errors

# Authenticating user

User authentication is initiated by making a post request at the api/Users/Authenticate route. In the form-data it takes an email address and a password. When initiated, it looks for a user with matching user credentials. If a user is found a GetUserBasicDto is returned, otherwise a Http Response Code 404 is returned.

>![](https://i.imgur.com/senZHV5.png)