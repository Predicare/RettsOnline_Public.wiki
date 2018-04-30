# Introduction
This is the documentation for rettsonline API.  

# Overview    
A response can be in xml or json. The 'Accept' header in the request will determine the response format.  
  
#### json
Accept: application/json     
    
#### xml    
Accept: application/xml

# Authentication
All api calls has to provide an api-key in a custom header. The api-key is associated to one or more rettsonline users.   
Header:    
apikey: "626r35y1-fe09-487e-o0dsb8-c1efe1cqi9ox"    

# Status Codes     
###  200 OK   
A successful request will respond with status 200    
    
### 204 No Content
A request can respond with 204 if the requested language or retts version is not found.   
    
### 401 Unauthorized    
If no api-key is provided, or if the api-key is not associated with the user id, the request will respond with 401.    
   
### 403 Forbidden
Server will respond with status 403 if the account the requested user belongs to doesn't have a valid license.    
   
   
# Response   
Please see sample response in right column. Number in brackets[] show corresponding information in example ess -> https://raw.githubusercontent.com/Predicare/RettsOnline_Public/master/EssExampleSV.jpg  