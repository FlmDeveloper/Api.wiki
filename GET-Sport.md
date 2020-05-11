Returns a collection of sport key data along with associated League information
When a sport id is omitted, the complete list of sports and leagues that are configured for the client are returned.

### Resource URL
`https://api.fieldlevelmedia.com/v1/sport/{id}`

<table>
 <tbody>
  <tr class="odd"><td>Response formats</td><td>JSON</td></tr>
  <tr class="even"><td>Requires authentication?</td><td>Yes</td></tr>
  <tr class="odd"><td>Rate limited?</td><td>Yes</td></tr>
  <tr class="even"><td>Requests / 3-min window rolling </td><td>15</td></tr>
 </tbody>
</table>

### Parameters

| Name | Placement | Required | Description | Valid Values |
| :--- |:--- | :--- | :--- | :--- |
| Authorization | header | yes | Bearer Token | authenticated JWT token |
| Content-Type | header | yes | Header for specifying the request type. Provided when sending request body content in a specific format for POST methods| application/x-www-form-urlencoded|

### Response Body

### Response Status
| HTTP Status| Message | Description |
| :--- |:--- | :--- |
| 200 | OK| Successful request|
| 401 | Unauthorized | Authorization header is missing |
| 401 | Unauthorized | Bearer Token is missing | 
| 401 | Unauthorized | Invalid Bearer Token |
| 401 | Unauthorized | Expired Bearer Token|
| 429 | Too many requests | Client is rate limited |
| 503 | Service Unavailable | Back end resources are not available.  Try your request again later. | 

### Example Request
```C#
var client = new RestClient("https://api.fieldlevelmedia.com/v1/Sport/1");
client.Timeout = -1;
var request = new RestRequest(Method.GET);
request.AddHeader("Content-Type", "application/x-www-form-urlencoded");
request.AddHeader("Authorization", "Bearer eyJhbGciOiJBMjU2S1ciLCJlbmMiOiJBMjU2Q0JDL.UhTNTEyIiwidHlwIjoiSldUIn0.QPoHYHhWJzI");
IRestResponse response = client.Execute(request);
Console.WriteLine(response.Content);
```
### Example Response

HTTPS 200 OK

```json
[
    {
        "sportId": "1",
        "name": "Baseball",
        "leagues": [
            {
                "leagueId": "1",
                "name": "Major League Baseball",
                "shortName": "MLB"
            },
            {
                "leagueId": "2",
                "name": "NCAA Baseball",
                "shortName": "NCAABBL"
            }
        ]
    }
]
```

### Field Definitions
### Sport
| Field | Definition |
| :--- |:--- |
| sportId | Uniquely identifies a sport in the FLM system |
| name | The name of the sport |
| leagues| The leagues associated with this sport |

### League
| Field | Definition |
| :--- |:--- |
| leagueId | Uniquely identifies a league in the FLM system |
| name | The name of the league |
| shortName | The league abbreviation |

### Remarks

Each League is assigned to a sport id which identifies the Sport it belongs to.  The client should download these once and store them as a key index for the Sport resource