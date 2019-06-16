# Creating a product

Creating a product is accomplished by making a POST request at api/Products with the next form-data parameters:
>![](https://i.imgur.com/AYNzX9O.png)

> The controller action accepts multiple images and at least one is required for product creation

## Returns
* Status code 200: Product successfully created
* Status code 400: Image not uploaded, file not an image or image too large
* Status code 404: Category or subcategory with given ID doesn't exist in db
* Status code 409: Category and subcategory with given IDs don't match to eachother in db
* Status code 500: Other server issues

# Fetching products

Can be done in two ways:
1. GET request at api/Products/{id} where the id corresponds with a productid in the db
2. Sending search parameters at api/Products via GET request
>![](https://i.imgur.com/9pXySP5.png)

> Sending the ItemsPerPage parameter returns a paginated result

## Returns
* Status code 200: Product(s) successfully returned
* Status code 404: Product not found in db based on search criteria
* Status code 500: Other server issues

# Editing products

It's accomplished by making a PUT request to api/Products/{id}, where the {id} corresponds to a product in the db. It takes the same form-data parameters as the parameters for product creation, but uploading pictures is optional. If no pictures are uploaded, images won't be changed in the db. Otherwise, the old pictures are replaced with new ones.

# Deleting products

Can be done in two ways:
1. DELETE request at api/Products/{id} where the id corresponds with a productid in the db
2. Sending search parameters at api/Products via DELETE request, takes the same search parameters as the parameters for product searching.

When deleting, all unshipped products are deleted as well, and the user has been notified via email.