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