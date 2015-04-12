**Title**  
Search for parking spaces around me or a specified address.

**URL Structure**  
`/search`   

**HTTP Method**  
`POST` (using POST for authentication reasons)    

**URL Parameters**  
None  

**Data Parameters**  
> Case 1 : Search around me  
_Required:_  
```  
idToken : [String]  
action : "searchAroundMe"
userLat : [Float],  
userLong : [Float],  
queryStartDateTime : [String],  
queryStopDateTime : [String],  
maxRate : [Float],  
range : [Float]  
```  

> Case 2 : Search around a given address  
_Required:_  
```  
idToken : [String]  
action : "searchAroundAddress"  
userLat : [Float],  
userLong : [Float],      
queryStartDateTime : [String],  
queryStopDateTime : [String],  
maxRate : [Float],  
range : [Float]  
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
      parkingSpaceOwnerId : [String],  
      parkingSpaceAddress : [String],  
      parkingSpaceLat : [Float],  
      parkingSpaceLong : [Float],  
      disabledParkingFlag : [Boolean],  
      parkingSpaceRate : [Float],  
      startDateTime : [String],  
      endDateTime : [String],  
      parkingSpacePhoto : [String],  
      parkingSpaceDescription : [String],  
      qrCode : [String]  
    },  
    .  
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
- Format with suitable accuracy must be selected for storing lat and long.  
- Dates will be in ISO 8601 format.  
- Photo will be base64 encoded string.
- Authentication is not required for this endpoint.

