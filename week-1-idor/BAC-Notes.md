wiener:peter
administrator:admin.
 Now after signing in as admin we were able to get the requist of upgrading the user / u can get in case the account was a former admin ther is a lot of cases to get the request so if we tries to use it again it will
return
 HTTP/1.1 401 Unauthorized
Content-Type: application/json; charset=utf-8
X-Frame-Options: SAMEORIGIN
Connection: close
Content-Length: 14
"Unauthorized"
But as it seems that we were able to escape this by changing the method to get  


secon lab 
Almost same idea as the preveious one but we need to change the cookies sense the system checks it while keeping the same cookies for the account not the admin one
last lab was about changing the X-Original-URL header to /admin
since the system was’nt validating it 
