**Title**  
Add a Parking Space    

**URL Structure**  
`/users/self/parkingspaces`   

**HTTP Method**  
`POST`    

**URL Parameters**  
None   

**Data Parameters**  
```
{
idToken : [String],    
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
HTTP Code : 400 Bad Request  
Response : `{status : "insufficient information provided" OR "authentication failure"}`  

HTTP Code : 500 Internal Server Error  
  
**Test call in Java or Curl**  
TBD  

**Additional Notes**  
- Currently, 1 photo will be sent in Base64 encoding for storing in database as a string.  
- Format with suitable accuracy must be selected for storing lat and long.  
- Requires the user (self) to be authenticated.  
- **At this point, back-end needs to generate a QrCode String and associate it with this parking space in database and send a QR code image as an email to the user.**

  
----

**Title**  
Make parking space available for specified time and rate.  

**URL Structure**  
`/users/self/parkingspaces/:parkingSpaceId`   

**HTTP Method**  
`POST`  

**URL Parameters**  
None  

**Data Parameters**  
```
{  
idToken : [String],  
action : "parkingSpaceEnable" OR "parkingSpaceDisable" OR "parkingSpaceTimeChange" OR "parkingSpaceRateChange"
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
HTTP Code: 400 Bad Request  
Response: `{status: "incorrect information provided" OR "authentication failure"}`  

HTTP Code : 500 Internal Server Error  
  
**Test call in Java or Curl**  
TBD

**Additional Notes**  
- ISO 8601 format to be used for date, time.  
- In terms of queries on the DB, needs to be checked if it is better to store as DateTime or date and time separately.  
- Requires the user (self) to be authenticated.  

----  

**Title**  
Get all my Parking Spaces  

**URL Structure**  
`/users/self/queryparkingspaces`   

**HTTP Method**  
`POST`    

**URL Parameters**  
None   

**Data Parameters**  
```  
{
idToken : [String]  
}
```  
**Success Response**    
HTTP Code : 200 OK  
Response:  
```  
{  
count : [Integer],  
parkingSpaces : [  
    {  
        parkingSpaceId : [String],  
        parkingSpaceLabel : [String],  
        parkingSpaceDescription : [String],  
        parkingSpaceAddress : [String],  
        disabledParkingFlag : [Boolean],  
        parkingSpacePhoto : [String],  
        parkingSpaceLat : [Float],  
        parkingSpaceLong : [Float],  
        parkingSpaceAvailabilityFlag : [Boolean],  
        startDateTime : [String],  
        endDateTime : [String],  
        parkingSpaceRate : [Float]  
    }  
    .  
    .  
    ]  
}  
```  

**Error Response**  
HTTP Code : 400 Bad Request  
Response : `{status : "insufficient information provided" OR "authentication failure"}`  

HTTP Code : 500 Internal Server Error  
  
**Test call in Java or Curl**  
TBD  

**Additional Notes**  
- The parkingSpaceAddress field that is returned, is a careful concatenation of all the address fields available with the backend.  
- When a parking space is first added, the default values for some fields are to be set as follows:  
```  
        parkingSpaceAvailabilityFlag : false  
        startDateTime : ""/empty datetime  
        endDateTime : ""/empty datetime  
        parkingSpaceRate : 0.0  
```  
- Requires the user (self) to be authenticated.  