Source: http://www.w3.org/TR/NOTE-datetime  

We will use the following format while passing values between app and backend, which indicates date, time and time zone indicator:  
```  
__Example :__ 
Complete date plus hours, minutes and seconds:  
      YYYY-MM-DDThh:mm:ssTZD (eg 1997-07-16T19:20:30+01:00)  
```  
Note that, Android/Java SimpleDateFormat would format above date as follows, without the ":" in the time zone -  
`1997-07-16T19:20:30+0100`  

So, it becomes necessary to match this in the backend/database as well, at least when returning value to the app.  
From Postgres documentation, it seems like it supports both these variations:  
http://www.postgresql.org/docs/8.4/static/datatype-datetime.html  