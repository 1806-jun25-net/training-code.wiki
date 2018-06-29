# project 1: pizza store application
June 25 2018 Reston .NET / Nick Escalona

## functionality
* user can place pizza orders to locations
* display details of an order
* display all order history of a location
* display all order history of a user
* display order history sorted by earliest, latest, cheapest, most expensive
* search users by name
* save all data to disk in XML format
* load all data from disk

## structure
### class library
* all business logic must be here

### user interface
* interactive console application
* only display-related code can be here

### unit test
* use TDD for some of the application

## object model
### user
* has first name, last name, etc.
* has a default location to order from
* has a suggested order based on order history

### order
* has a location
* has a user
* has an order time (when the order was placed)
* can have at most 12 pizzas
* total value cannot exceed $500

### pizza

### location
* has order history

## technologies
* C#/.NET
* xUnit, NUnit, or MSTest
* NLog
