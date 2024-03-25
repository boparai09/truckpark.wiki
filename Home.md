[Reference website](https://www.truckplanet.com/)
# First task:

* Lets create a microservice name `truck` using technology of your choice. This will be simple IO microservice.
* Create a schema using liquibase and postgres.
* schema will be something like 

### Truck Types
 
* id (Primary Key, Auto Increment)
* name (varchar)
 
### Truck Sub Types
 
* id (Primary Key, Auto Increment)
* type_id (Foreign Key to Truck Types)
* name (varchar)
 
### Trucks
 
* id (Primary Key, Auto Increment)
* sub_type_id (Foreign Key to Truck Types)
* vendor_id (Foreign Key to Vendors)
* model (varchar)
* year (int)
* price (decimal)
* description (text)
 
### images
* id (Primary Key, Auto Increment)
* truck_id (Foreign Key to Truck id)
* image_url (varchar)
 
### Vendors
 
* id (Primary Key, Auto Increment)
* name (varchar)
* contact_name (varchar)
* contact_email (varchar)
* contact_phone (varchar)

