# CarMetrics Server API Documentation
The API consists of three parts:
* UserAPI - Used to manage user accounts and settings
* VehicleAPI - Used to manage user vehicles
* MileageAPI - Used to associate mileage records to a user's vehicle

## Endpoint

## UserAPI
The following describes the methods and data structures used to communicate with the UserAPI endpoint.

### Methods
#### UserAPI.getUserById
##### Description
Retrieves a single user record associated with the provided user id.

##### Parameters
user.userId

##### Return
On success, a User object is returned.
On failure, ??? is returned.

#### UserAPI.getUserByUsername
##### Description
##### Parameters
##### Return

UserAPI.save
UserAPI.authenticate
UserAPI.remove

### Data Structures
#### User
* id
* userName
* firstName
* lastName
* email

## VehicleAPI
The following describes the methods and data structures used to communicate with the VehicleAPI endpoint.

### Methods
VehicleAPI.getVehicleById
VehicleAPI.getVehiclesByUserId
VehicleAPI.getVehiclesAfterTransactionId
VehicleAPI.getLastTransactionId
VehicleAPI.addUserToVehicle
VehicleAPI.removeUserFromVehicle
VehicleAPI.save
VehicleAPI.uploadImage
VehicleAPI.remove

### Data Structures

## MilageAPI
The following describes the methods and data structures used to communicate with the MileageAPI endpoint.

### Methods
MileageAPI.getMilageById
MileageAPI.getMilageByVehicleId
MileageAPI.getMilageAfterTransactionId
MileageAPI.getLastTransactionId
MileageAPI.save
MileageAPI.remove

### Data Structures