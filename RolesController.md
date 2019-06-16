# Creating and fetching roles

Crating roles can be done by sending a POST request to api/Roles by passing a Name field in the form-data. The role name must be unique in the database. Fetching roles can be done by sending a GET request to api/Roles. Searching by ID can be done by adding /{id} at the end of the URL, or passing the Name field as a parameter in the URL.