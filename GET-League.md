Returns a collection of league key data along with associated Team information.

When a league id is omitted, the complete list of leagues and teams that are configured for the client are returned.

### Resource URL
`https://api.fieldlevelmedia.com/v1/league/{id}`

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
var client = new RestClient("https://api.fieldlevelmedia.com/v1/League/1");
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
        "leagueId": "1",
        "name": "Major League Baseball",
        "shortName": "MLB",
        "teams": [
            {
                "teamId": "1324",
                "name": "National  League",
                "shortName": "NL"
            },
            {
                "teamId": "1323",
                "name": "American  League",
                "shortName": "AL"
            },
            {
                "teamId": "96",
                "name": "Washington Nationals",
                "shortName": "WAS"
            },
            {
                "teamId": "95",
                "name": "Toronto Blue Jays",
                "shortName": "TOR"
            },
            {
                "teamId": "94",
                "name": "Texas Rangers",
                "shortName": "TEX"
            },
            {
                "teamId": "93",
                "name": "Tampa Bay Rays",
                "shortName": "TB"
            },
            {
                "teamId": "92",
                "name": "St. Louis Cardinals",
                "shortName": "STL"
            },
            {
                "teamId": "91",
                "name": "Seattle Mariners",
                "shortName": "SEA"
            },
            {
                "teamId": "90",
                "name": "San Francisco Giants",
                "shortName": "SF"
            },
            {
                "teamId": "89",
                "name": "San Diego Padres",
                "shortName": "SD"
            },
            {
                "teamId": "88",
                "name": "Pittsburgh Pirates",
                "shortName": "PIT"
            },
            {
                "teamId": "87",
                "name": "Philadelphia Phillies",
                "shortName": "PHI"
            },
            {
                "teamId": "86",
                "name": "Oakland Athletics",
                "shortName": "OAK"
            },
            {
                "teamId": "85",
                "name": "New York Yankees",
                "shortName": "NYY"
            },
            {
                "teamId": "84",
                "name": "New York Mets",
                "shortName": "NYM"
            },
            {
                "teamId": "83",
                "name": "Minnesota Twins",
                "shortName": "MIN"
            },
            {
                "teamId": "82",
                "name": "Milwaukee Brewers",
                "shortName": "MIL"
            },
            {
                "teamId": "81",
                "name": "Miami Marlins",
                "shortName": "MIA"
            },
            {
                "teamId": "80",
                "name": "Los Angeles Dodgers",
                "shortName": "LAD"
            },
            {
                "teamId": "79",
                "name": "Los Angeles Angels",
                "shortName": "LAA"
            },
            {
                "teamId": "78",
                "name": "Kansas City Royals",
                "shortName": "KC"
            },
            {
                "teamId": "77",
                "name": "Houston Astros",
                "shortName": "HOU"
            },
            {
                "teamId": "76",
                "name": "Detroit Tigers",
                "shortName": "DET"
            },
            {
                "teamId": "75",
                "name": "Colorado Rockies",
                "shortName": "COL"
            },
            {
                "teamId": "74",
                "name": "Cleveland Indians",
                "shortName": "CLE"
            },
            {
                "teamId": "73",
                "name": "Cincinnati Reds",
                "shortName": "CIN"
            },
            {
                "teamId": "72",
                "name": "Chicago White Sox",
                "shortName": "CHW"
            },
            {
                "teamId": "71",
                "name": "Chicago Cubs",
                "shortName": "CHC"
            },
            {
                "teamId": "70",
                "name": "Boston Red Sox",
                "shortName": "BOS"
            },
            {
                "teamId": "69",
                "name": "Baltimore Orioles",
                "shortName": "BAL"
            },
            {
                "teamId": "68",
                "name": "Atlanta Braves",
                "shortName": "ATL"
            },
            {
                "teamId": "67",
                "name": "Arizona Diamondbacks",
                "shortName": "ARI"
            }
        ]
    }
]
```
### Field Definitions
### League
| Field | Definition |
| :--- |:--- |
| leagueId | Uniquely identifies a league in the FLM system |
| name | The name of the league |
| shortName | The league abbreviation |
| teams| The teams associated with this league |

### Team
| Field | Definition |
| :--- |:--- |
| teamId| Uniquely identifies a team in the FLM system |
| name | The name of the team|
| shortName | The team abbreviation |


### Remarks

Each story is assigned a league id which identifies the league it belongs to.  In addition, some stories will contain references to teams within that league.

The client should download these once a day or when an unknown key is encountered and store them as a key index for the Story resource.