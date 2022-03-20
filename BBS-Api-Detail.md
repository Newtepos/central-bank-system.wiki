#### 1. Create BBS Package
`POST /bbs-package`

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
Package Created
```

#### 2. Read BBS package by Id
`GET /bbs-package/{packageId}`

Body
```
```
Response
```JSON
{
    "amount": 1000.00,
    "currency": "USD"
}
```

#### 3. Read CBTS package by Id
`GET /cbts-package/{packageId}`

Body
```
```
Response
```JSON
{
    "amount": 1000.00,
    "currency": "USD"
}
```