### CBTS API Detail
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
