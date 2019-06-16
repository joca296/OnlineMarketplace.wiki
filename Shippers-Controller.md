# Creating a shipper

It's done by sending a POST request to api/Shippers. It takes the following information from the form-data:

> ![](https://i.imgur.com/X8lcXSH.png)

The only constraint for creating a shipper is that it must have a unique name.

# Fetching shippers

Fetching shippers can be done in two ways. Both require by making a GET request to api/Shippers.
* One way is to add /{id} at the end of the URL to search a single shipper by id
* The other is sending these search parameters in the URL:
> ![](https://i.imgur.com/T7mHKjn.png)

# Updating shipper information

It's done by sending a PUT request to api/Shippers and attaching /{id} at the end that corresponds to a shipper in the database.

# Deleting shippers

It's done by sending a DELETE request to api/Shippers and attaching /{id} at the end that corresponds to a shipper in the database. All orders made by this shipper are deleted from the database, and unshipped orders are canceled and the user is notified by email if the order is unshipped.