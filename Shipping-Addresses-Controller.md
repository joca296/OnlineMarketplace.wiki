# Adding a shipping address to a user

It's completed by sending a POST request to the api/ShippingAddresses route. The form data is like in this picture:

> ![](https://i.imgur.com/eSIhXI1.png)

Currently, there is nothing present to check the validity of a shipping address, so it's assumed the client entered a valid shipping address. The user ID must exist in the database, otherwise an error 404 is returned. Also, there is a check if there is a duplicated shipping address (userID and the whole shipping address is the same), if it's the case, an error 409 is returned. If the entered data is valid, a response code 200 is returned.

# Fetching shipping addresses

Fetching shipping addresses of a user is completed by sending a GET request to the api/ShippingAddresses/{userId}. The userId parameter corresponds to a user in the database. All of the shipping addresses of the given user is returned with status code 200.

# Updating shipping addresses

To update a shipping address, make a PUT request to the api/ShippingAddresses/{addressId}. Fill out the same form-data from the picture above and all of the validation steps are taken. Orders with the old shipping addreess are deleted and the user is notified if the deleted orders are unshipped.

# Deleting a shipping address

Deleting a shipping address is completed by sending a delete request to the api/ShippingAddresses/{addressId}/{userId}. Where the userId and addressId must match before deletion. Every order with the same shipping address is deleted and the user is notified if the deleted orders are unshipped.