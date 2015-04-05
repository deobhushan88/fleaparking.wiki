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
```  

**Error Response**  
HTTP Code: 400 Bad Request  
Response:  
```  
{  
    status: "getting auth token from google failed"  // failure in getting access, refresh token from Google  
         OR "invalid clientId in token"              // the clientId in the token is invalid -> illegal request  
         OR "invalid token"                          // outdated or illegal token as cannot be verified  
         OR "token missing"                          // token not sent with the POST request
}  
```  

HTTP Code : 500 Internal Server Error
  
**Test call in Java or Curl**  
TBD

**Additional Notes**  
None  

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
HTTP Code : 200 OK (and on the android side: reset the userToken AND delete the JobService (idTokenService))

**Error Response**  
TBD  
  
**Test call in Java or Curl**  
TBD  

**Additional Notes**  
- Further, the app will log out the user, i.e. the app's local state will reflect that the user is logged out.

