#### 1. Create Branch Bank
`POST /bank/`

Body
```JSON
    {
        "bankName": "Bank",
        "latitude": 12.0,
        "longitude": 12.0,
        "balance": [
            {
                "amount": 20000000.00,
                "currency": "USD"
            },
            {
                "amount": 40000000000.00,
                "currency": "THB"
            }
        ],
        "url": "http://localhost:8081"
    }
```
Response
```JSON
    {
        "bankName": "Bank",
        "latitude": 12.0,
        "longitude": 12.0,
        "balance": [
            {
                "amount": 20000000.00,
                "currency": "USD"
            },
            {
                "amount": 40000000000.00,
                "currency": "THB"
            }
        ],
        "url": "http://localhost:8081"
    }
```

#### 2. GetAllBank
`Get /bank/`

Body
```JSON
```
Response
```JSON
[
    {
        "id": 1,
        "bankName": "CentralBank",
        "latitude": 13.9106,
        "longitude": 100.5515,
        "balance": [
            {
                "amount": 2000000000.00,
                "currency": "THB"
            },
            {
                "amount": 500000000.00,
                "currency": "USD"
            }
        ],
        "url": null
    },
    {
        "id": 7,
        "bankName": "Bank",
        "latitude": 12.0,
        "longitude": 12.0,
        "balance": [
            {
                "amount": 20000000.00,
                "currency": "USD"
            },
            {
                "amount": 40000000000.00,
                "currency": "THB"
            }
        ],
        "url": null
    }
]
```
#### 3. GetBankDetailById
`Get /bank/{id}`

Body
```JSON
```
Response
```JSON
{
    "id": 1,
    "bankName": "CentralBank",
    "latitude": 13.9106,
    "longitude": 100.5515,
    "balance": [
        {
            "amount": 2000000000.00,
            "currency": "THB"
        },
        {
            "amount": 500000000.00,
            "currency": "USD"
        }
    ],
    "url": null
}
```

#### 4. Create cbts package
`POST /cbts-package`

Body
```JSON
{
    "branchId": 7,
    "amount": 1000,
    "currency": "USD"
}
```

Response
```
CashPackage Created
```

#### 5. Update CBTS package (Driver Scan)
`PUT /cbts-package/{packageId}`

Body
```JSON
{
    "method": "sent",
    "actionTime": 1647692973757
}
```
Response
```
Update CashPackage Completed
```

#### 6. Get Cash inside CBTS Package
`GET /cbts-package/{packageId}`

Body
```JSON
```
Response
```
{
    "amount": 1000.00,
    "currency": "USD"
}
```

#### 7. Get All CBTS Package
`GET /cbts-package`

Body
```
```
Response
```
[
    {
        "packageId": "197e9cae-0571-4a8a-8916-32caa72e6e79",
        "branchId": 7,
        "amount": 1000.00,
        "currency": "USD",
        "sendStatus": false,
        "receiveStatus": false,
        "receivedTime": null,
        "sentTime": null
    },
    {
        "packageId": "f26ce2ac-ed71-4f51-8426-d741958befe9",
        "branchId": 7,
        "amount": 1000.00,
        "currency": "USD",
        "sendStatus": false,
        "receiveStatus": false,
        "receivedTime": null,
        "sentTime": null
    }
]
```

#### 8. Get All BBS Package
`GET /bbs-package`

Body
```
```
Response
```
[
    {
        "packageId": "153400f2-52be-45b9-be97-a9b7a5928a0f",
        "branchId": 7,
        "sendStatus": null,
        "receiveStatus": null,
        "receivedTime": null,
        "sentTime": null
    }
]
```

#### 9. Update BBS Package Status (Driver Scan)
`PUT /bbs-package/{packageId}`

Body
```
{    
    "method": "received",
    "actionTime": 1647692973757
}
```
Response
```
Update CashPackage Completed
```

#### 10. Get Cash inside BBS Package Status
`GET /bbs-package/{packageId}`

Body
```
```
Response
```
{
    "amount": 1000.00,
    "currency": "USD"
}
```

#### 11. Create MoneyTruck
`POST /money-truck`

Body
```
{
    "truckName": "Truck 1",
    "latitude" : 12,
    "longitude" : 12,
    "timestamp": 1647692973757
}
```
Response
```
Created
```

#### 12. Updata MoneyTrucklocation
`PUT /money-truck`

Body
```
{
    "id": 13,
    "latitude" : 15,
    "longitude" : 15,
    "timestamp": 1647692973757
}
```
Response
```
Updated
```
#### 13. Get All MoneyTruck Recent Location
`GET /money-truck/current`

Body
```
```
Response
```
[
    {
        "id": 16,
        "truckName": "Truck 1",
        "latitude": 12.0,
        "longitude": 12.0,
        "timestamp": "2022-03-19T12:29:33.757+00:00"
    },
    {
        "id": 18,
        "truckName": "Truck 2",
        "latitude": 12.0,
        "longitude": 12.0,
        "timestamp": "2022-03-19T12:29:33.757+00:00"
    }
]
```

#### 14. Get Recent MoneyTruck Location By Id
`GET /money-truck/{id}/current`

Body
```
```
Response
```
{
    "id": 16,
    "truckName": "Truck 1",
    "latitude": 12.0,
    "longitude": 12.0,
    "timestamp": "2022-03-19T12:29:33.757+00:00"
}
```




