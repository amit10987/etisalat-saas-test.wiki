Application is created in spring-boot and can be run simply executing below command from the base directory.

**mvn spring-boot:run**

following are the sample request and response for the services:

**ACCOUNT CREATION**

URL: http://localhost:8080/account/create

Method: POST

Request: 
`{"etisalat_account_number":"1817", "email": "test788098154@test.com", "contact_number": "555565555", "planID": "127"}`

Response: 
`{ "data": { "accountID": "1111111", "productID": "1098534368", "planID": "127", "test_mode": true, "etisalat_account_number": "1817" } }`

***

**ACCOUNT SUSPENSION**

URL: http://localhost:8080/account/suspend

Method: POST

Request: 

`{"etisalat_account_number":"2018217289"}`

Response: 

 { "data": { "accountID": "1111111", "test_mode": true, "etisalat_account_number": "2018217289" } }

***

**PRODUCT CREATION**

URL: http://localhost:8080/product/create

Method: POST

Request: `{"etisalat_account_number":"2105642438", "planID": "127"}`

Response: 

`{"data":{"accountID":"1111111","productID":"1794024057","planID":"127","test_mode":true,"etisalat_account_number":"2105642438"}}`


***

**PRODUCT SUSPENSION**

URL: http://localhost:8080/product/suspend

Method: POST

Request: `{"etisalat_account_number":"2105642438", "productID": "1476031171"}`

Response: `{"data":{"productID":"1476031171","test_mode":true,"etisalat_account_number":"2105642438"}}`


***


**PRODUCT REACTIVATION**

URL: http://localhost:8080/product/reactivate

Method: POST

Request:
http://localhost:8080/product/reactivate

Response:
`{"data":{"productID":"1476031171","test_mode":true,"etisalat_account_number":"2105642438"}}`



***

**BILLING INFO**

URL: http://localhost:8080/billing/info/235435

Method: GET

RESPONSE: 
`{     "data": [         {             "accountID": "70",             "productID": "117",             "planID": "123",             "planName": "Website 5 pages",             "running": "Y",             "test_mode": false,             "etisalat_account_number": "42942060",             "tyc_date": "2018-05-12 11:44:30"         },         {             "accountID": "529",             "productID": "576",             "planID": "123",             "planName": "Website 5 pages",             "running": "Y",             "test_mode": false,             "etisalat_account_number": "43313330",             "tyc_date": "2018-11-13 10:43:42"         }]}`