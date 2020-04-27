Welcome

* [Token](#token-controller) - The token controller is used to authenticate clients
* [Sport](#sport) - Sport request
* [League](#league) - League request
* [Story](#story) - Story request
* [Story Type](#story-type) - Story Type request
* [Game](#) - Story Type request

### Token Controller
The token controller is used to authenticate client and provide a JWT token for use on subsequent calls to the API

**Request URI**

| Method | Uri |
| :--- |:--- |
| POST| https://api.fieldlevelmedia.com/v1/Token |

**Request Parameters**

| Name | Placement | Required | Description | Valid Values |
| :--- |:--- | :--- | :--- | :--- |
| Content-Type | header | yes| Header for specifying the request type. Provided when sending request body content in a specific format for POST methods| application/x-www-form-urlencoded|

**Request Body**

 _**apiKey**_

    Guid provided by FLM to client for purposes of authentication, format XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX 

**Response Body**

The authenticated JWT token, 7 day expiration
    _**token**_

**Response Status**
| HTTP Status| Message | Description |
| :--- |:--- | :--- |
| 201 | Created| Token is created | 
| 403 | Forbidden | If the provided ApiKey is not authorized to access the Api | 
| 503 | Service Unavailable | Backend resources are not available.  Try your request again later. | 

**Samples JSON**
**Response Body**
HTTPS 201
```json
{
    "token": "eyJhbGciOiJBMjU2S1_jJWeb.JdgvV39aCgDih2pflH09WA.CvgaR0xk82RMWnCxhko-7VMbARSRrgpPjLRIkZSR2fNGZaArvN95arrmoxO1A6bt8pE3OwCnS0waQ-Y0hX21a25xQFA-eVxSNBGUaV78WRKyAufXtkqsLQYh97fKGVCv6I-x7ag.tBbRr799iBluL9aOzlfdLx3fVFU71fbfXMQGfEOwsQ0"
}
```

**Response Body (Error)**

### Sport

### League

### Story

### Story Type

### Game

