In this project, thete is a paginator. The function takes any list of objects and the number of items per page as arguments and it returns a two-dimensional list. It is called like this:

`Paginator<T>.Paginate(List<T>, itemsPerPage)`

> For testing out the paginator, you can make a GET request in the API to api/Products and adding "ItemsPerPage" in the request query string.