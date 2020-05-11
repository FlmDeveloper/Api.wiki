Returns a collection of games along with associated key data for League and Team

### Resource URL
`https://api.fieldlevelmedia.com/v1/game/{leagueId}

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
var client = new RestClient("https://api.fieldlevelmedia.com/v1/game/1");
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
        "gameId": "34950",
        "leagueId": "1",
        "homeTeamId": "70",
        "awayTeamId": "94",
        "startDate": "2020-05-03T13:05:00-04:00",
        "venue": "Fenway Park",
        "status": "scheduled",
        "city": "Boston",
        "state": "Massachusetts",
        "country": "USA"
    },
    {
        "gameId": "34303",
        "leagueId": "1",
        "homeTeamId": "95",
        "awayTeamId": "85",
        "startDate": "2020-05-03T13:07:00-04:00",
        "venue": "Rogers Centre",
        "status": "scheduled",
        "city": "Toronto",
        "state": "Ontario",
        "country": "CAN"
    }
]
```

### Field Definitions
### Game
| Field | Definition |
| :--- |:--- |
| gameId | Uniquely identifies a game in the FLM system |
| leagueId | Uniquely identifies a leaguein the FLM system |
| homeTeamId | Uniquely identifies a team (home)  in the FLM system |
| awayTeamId | Uniquely identifies a team (away) in the FLM system |
| startDate | The date and time the game starts |
| venue | The location of the game |
| status | The current status of the game |
| city| The city the game takes place in |
| state | The state, if applicable, the game takes place in |
| country | The country the game takes place in |

### Remarks
* The client should download this once a day as games can be canceled or postponed.
* The request must include a sport
* The list of games that are returned are from the current date minus 8 days and through the end of the current season
