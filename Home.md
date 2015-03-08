# Welcome to the fleaparking wiki!

## API Documentation
[API Documentation Template](https://github.com/deobhushan88/fleaparking/wiki/API-Documentation-Template)  
**Title**  
### Add a Parking Space    

**URL Structure**  
`/users/parkingspace/`   

**HTTP Method**  
`POST`    

**URL Parameters**  
None   

**Data Parameters**  
```
{  
userId : [String],  
password : [String],  
addrLine1 : [String],  
addrLine2 : [String],  
addrLine3 : [String],  
city : [String],  
country : [String],  
state : [String],  
zip : [Integer],  
parkingSpaceName : [String],  
parkingSpacePhotos : [URL],  
parkingSpaceLat : [Float],  
parkingSpaceLong : [Float],  
accessibilityFlag : [Boolean],  
}
```  
**Success Response**    
Returns the parkingId to the app if added succesfully  
HTTP Code: 200  
Response: `{parkingId:[String]}`  

**Error Response**  
HTTP Code: 400 Bad Request  
Response: `{status: "incomplete details" }`  
  
**Test call in Java or Curl**  
Do it Later

**Additional Notes**  

Some features of this call still needs to be decided like authentication, Photo upload,format for geoLat,geoLong etc.

### Make your parkingspace available  

**URL Structure**  
`/users/parkingspace/:pid`   

**HTTP Method**  
`POST`    

**URL Parameters**  
`None`

**Data Parameters**  
```
{
parkingSpaceAvailabilityFlag : [Boolean],
startDateTime : [String],
endDateTime : [String],
parkingSpaceRate : [Float],
}

``` 
**Success Response**    
Returns the status to the app if added successfully  
HTTP Code: 200  
Response: `{status:[String]}`  

**Error Response**  
HTTP Code: 400 Bad Request  
Response: `{status: "Booking Incomplete" }`  
  
**Test call in Java or Curl**  
Do it Later

**Additional Notes**  
None

## Other notes
[User Story Template](https://github.com/deobhushan88/fleaparking/wiki/User-Story-Template)  
