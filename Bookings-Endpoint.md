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
HTTP Code : 401 Unauthorized (The response MUST include a WWW-Authenticate header field)  

HTTP Code : 400 Bad Request  
Response : `{error : "Insufficient Information Provided"}`  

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
_Required:_  
`action : "checkIn" OR "checkOut"`

**Data Parameters**  
None  
 
**Success Response**    
HTTP Code : 200 OK  
Response: `{ status : "[action from URL] DONE" }`  

**Error Response**  
HTTP Code : 401 Unauthorized (The response MUST include a WWW-Authenticate header field)  

HTTP Code: 400 Bad Request  
Response: `{ status: "Incorrect Information Provided" }`  

HTTP Code : 500 Internal Server Error
  
**Test call in Java or Curl**  
TBD

**Additional Notes**  
- Requires the user (self) to be authenticated.  

