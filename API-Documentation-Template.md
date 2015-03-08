Please try to follow this markdown template. Adapted from http://bocoup.com/weblog/documenting-your-api/   

----
**Title**  
Title for this endpoint. If the endpoint has CRUD, i.e. has functionality for the 4 HTTP verbs, then repeat this template for each verb.  

**URL Structure**  
`/users` or `/users/:id`  

**HTTP Method**  
`GET` or `POST` or `DELETE` or `PUT`  

**URL Parameters**  
List the parameters which can be specified in the URL. Categorize them as Required or Optional, and provide data type and example.  
*Required:*  
`id=[integer]`  
example: id=10  

*Optional*  
`location=[string]`  
example: location="Paris"  

**Data Parameters**  
If making a POST request, what does the payload looks like. Give format and an example.  
```
{
  u : {
    email : [string],
    name : [string],
    current_password : [alphanumeric]
    password : [alphanumeric],
    password_confirmation : [alphanumeric]
  }
}
```

**Success Response**  
Give the status code and response format with example.  
*HTTP Code:* 200  
*Response:* `{status: "OK"}`  

**Error Response**  
Give ALL the error codes returned by the endpoint for various error conditions with the response and example.  
*HTTP Code:* 401 UNAUTHORIZED  
*Response:* `{status: "Please log in"}`  
*HTTP Code:* 404 NOT FOUND    
*Response:* `{status: "Page not found"}`  

**Test call in Java or Curl**  
Sample call to this API in Java or Curl.  

**Notes**  
Additional notes if any.  

**Title**  
### `Add a Parking Space`    

**URL Structure**  
`/users/parkingspace/`   

**HTTP Method**  
`POST`    

**URL Parameters**  
  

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
Response: `{ParkingId:[String]}`  

**Error Response**  
HTTP Code: 400 Bad Request  
Response: `{status: "incomplete details" }`  
  
**Test call in Java or Curl**  
Do it Later

**Additional Notes**  

Some features of this call still needs to be decided like authentication, Photo upload,format for geoLat,geoLong etc.
  

----