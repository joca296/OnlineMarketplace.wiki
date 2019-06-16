# Creating an order

Creating an order is accomplished by making a POST request at api/Orders with the next form-data parameters:
> ![](https://i.imgur.com/TAaV5Eu.png)

> As seen from the picture, multiple products are accepted and one is at least required

> Multiple coupons are accepted, but they are optional. If multiple coupons are added, they are stacked multiplicatively![](https://i.imgur.com/JAAOhFO.png) 

## Returns
* Status code 200: Order has been successfully entered into the database
* Status code 400: Product count and QuantityPerProduct array don't match OR given product doesn't have enough units available for the order OR invalid quantity input
* Status code 404: The given user, shipping address, product or coupon code doesn't exist in the database
* Status code 422: The shipping address doesn't belong to the given user
* Status code 500: Other server issues