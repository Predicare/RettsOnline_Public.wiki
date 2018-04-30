## Request   
Base-url: https://www.rettsonline.com/resources/api/v1/    
Endpoint: /vp/{version}/{language_id}/{user_id}

{version}: RETTS version,     
{language}: RETTS language code, (1 = Swedish, 2 = Norwegian)      
{user_id}: user id,     
  
Json           
```curl
  --request GET    
  --url https://www.rettsonline.com/resources/api/v1/vp/2018/1/1377     
  --header 'Accept: application/json'   
  --header 'apikey: 626e17a5-fe09-487e-b0b8-c1efe1c27ab6'     
```    
XML       
```curl
  --request GET    
  --url https://www.rettsonline.com/resources/api/v1/vp/2018/1/1377     
  --header 'Accept: application/xml'   
  --header 'apikey: 626e17a5-fe09-487e-b0b8-c1efe1c27ab6'     
```
    

## Response   
