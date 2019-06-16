# Creating and fetching categories

Creating categories is done by sending a POST request at api/Categories. As form-data, a name parameter is needed and it has to be unique. Fetching categories is done by sending a GET request at api/Categories. Searching by id is done by adding /{id} to the URL. Searching by name is done by adding the name of the category as a parameter in the GET request.

# Creating and fetching subcategories

Creating subcategoriesis done by sending a POST request at api/SubCategories. As form-data, a name parameter is needed and it has to be unique and the categoryId that must exist in the database. Fetching categories is done by sending a GET request at api/SubCategories. Searching by id is done by adding /{id} to the URL. Searching by name and/or categoryId is done by adding the name of the category and/or categoryId as a parameter in the GET request.