# OnlineMarktetPlace

This is a school project and it's mainly an API for a fictional marketplace with online purchase capabilities. It's done using ASP.NET Core 2.2 and uses Microsoft's EntityFramework for working with the database. In this wiki, all of the functionalities will be covered and explained. 

You can test the API out by:
1. Running Microsoft's SQL Server from your local machine,
2. Changing the database connection parameters in the Context class constructor of the OnlineMarketPlace.DataAccess project to match your database settings. Like here:
> ![](https://i.imgur.com/kFUG6Hy.png)
3. Run the migration using the Packet Manager Console and typing in the update-database command,
4. Run the OnlineMarketPlace.API project and you will be greeted with a Swagger UI page where you can test out all of the controllers and their commands. They also contain basic information on what they do.
