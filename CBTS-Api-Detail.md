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
#### 15. Get CBTS Package QRCode (Base64)
`GET /cbts-package/{packageId}/qr-code`

Body
```
```
Response
```
{
    "sendQRCodeBase64": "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",
    "receiveQRCodeBase64": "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"
}
```

#### 16. SCAN CBTS Package (Sent)
`GET /cbts-package/{packageId}/qr-code/send/true`

Body
```
```
Response
```
{
package sent
}
```

#### 17. SCAN CBTS Package (Received)
`GET /cbts-package/{packageId}/qr-code/receive/true`

Body
```
```
Response
```
{
package received
}
```

#### 18. Get BBS Package QRCode (Base64)
`GET /bbs-package/{packageId}/qr-code`

Body
```
```
Response
```
{
    "sendQRCodeBase64": "iVBORw0KGgoAAAANSUhEUgAAAPoAAAD6CAYAAACI7Fo9AAAbaUlEQVR4Xu3SQZIEKZIEwJH9/59nr93qmFT4kEBkCge9IGZGJFX/+e9///uf67p+Wzm4ruv3lIPrun5PObiu6/eUg+u6fk85uK7r95SD67p+Tzm4ruv3lIPrun5PObiu6/eUg+u6fk85uK7r95SD67p+Tzm4ruv3lIPrun5PObiu6/eUg+u6fk85uK7r95SD67p+Tzm4ruv3lIPrun5PObiu6/eUg+u6fk85uK7r95SD67p+Tzm4ruv3lIPrun5PObiu6/eUg+u6fk85uK7r95SD67p+Tzm4ruv3lIPd/vOf//vvW/htHW6lPTO7ciP2UtfMbG6G++kOMyf5bSeUg918lJP8tg630p6ZXbkRe6lrZjY3w/10h5mT/LYTysFuPspJfluHW2nPzK7ciL3UNTObm+F+usPMSX7bCeVgNx/lJL+tw620Z2ZXbsRe6pqZzc1wP91h5iS/7YRysJuPcpLf1uFW2jOzKzdiL3XNzOZmuJ/uMHOS33ZCOdjNR9n1MN6Z7jUzm3vKrcReYi91zST2Zrnf4VbaM7OCd+669y/lYDcfZdfDeGe618xs7im3EnuJvdQ1k9ib5X6HW2nPzAreuevev5SD3XyUXQ/jneleM7O5p9xK7CX2UtdMYm+W+x1upT0zK3jnrnv/Ug5281F2PYx3pnvNzOaeciuxl9hLXTOJvVnud7iV9sys4J277v1LOdjNR9n1MN6Z7jUzm3vKrcReYi91zST2Zrnf4VbaM7OCd+669y/lYDcfJT2MmQ630p6ZFbwz3Wsm5Wa4n+4wk9hLXTNvyz3lVtozc0I52M1HSQ9jpsOttGdmBe9M95pJuRnupzvMJPZS18zbck+5lfbMnFAOdvNR0sOY6XAr7ZlZwTvTvWZSbob76Q4zib3UNfO23FNupT0zJ5SD3XyU9DBmOtxKe2ZW8M50r5mUm+F+usNMYi91zbwt95Rbac/MCeVgNx8lPYyZDrfSnpkVvDPdayblZrif7jCT2EtdM2/LPeVW2jNzQjnYzUdJD2Omw620ZyblnnJrdm+G35HY63RH3Erspa6ZxF7qmulwK+2ZOaEc7OajpIcx0+FW2jOTck+5Nbs3w+9I7HW6I24l9lLXTGIvdc10uJX2zJxQDnbzUdLDmOlwK+2ZSbmn3Jrdm+F3JPY63RG3Enupayaxl7pmOtxKe2ZOKAe7+SjpYcx0uJX2zKTcU27N7s3wOxJ7ne6IW4m91DWT2EtdMx1upT0zJ5SD3XyU9DBmOtxKe2ZS7im3Zvdm+B2JvU53xK3EXuqaSeylrpkOt9KemRPKwW4+SnoYMx1upT0zib1O99P8jvQtZhJ7ne6IW2nPTGIvdc10ck+5lfbMnFAOdvNR0sOY6XAr7ZlJ7HW6n+Z3pG8xk9jrdEfcSntmEnupa6aTe8qttGfmhHKwm4+SHsZMh1tpz0xir9P9NL8jfYuZxF6nO+JW2jOT2EtdM53cU26lPTMnlIPdfJT0MGY63Ep7ZhJ7ne6n+R3pW8wk9jrdEbfSnpnEXuqa6eSecivtmTmhHOzmo6SHMdPhVtozk9jrdD/N70jfYiax1+mOuJX2zCT2UtdMJ/eUW2nPzAnlYDcfZdfDeGe610xi72R3xN7J7qd5Z7rXzAreuevev5SD3XyUXQ/jneleM4m9k90Reye7n+ad6V4zK3jnrnv/Ug5281F2PYx3pnvNJPZOdkfsnex+mneme82s4J277v1LOdjNR9n1MN6Z7jWT2DvZHbF3svtp3pnuNbOCd+669y/lYDcfZdfDeGe610xi72R3xN7J7qd5Z7rXzAreuevev5SD3XyUk/y29H1mbu47cqf4bSeUg918lJP8tvR9Zm7uO3Kn+G0nlIPdfJST/Lb0fWZu7jtyp/htJ5SD3XyUk/y29H1mbu47cqf4bSeUg918lJP8tvR9Zm7uO3Kn+G0nlIPrb/4hO9xK7HW41eFWYm+W+4m965lycP3Nf74OtxJ7HW51uJXYm+V+Yu96phxcf/Ofr8OtxF6HWx1uJfZmuZ/Yu54pB9ff/OfrcCux1+FWh1uJvVnuJ/auZ8rB9Tf/+TrcSux1uNXhVmJvlvuJveuZcrCbf8gVvHPFve6nO8x0uDXL/XSHmVnupzvMfGvuDcrBbj7UCt654l730x1mOtya5X66w8ws99MdZr419wblYDcfagXvXHGv++kOMx1uzXI/3WFmlvvpDjPfmnuDcrCbD7WCd6641/10h5kOt2a5n+4wM8v9dIeZb829QTnYzYdawTtX3Ot+usNMh1uz3E93mJnlfrrDzLfm3qAc7OZDdbjV2bPX4VZib7Y7Ym+W+x1uJfZS10zKjdib5f6KO1YqB7v5eB1udfbsdbiV2Jvtjtib5X6HW4m91DWTciP2Zrm/4o6VysFuPl6HW509ex1uJfZmuyP2Zrnf4VZiL3XNpNyIvVnur7hjpXKwm4/X4VZnz16HW4m92e6IvVnud7iV2EtdMyk3Ym+W+yvuWKkc7ObjdbjV2bPX4VZib7Y7Ym+W+x1uJfZS10zKjdib5f6KO1YqB7v5eLMP6FbaM5NyI/YSe4m9FbwzsdfhVmIvdc0k9lLXTIdbac9Myu1WDnbzUWYfxq20ZyblRuwl9hJ7K3hnYq/DrcRe6ppJ7KWumQ630p6ZlNutHOzmo8w+jFtpz0zKjdhL7CX2VvDOxF6HW4m91DWT2EtdMx1upT0zKbdbOdjNR5l9GLfSnpmUG7GX2EvsreCdib0OtxJ7qWsmsZe6ZjrcSntmUm63crCbjzL7MG6lPTMpN2IvsZfYW8E7E3sdbiX2UtdMYi91zXS4lfbMpNxu5WA3HyU9jJnZ3Kd5Z7rXTGIvsdfpPuV+Yu8kvy19n5nE3rcpB7v5oOlRzczmPs07071mEnuJvU73KfcTeyf5ben7zCT2vk052M0HTY9qZjb3ad6Z7jWT2EvsdbpPuZ/YO8lvS99nJrH3bcrBbj5oelQzs7lP8850r5nEXmKv033K/cTeSX5b+j4zib1vUw5280HTo5qZzX2ad6Z7zST2Enud7lPuJ/ZO8tvS95lJ7H2bcvBN/GN0/iD2UtdMyj3lVtozk3Ij9k52n3JrlvsreOeblYNv4sN3Ht9e6ppJuafcSntmUm7E3snuU27Ncn8F73yzcvBNfPjO49tLXTMp95Rbac9Myo3YO9l9yq1Z7q/gnW9WDr6JD995fHupayblnnIr7ZlJuRF7J7tPuTXL/RW8883KwTfx4TuPby91zaTcU26lPTMpN2LvZPcpt2a5v4J3vlk52M3H63ArsZe6ZmZzb+dv6PwOex1upT0zKTdib5b7ib23KAe7+VAdbiX2UtfMbO7t/A2d32Gvw620ZyblRuzNcj+x9xblYDcfqsOtxF7qmpnNvZ2/ofM77HW4lfbMpNyIvVnuJ/beohzs5kN1uJXYS10zs7m38zd0foe9DrfSnpmUG7E3y/3E3luUg918qA63Enupa2Y293b+hs7vsNfhVtozk3Ij9ma5n9h7i3LwVj5oh1udPXud7lPuJ/a+oTvi1iz3O9xKe2Zmc7uVg7fy8Trc6uzZ63Sfcj+x9w3dEbdmud/hVtozM5vbrRy8lY/X4VZnz16n+5T7ib1v6I64Ncv9DrfSnpnZ3G7l4K18vA63Onv2Ot2n3E/sfUN3xK1Z7ne4lfbMzOZ2Kwdv5eN1uNXZs9fpPuV+Yu8buiNuzXK/w620Z2Y2t1s52M1H6XAr7ZlJ7HW4lfbMJPY63JrlfrrDTGIvdc10uJX2zKTcU27N7n1KOdjNR+lwK+2ZSex1uJX2zCT2Otya5X66w0xiL3XNdLiV9syk3FNuze59SjnYzUfpcCvtmUnsdbiV9swk9jrcmuV+usNMYi91zXS4lfbMpNxTbs3ufUo52M1H6XAr7ZlJ7HW4lfbMJPY63JrlfrrDTGIvdc10uJX2zKTcU27N7n1KOdjNR+lwK+2ZSex1uJX2zCT2Otya5X66w0xiL3XNdLiV9syk3FNuze59SjnYzUeZfRi3Zrk/e4dbHW6lPTMpN2Kv033K/Q63EnsreGe618wJ5WA3H2X2Ydya5f7sHW51uJX2zKTciL1O9yn3O9xK7K3gneleMyeUg918lNmHcWuW+7N3uNXhVtozk3Ij9jrdp9zvcCuxt4J3pnvNnFAOdvNRZh/GrVnuz97hVodbac9Myo3Y63Sfcr/DrcTeCt6Z7jVzQjnYzUeZfRi3Zrk/e4dbHW6lPTMpN2Kv033K/Q63EnsreGe618wJ5WA3H2UXv2PFt7g/e4dbac9MYm+2+5RbHW4l9ma5n9h7i3Kwmw+1i9+x4lvcn73DrbRnJrE3233KrQ63Enuz3E/svUU52M2H2sXvWPEt7s/e4VbaM5PYm+0+5VaHW4m9We4n9t6iHOzmQ+3id6z4Fvdn73Ar7ZlJ7M12n3Krw63E3iz3E3tvUQ5286F28TtWfIv7s3e4lfbMJPZmu0+51eFWYm+W+4m9tygHb+WDdriV9sx0cjPc73Crs2cvsbeia6bDrbRnJrGXumYSeyeUg7fy8TrcSntmOrkZ7ne41dmzl9hb0TXT4VbaM5PYS10zib0TysFb+XgdbqU9M53cDPc73Ors2Uvsreia6XAr7ZlJ7KWumcTeCeXgrXy8DrfSnplObob7HW519uwl9lZ0zXS4lfbMJPZS10xi74Ry8FY+Xodbac9MJzfD/Q63Onv2EnsrumY63Ep7ZhJ7qWsmsXdCOfgmPmiHWx1udfbsJfYSe6lrppMbsTfL/cReYi+xN8v9FXf8L8rBN/FBO9zqcKuzZy+xl9hLXTOd3Ii9We4n9hJ7ib1Z7q+4439RDr6JD9rhVodbnT17ib3EXuqa6eRG7M1yP7GX2EvszXJ/xR3/i3LwTXzQDrc63Ors2UvsJfZS10wnN2JvlvuJvcReYm+W+yvu+F+Ug2/ig3a41eFWZ89eYi+xl7pmOrkRe7PcT+wl9hJ7s9xfccf/ohx8Ex80sdfpjriV9sysyI3YS+ylrpkOtxJ7qWsmsXeS33ZCOfgmPmhir9MdcSvtmVmRG7GX2EtdMx1uJfZS10xi7yS/7YRy8E180MRepzviVtozsyI3Yi+xl7pmOtxK7KWumcTeSX7bCeXgm/igib1Od8SttGdmRW7EXmIvdc10uJXYS10zib2T/LYTysE38UETe53uiFtpz8yK3Ii9xF7qmulwK7GXumYSeyf5bSeUg918lPQwZhJ7qWsm5Ubspa6ZFbxzlvuzd7iV2EtdMyk3Ym+2O2LvLcrBbj5Ueiwzib3UNZNyI/ZS18wK3jnL/dk73Erspa6ZlBuxN9sdsfcW5WA3Hyo9lpnEXuqaSbkRe6lrZgXvnOX+7B1uJfZS10zKjdib7Y7Ye4tysJsPlR7LTGIvdc2k3Ii91DWzgnfOcn/2DrcSe6lrJuVG7M12R+y9RTnYzYdKj2UmsZe6ZlJuxF7qmlnBO2e5P3uHW4m91DWTciP2Zrsj9t6iHLyBj3eS39bhVmIvsZfYm+X+7B1upT0zK3Ij9jrdEbdOKAdv4EOd5Ld1uJXYS+wl9ma5P3uHW2nPzIrciL1Od8StE8rBG/hQJ/ltHW4l9hJ7ib1Z7s/e4VbaM7MiN2Kv0x1x64Ry8AY+1El+W4dbib3EXmJvlvuzd7iV9sysyI3Y63RH3DqhHLyBD3WS39bhVmIvsZfYm+X+7B1upT0zK3Ij9jrdEbdOKAe7+SizD+NWZ89eh1tpz0xir8OtDrcSe6lrJrGX2EtdM7v4HSe/5Z/KwW4+yuzDuNXZs9fhVtozk9jrcKvDrcRe6ppJ7CX2UtfMLn7HyW/5p3Kwm48y+zBudfbsdbiV9swk9jrc6nArsZe6ZhJ7ib3UNbOL33HyW/6pHOzmo8w+jFudPXsdbqU9M4m9Drc63Erspa6ZxF5iL3XN7OJ3nPyWfyoHu/kosw/jVmfPXodbac9MYq/DrQ63Enupayaxl9hLXTO7+B0nv+WfysEb+FCzj+VWYi+x1+FWh1tpz0zKjdhLXTMpN2Ivdc18K3/XCeXgDXyo2cdyK7GX2Otwq8OttGcm5Ubspa6ZlBuxl7pmvpW/64Ry8AY+1OxjuZXYS+x1uNXhVtozk3Ij9lLXTMqN2EtdM9/K33VCOXgDH2r2sdxK7CX2OtzqcCvtmUm5EXupayblRuylrplv5e86oRy8gQ81+1huJfYSex1udbiV9syk3Ii91DWTciP2UtfMt/J3nVAOdvNRZrmf7jCT2Ot0R9zqcCvtmUm5EXupayblRuylrplObsRe6pqZzb1BOdjNh5rlfrrDTGKv0x1xq8OttGcm5Ubspa6ZlBuxl7pmOrkRe6lrZjb3BuVgNx9qlvvpDjOJvU53xK0Ot9KemZQbsZe6ZlJuxF7qmunkRuylrpnZ3BuUg918qFnupzvMJPY63RG3OtxKe2ZSbsRe6ppJuRF7qWumkxuxl7pmZnNvUA5286FmuZ/uMJPY63RH3OpwK+2ZSbkRe6lrJuVG7KWumU5uxF7qmpnNvUE52M2HSo9lJrGX2EtdMx1uJfZ28TsSe4m9b+iOuLVib7dysJuPkh7GTGIvsZe6ZjrcSuzt4nck9hJ739AdcWvF3m7lYDcfJT2MmcReYi91zXS4ldjbxe9I7CX2vqE74taKvd3KwW4+SnoYM4m9xF7qmulwK7G3i9+R2EvsfUN3xK0Ve7uVg918lPQwZhJ7ib3UNdPhVmJvF78jsZfY+4buiFsr9nYrB7v5KOlhzKTciL1Od8Stzp69xN4K3pnuNdPJjdhL7CX2EnuJvQ63Zvc+pRzs5qOkhzGTciP2Ot0Rtzp79hJ7K3hnutdMJzdiL7GX2EvsJfY63Jrd+5RysJuPkh7GTMqN2Ot0R9zq7NlL7K3gneleM53ciL3EXmIvsZfY63Brdu9TysFuPkp6GDMpN2Kv0x1xq7NnL7G3gneme810ciP2EnuJvcReYq/Drdm9TykHu/ko6WHMpNyIvU53xK3Onr3E3greme4108mN2EvsJfYSe4m9Drdm9z6lHOzmo6SHMZNyT7mV2FvRNZNyM9xP7HW6T7nfucPeSX7bm5WD3Xy89IBmUu4ptxJ7K7pmUm6G+4m9Tvcp9zt32DvJb3uzcrCbj5ce0EzKPeVWYm9F10zKzXA/sdfpPuV+5w57J/ltb1YOdvPx0gOaSbmn3ErsreiaSbkZ7if2Ot2n3O/cYe8kv+3NysFuPl56QDMp95Rbib0VXTMpN8P9xF6n+5T7nTvsneS3vVk5uP7NP26HWyt45yz3O9zaxe/ocCux923KwfVv/sE73FrBO2e53+HWLn5Hh1uJvW9TDq5/8w/e4dYK3jnL/Q63dvE7OtxK7H2bcnD9m3/wDrdW8M5Z7ne4tYvf0eFWYu/blIPr3/yDd7i1gnfOcr/DrV38jg63Envfphzs5oOe5Ld1vs/ebHfEXodbHW4l9lbwznSvmdnciL3E3gnlYDcf5SS/rfN99ma7I/Y63OpwK7G3gneme83M5kbsJfZOKAe7+Sgn+W2d77M32x2x1+FWh1uJvRW8M91rZjY3Yi+xd0I52M1HOclv63yfvdnuiL0OtzrcSuyt4J3pXjOzuRF7ib0TysFuPspJflvn++zNdkfsdbjV4VZibwXvTPeamc2N2EvsnVAOdvNRdj2Md3butZe6ZlJuxF7qmkm5Ge4n9ma5n9jrcOtte59SDnbzUXY9jHd27rWXumZSbsRe6ppJuRnuJ/ZmuZ/Y63DrbXufUg5281F2PYx3du61l7pmUm7EXuqaSbkZ7if2Zrmf2Otw6217n1IOdvNRdj2Md3butZe6ZlJuxF7qmkm5Ge4n9ma5n9jrcOtte59SDnbzUXY9jHd27rWXumZSbsRe6ppJuRnuJ/ZmuZ/Y63DrbXufUg5281HSw5jpcCvtmUm5EXupa2YF70z3mknsJfZ+nb//zcrBbj5eekAzHW6lPTMpN2Ivdc2s4J3pXjOJvcTer/P3v1k52M3HSw9opsOttGcm5Ubspa6ZFbwz3WsmsZfY+3X+/jcrB7v5eOkBzXS4lfbMpNyIvdQ1s4J3pnvNJPYSe7/O3/9m5WA3Hy89oJkOt9KemZQbsZe6ZlbwznSvmcReYu/X+fvfrBzs5uOlBzTT4VbaM9PJPeVWh1sdbiX2Ot2n3O9wq8OttGcm5Z5y64RysJuPkh7GTIdbac9MJ/eUWx1udbiV2Ot0n3K/w60Ot9KemZR7yq0TysFuPkp6GDMdbqU9M53cU251uNXhVmKv033K/Q63OtxKe2ZS7im3TigHu/ko6WHMdLiV9sx0ck+51eFWh1uJvU73Kfc73OpwK+2ZSbmn3DqhHOzmo6SHMdPhVtoz08k95VaHWx1uJfY63afc73Crw620ZyblnnLrhHKwm4+SHsZMh1tpz0zKjdjrcGuW+yt4Z7rXTCc3Yq/DrbRnppMbsXdCOdjNR0kPY6bDrbRnJuVG7HW4Ncv9Fbwz3Wumkxux1+FW2jPTyY3YO6Ec7OajpIcx0+FW2jOTciP2Otya5f4K3pnuNdPJjdjrcCvtmenkRuydUA5281HSw5jpcCvtmUm5EXsdbs1yfwXvTPea6eRG7HW4lfbMdHIj9k4oB7v5KOlhzHS4lfbMpNyIvQ63Zrm/gneme810ciP2OtxKe2Y6uRF7J5SD3XyUXQ/jneleMyn3lFuJvRVdMyn3lFtpz8zJ3Kd55657/1IOdvNRdj2Md6Z7zaTcU24l9lZ0zaTcU26lPTMnc5/mnbvu/Us52M1H2fUw3pnuNZNyT7mV2FvRNZNyT7mV9syczH2ad+669y/lYDcfZdfDeGe610zKPeVWYm9F10zKPeVW2jNzMvdp3rnr3r+Ug918lF0P453pXjMp95Rbib0VXTMp95Rbac/Mydyneeeue/9SDnbzUU7y29L3mdmVG7GXumZmuZ/YS10zu/gdK3jnCeVgNx/lJL8tfZ+ZXbkRe6lrZpb7ib3UNbOL37GCd55QDnbzUU7y29L3mdmVG7GXumZmuZ/YS10zu/gdK3jnCeVgNx/lJL8tfZ+ZXbkRe6lrZpb7ib3UNbOL37GCd55QDnbzUU7y29L3mdmVG7GXumZmuZ/YS10zu/gdK3jnCeXguq7fUw6u6/o95eC6rt9TDq7r+j3l4Lqu31MOruv6PeXguq7fUw6u6/o95eC6rt9TDq7r+j3l4Lqu31MOruv6PeXguq7fUw6u6/o95eC6rt9TDq7r+j3l4Lqu31MOruv6PeXguq7fUw6u6/o95eC6rt9TDq7r+j3l4Lqu31MOruv6PeXguq7fUw6u6/o95eC6rt9TDq7r+j3l4Lqu31MOruv6PeXguq7fUw6u6/o95eC6rt/z/0kfX0HmbzCeAAAAAElFTkSuQmCC",
    "receiveQRCodeBase64": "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"
}
```

#### 19. SCAN BBS Package (Sent)
`GET /bbs-package/{packageId}/qr-code/send/true`

Body
```
```
Response
```
{
package sent
}
```

#### 20. SCAN BBS Package (Received)
`GET /bbs-package/{packageId}/qr-code/receive/true`

Body
```
```
Response
```
{
package received
}




