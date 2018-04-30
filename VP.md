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
Number in brackets[] show corresponding information in example VP ->     
https://raw.githubusercontent.com/Predicare/RettsOnline_Public/master/VPExample.jpg     
```
{
    "version": "2017",
    "language": {
        "languageId": 1,
        "languageName": "Svenska",
        "languageCode": "sv"
    },
    "vpHeader": [
        {
            "type": "ADULT",
            "vp": [
                {
                    "vpCategory": "A", 
                    "description": "Ofri luftväg", // [1]
                    "essRisklevel": 1,
                    "parameterId": "ae4d9244-be4c-4d2f-8700-258d2225d0d3", // unique id for parameter
                    "essCode": null,
                    "sortnumber": 1, 
                    "measureinterval": null,
                    "measureValue": null,
                    "measureLimit": null
                },
                {
                    "vpCategory": "A",
                    "description": "Hotad luftväg", // [1]
                    "essRisklevel": 2,
                    "parameterId": "514f0a81-457e-4276-b917-598e7bb3094b",
                    "essCode": null,
                    "sortnumber": 28,
                    "measureinterval": null,
                    "measureValue": null,
                    "measureLimit": null
                },
                {
                    "vpCategory": "A",
                    "description": "Fri luftväg", // [1]
                    "essRisklevel": 4,
                    "parameterId": "ce493686-b5e2-489b-b443-bfa6c4a20791",
                    "essCode": null,
                    "sortnumber": 2,
                    "measureinterval": null,
                    "measureValue": null,
                    "measureLimit": null
                },
                {
                    "vpCategory": "A",
                    "description": "-",
                    "essRisklevel": 3,
                    "parameterId": "0ea3f1aa-7a5a-4cba-b1f7-9a365bf1aec0",
                    "essCode": null,
                    "sortnumber": 30,
                    "measureinterval": null,
                    "measureValue": null,
                    "measureLimit": null
                },
                {
                    "vpCategory": "E",
                    "description": "-",
                    "essRisklevel": 1,
                    "parameterId": "0ea3f1aa-7a5a-4cba-b1f7-9a365bf1aec0",
                    "essCode": null,
                    "sortnumber": 31,
                    "measureinterval": null,
                    "measureValue": null,
                    "measureLimit": null
                },
                {
                    "vpCategory": "B",
                    "description": "AF",
                    "essRisklevel": 4,
                    "parameterId": "c8658f88-65e5-4808-bf02-53ee9cf09d4e",
                    "essCode": null,
                    "sortnumber": 8,
                    "measureinterval": { // [2]
                        "low": 8,
                        "high": 25,
                        "unit": "/min"
                    },
                    "measureValue": {
                        "description": "AF",
                        "max": 32,
                        "min": 8,
                        "unit": null,
                        "sortnumber": 6
                    },
                    "measureLimit": null
                },
                {
                    "vpCategory": "B",
                    "description": "AF",
                    "essRisklevel": 1,
                    "parameterId": "c8658f88-65e5-4808-bf02-53ee9cf09d4e",
                    "essCode": null,
                    "sortnumber": 3,
                    "measureinterval": null,
                    "measureValue": {
                        "description": "AF",
                        "max": 32,
                        "min": 8,
                        "unit": null,
                        "sortnumber": 6
                    },
                    "measureLimit": { // [3]
                        "operator": ">",
                        "value": 30,
                        "unit": "/min"
                    }
                },

}
```     