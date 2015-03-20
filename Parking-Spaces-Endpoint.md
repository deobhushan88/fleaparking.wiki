**Title**  
Add a Parking Space    

**URL Structure**  
`/users/self/parkingspaces/`   

**HTTP Method**  
`POST`    

**URL Parameters**  
None   

**Data Parameters**  
```
{  
parkingSpaceLabel : [String],  
parkingSpaceDescription : [String],  
addrLine1 : [String],  
addrLine2 : [String],  
city : [String],  
state : [String],  
country : [String],  
zip : [Integer],  
disabledParkingFlag : [Boolean],  
parkingSpacePhoto : [String],  
parkingSpaceLat : [Float],  
parkingSpaceLong : [Float]  
}
```  
**Success Response**    
HTTP Code : 201 Created  
Response:  
```
{
parkingSpaceId : [String]  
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
- Currently, 1 photo will be sent in Base64 encoding for storing in database as a string.  
- Format with suitable accuracy must be selected for storing lat and long.  
- Requires the user (self) to be authenticated.  

----

**Title**  
Make parking space available for specified time and rate.  

**URL Structure**  
`/users/self/parkingspaces/:parkingSpaceId`   

**HTTP Method**  
`POST`  

**URL Parameters**  
_Required:_  
`action : "parkingSpaceEnable" OR "parkingSpaceDisable" OR "parkingSpaceTimeChange" OR "parkingSpaceRateChange"`  

**Data Parameters**  
```
{
parkingSpaceAvailabilityFlag : [Boolean],  
startDateTime : [String],  
endDateTime : [String],  
parkingSpaceRate : [Float]  
}  

``` 
**Success Response**    
HTTP Code : 200 OK
Response: `{ status : "[action from URL] DONE" }`  

**Error Response**  
HTTP Code : 401 Unauthorized (The response MUST include a WWW-Authenticate header field)  

HTTP Code: 400 Bad Request  
Response: `{status: "Incorrect Information Provided" }`  

HTTP Code : 500 Internal Server Error
  
**Test call in Java or Curl**  
TBD

**Additional Notes**  
- ISO 8601 format to be used for date, time.  
- In terms of queries on the DB, needs to be checked if it is better to store as DateTime or date and time separately.  
- Requires the user (self) to be authenticated.  


