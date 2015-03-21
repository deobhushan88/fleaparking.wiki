**Title**  
Authenticating the user against Google credentials.  

**URL Structure**  
`/auth`  

**HTTP Method**  
`GET`    

**URL Parameters**  
None   

**Data Parameters**  
None  

**Success Response**    
HTTP Code : 302 Found (redirection URI SHOULD be given by the Location field in the response header)    

**Error Response**  
Handled by Google  
  
**Test call in Java or Curl**  
TBD  

**Additional Notes**  
- The location field in the header, in this case will be set to Google's authorization page. On this page the user will enter their Google credentials and then give permissions. After this, Google will send a 302 redirect to our specified callback URL (this endpoint is defined below).

----

**Title**  
Callback endpoint : once user is authenticated and has given permissions, Google will redirect the app to this endpoint.

**URL Structure**  
`/auth/callback`   

**HTTP Method**  
`GET`  

**URL Parameters**  
_Required:_  
`code : [String]`

**Data Parameters**  
None  

**Success Response**    
HTTP Code : 200 OK
Response: TBD  

**Error Response**  
HTTP Code : 401 Unauthorized (The response MUST include a WWW-Authenticate header field)  

HTTP Code: 400 Bad Request  
Response: `{status: "Incorrect Information Provided" }`  

HTTP Code : 500 Internal Server Error
  
**Test call in Java or Curl**  
TBD

**Additional Notes**  
- On receiving a request on this endpoint, the server will send the "code" to the Google token endpoint.  
- Then, Google will return the auth token to the server. Server can use this token to fetch user email, name, etc.  
- Then the server can get rid of the token, and generate a cookie (userCredentials) to store against the users' entry in the database.  
- Finally, the server responds with a 200 OK and a Set-Cookie that was generated in step above.  

----  
**Title**  
Log out the user.  

**URL Structure**  
`/logout`  

**HTTP Method**  
`GET`    

**URL Parameters**  
None   

**Data Parameters**  
None  

**Success Response**    
HTTP Code : 200 OK (and reset the Cookie (userCredentials) to blank / remove the cookie)

**Error Response**  
Handled by Google  
  
**Test call in Java or Curl**  
TBD  

**Additional Notes**  
- The cookie that was set (userCredentials) will be removed from the database and also at the app side (using Set-Cookie header). Further, the app will log out the user, i.e. the app's local state will reflect that the user is logged out.

