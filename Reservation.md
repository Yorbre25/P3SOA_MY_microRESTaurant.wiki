### updateReservation
Updates an existing reservation by sending updated reservation details to the backend API.

### Input

```
{
  "User_id": "string",
  "Id": "string",
  "Date": "string",
  "Time": "string",
  "Number_of_people": "number"
}
```

### Response
- Success: Returns a confirmation message or object indicating successful update.
- Error: Returns an error object detailing what went wrong during the request.

### loadReservations
Loads all reservations for admins.

## deleteReservation 
Deletes a specific reservation using its ID.

### Input
```
{
  "ID": reservationId
}
```
### Response
- Success: Returns a confirmation message or object indicating the reservation has been successfully deleted.
- Error: Returns an error object detailing what went wrong during the request.


