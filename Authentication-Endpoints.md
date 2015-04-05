**Title**  
Client (Android app) checks if user needs authentication.  

**URL Structure**  
`/auth`  

**HTTP Method**  
`GET`    

**URL Parameters**  
None   

**Data Parameters**  
None  

**Success Response**    
HTTP Code : 200 OK  

Response:  
```  
{  
    scopes : "plus_login",  
    has_refresh_token : false  
}  
```  

**Error Response**  
None  
  
**Test call in Java or Curl**  
TBD  

**Additional Notes**  
None  

----

**Title**  
Here is where we verify the received idToken to authenticate the user. Currently, we also use the code received and exchange it for access and refresh tokens from Google, although we do not use these 2 tokens in our application.  

**URL Structure**  
`/auth/callback`   

**HTTP Method**  
`GET`  

**URL Parameters**  
None  

**Data Parameters**  
_Required_:  
```  
    serverAuthCode : [String]  
    idToken : [String]  
```  

**Success Response**    
HTTP Code : 200 OK
Response:  
```  
{  
    status : "authenticated"  
    expiry : [String]    
}  

**Error Response**  
HTTP Code: 400 Bad Request  
Response:  
```  
{  
    status: "getting auth token from google failed"  // failure in getting access, refresh token from google  
         OR "authenticated"                          // 
         OR "invalid clientId in token"  
         OR "invalid token"  
         OR "token missing"  
}  
```  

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

