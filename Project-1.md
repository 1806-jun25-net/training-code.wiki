# project 1: pizza store application
June 25 2018 Reston .NET / Nick Escalona

## functionality
* place pizza order to a location for a user
* get a suggested order for a user based on his order history
* search users by name
* display details of an order
* display all order history of a location
* display all order history of a user
* display order history sorted by earliest, latest, cheapest, most expensive
* save all data to disk in XML format
* load all data from disk
* exit application

## structure
### data access
* dbcontext and the models in its dbsets must be here

### class library
* all business logic must be here
* use repository pattern to provide data access in terms of the class library models

### user interface
* interactive console application
* only display-related code can be here

### unit test
* use TDD for some of the application

## object model
### user
* has first name, last name, etc.
* has a default location to order from
* cannot place more than one order from the same location within two hours

### order
* has a location
* has a user
* has an order time (when the order was placed)
* can have at most 12 pizzas
* total value cannot exceed $500

### location
* has an inventory of pizza ingredients
* inventory decreases when orders are accepted
* rejects orders that cannot be fulfilled with remaining inventory
* has order history

### pizza

## technologies
* C#/.NET
* Entity Framework
* xUnit, NUnit, or MSTest
* NLog
