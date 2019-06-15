Here is described how the API communicates between the client and the server. For an example, we will take a client who is looking for a product in this fictional online marketplace.

The steps are as follows:
1. The client makes a post request to a given controller
2. The API packs the form data to a "Data-Transfer Object" (DTO for short)
> A DTO, as the name implies, is an object that's used for the excange of data between the server and client. In this instance, when the data is filtered on the server, relevant data from multiple tables is packed into a single DTO and sent to the client. All DTOs can be found in the OnlineMarketPlace.Application.DataTransfer namespace.

> For format validation e.g. password strength, DataAnnotations have been used to validate data on object creation. DataAnnotations cannot be used to validate server-side criteria e.g. unique user email address.
3. The DTO is passed to the execution method of a "EFCommand" object
> The "EfCommand" class is an implementation of the "ICommand" interface. The interface holds two method declarations, validation and execution. The validation method is used to check if the data sent to the server is valid for entry and returns a boolean, confirming if the data is valid. Otherwise, an exception will be thrown. The Execution method is where the bussiness logic is defined. This is where the data is being processed on the server. It can return a DTO or nothing based on what type of command it is. All EfCommands can be found in the OnlineMarketPlace.EfCommands namespace.
4. The data from the database is being filtered based on the data sent from the DTO
5. The filtered data is packed into another DTO and sent back to the client

A similar principle is used for other types of requests. More is explained in the documentation of each API command. Each command is grouped by their controllers in the API.

Any deletions made in this project are "soft-deletions". The data is not truly deleted in the database, the Active field is set to false. The DbContext class is configured so that inactive rows are filtered out.