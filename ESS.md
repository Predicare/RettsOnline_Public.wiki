## Request   
Base-url: https://www.rettsonline.com/resources/api/v1/    
Endpoint: /ess/{version}/{language_id}/{user_id}/{local_adjustments}   

{version}: RETTS version,     
{language}: RETTS language code, (1 = Swedish, 2 = Norwegian)      
{user_id}: user id,     
{local_adjustments}: (boolian) true = fetching RETTS local adjustments, false = fetching RETTS without local adjustments    
  
Json           
```curl
  --request GET    
  --url https://www.rettsonline.com/resources/api/v1/ess/2018/1/1377/true    
  --header 'Accept: application/json'   
  --header 'apikey: 626e17a5-fe09-487e-b0b8-c1efe1c27ab6'     
```    
XML       
```curl
  --request GET    
  --url https://www.rettsonline.com/resources/api/v1/ess/2018/1/1377/true    
  --header 'Accept: application/xml'   
  --header 'apikey: 626e17a5-fe09-487e-b0b8-c1efe1c27ab6'     
```
    

## Response   
Number in brackets[] show corresponding information in example ess -> https://raw.githubusercontent.com/Predicare/RettsOnline_Public/master/EssExampleSV.jpg  
```
{
    "version": "2018", //Version name [3]
    "type": "RETTS", //Document type [2]
    "language": {
        "languageId": 1, //Integer that is unique for the language
        "languageName": "Svenska", //Language name, (Svenska, Norsk)
        "languageCode": "sv" //Unique language code (sv, no)
    },
    "creationDate": "2017-12-18 13:49", //Date when the this document was created
    "creationUserName": "marcus.blidkvist@predicare.se", 
    "published": true, //Will allways be true if the document was fetched from the api
    "releaseDate": "2018-01-12 00:00", //Date when this version was publicaly available 
    "releaseUserName": "marcus.blidkvist@predicare.se",
    "revisionDate": "2018-03-21 16:05", //Date when the document was last updated
    "ess": [
        {
            "number": 1, // [1]
            "lastSavedDate": null,
            "lastSavedUserName": null,
            "essSearchPhrase": [
                {
                    "searchPhrase": "Förmaksflimmer/fladder", // [4]
                    "essCode": {
                        "codeType": "ICD10",
                        "code": "I48.9" // [5]
                    },
                    "sortNumber": 1 // this is a rule for displaying information. Items with higher number should be displayed under items with lower number. 
                },
                {
                    "searchPhrase": "Onormal hjärtrytm", // [4]
                    "essCode": {
                        "codeType": "ICD10",
                        "code": "R00" // [5]
                    },
                    "sortNumber": 2
                }
            ],
            "essPreaction": [
                {
                    "description": "EKG", //[8]
                    "isNumber": false,
                    "max": null,
                    "min": null,
                    "sortNumber": 1
                }
            ],
            "essLink": [
                {
                    "description": "Vid samtidig dyspné  se", // [6]
                    "essTargetNumber": 4, // [7]
                    "sortNumber": 1
                },
                {
                    "description": "Vid samtidig bröstsmärta se", // [6]
                    "essTargetNumber": 5, // [7]
                    "sortNumber": 2
                }
            ],
            "essInfo": [
                {
                    "text": "Behovet av ultraljudskardiografi avgörs av lokala rutiner", // [11]
                    "textType": 3,
                    "sortNumber": 1
                },
                {
                    "text": "Onormal hjärtrytm är ett symtom som kan vara orsakat av allvarliga arytmier som endast fångas intermittent men kan också vara av helt ofarlig karaktär men där patienten upplever extraslag. Extraslag kan ge symtom men vid undersökningstillfället kan extraslag saknas.\nPlötslig medvetandeförlust utan föregående symtom och utan misstanke om bakomliggande krampsjukdom kan behöva en annan och mer skyndsam handläggning. Samtidigt är det ibland svårt att skilja medvetandeförlust vid arytmier från psykosomatiska orsakade symtom. Försök att anamnestiskt skilja på medvetandeförlust med prodromalsymtom (förkänningar), från medvetandeförluster som kommer plötsligt, utan förvarning och där patienten vaknar upp på golvet. Notera alltid debuttid och följ lokal rutin för vidare klinisk handläggning.", // [12]
                    "textType": 1,
                    "sortNumber": 2
                }
            ],
            "essSymptom": [
                {
                    "description": "AV-Block III", // [9]
                    "essCodes": null,
                    "essRisklevel": 1,
                    "sortNumber": 1,
                    "essPreaction": null,
                    "essPreactionLimit": null
                },
                {
                    "description": "AV-Block II",  // [9]
                    "essCodes": null,
                    "essRisklevel": 2,
                    "sortNumber": 2,
                    "essPreaction": null,
                    "essPreactionLimit": null
                },
                {
                    "description": "Upprepade medvetandeförluster",  // [9]
                    "essCodes": null,
                    "essRisklevel": 2,
                    "sortNumber": 3,
                    "essPreaction": null,
                    "essPreactionLimit": null
                },
                {
                    "description": "Vid samtidig bröstsmärta och/eller dyspné",  // [9]
                    "essCodes": null,
                    "essRisklevel": 2,
                    "sortNumber": 4,
                    "essPreaction": null,
                    "essPreactionLimit": null
                },
                {
                    "description": "Vid samtidiga vegetativa symtom",  // [9]
                    "essCodes": null,
                    "essRisklevel": 2,
                    "sortNumber": 5,
                    "essPreaction": null,
                    "essPreactionLimit": null
                },
                {
                    "description": "Enstaka medvetandeförlust",  // [9]
                    "essCodes": null,
                    "essRisklevel": 3,
                    "sortNumber": 6,
                    "essPreaction": null,
                    "essPreactionLimit": null
                },
                {
                    "description": "Nydebuterat eller recidiverande förmaksflimmer",  // [9]
                    "essCodes": null,
                    "essRisklevel": 3,
                    "sortNumber": 7,
                    "essPreaction": null,
                    "essPreactionLimit": null
                },
                {
                    "description": "Tidigare känt hjärtfel/hjärtopererad",  // [9]
                    "essCodes": null,
                    "essRisklevel": 3,
                    "sortNumber": 8,
                    "essPreaction": null,
                    "essPreactionLimit": null
                },
                {
                    "description": "Inget av ovanstående",  // [9]
                    "essCodes": null,
                    "essRisklevel": 4,
                    "sortNumber": 9,
                    "essPreaction": null,
                    "essPreactionLimit": null
                },
                {
                    "description": "Efter undersökning inget omedelbart behov av akutsjukvård",  // [9]
                    "essCodes": null,
                    "essRisklevel": 5,
                    "sortNumber": 10,
                    "essPreaction": null,
                    "essPreactionLimit": null
                }
            ],
            "essProcessaction": [
                {
                    "description": "Röda prover", // [10]
                    "risklevel": 1,
                    "sortNumber": 1
                },
                {
                    "description": "Orange prover", // [10]
                    "risklevel": 2,
                    "sortNumber": 2
                },
                {
                    "description": "Gula prover", // [10]
                    "risklevel": 3,
                    "sortNumber": 3
                }
            ]
        },

    ]
}
```