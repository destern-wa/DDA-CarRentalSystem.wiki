# Welcome to the CarRentalSystem wiki!

This prototype provides a GUI interface for a car rental management system. Features and limitations are documented in this wiki.

## Features
 - Show vehicles overview, with status for each vehicle
 - Add a vehicle
 - Edit a vehicle
 - Rent/return vehicles
 - Record services
 - Show vehicle details, including rental revenue and fuel economy

## Limitations and assumptions
The major limitation of this protoype is that data is *not* saved, at all - exit the application and the data is gone. This protoype could be extended with a database backend, or with JSON-based storage/retrieval of data.

Other limitations include
- units being limited to kilometres, litres, and dollars
- the hard-coding of vehicles needing to be service every 10,000km
- the rental cost per is fixed at $100 per day or $1 per kilometre
- fuel purchase amounts/costs are recorded and entered when the vehicle is returned