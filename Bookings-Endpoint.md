**Title**  
Book a Parking Space

**URL Structure**  
`/users/self/bookings`   

**HTTP Method**  
`POST`  

**URL Parameters**  
None   

**Data Parameters**  
```  
{  
idToken : [String],  
parkingSpaceId : [String],    
parkingSpaceOwnerId : [String],  
bookingStartDateTime : [String],  
bookingEndDateTime : [String]  
}  
```  
  
**Success Response**    
HTTP Code : 201 Created  
Response:  
```
{  
bookingId : [String]  
}  
```  

**Error Response**  
HTTP Code : 400 Bad Request  
Response : `{status : "insufficient information provided" OR "authentication failure"}`  

HTTP Code : 500 Internal Server Error
  
**Test call in Java or Curl**  
TBD  

**Additional Notes**  
- Format with suitable accuracy must be selected for storing lat and long.  
- Requires the user (self) to be authenticated.  

----

**Title**  
Check in OR Check out of a parking space.

**URL Structure**  
`/users/self/bookings/:bookingId`  

**HTTP Method**  
`POST`  

**URL Parameters**  
None  

**Data Parameters**  
```  
{   
    idToken : [String],  
    action : "checkIn" OR "checkOut"  
}    
```   
 
**Success Response**    
HTTP Code : 200 OK  
Response: `{ status : "[action from URL] DONE" }`  

**Error Response**  
HTTP Code: 400 Bad Request  
Response: `{ status: "incorrect information provided" OR "authentication failure"}`  

HTTP Code : 500 Internal Server Error
  
**Test call in Java or Curl**  
TBD

**Additional Notes**  
- Requires the user (self) to be authenticated.  

