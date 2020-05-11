Returns a collection of story type key data.

When a storytype id is omitted, the complete list of story types configured for the client are returned. 

### Resource URL
`https://api.fieldlevelmedia.com/v1/storytype/{id}`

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
var client = new RestClient("https://api.fieldlevelmedia.com/v1/StoryType");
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
        "storyTypeId": "410",
        "name": "Analysis"
    },
    {
        "storyTypeId": "423",
        "name": "Betting"
    },
    {
        "storyTypeId": "411",
        "name": "Blog"
    },
    {
        "storyTypeId": "412",
        "name": "Column"
    },
    {
        "storyTypeId": "413",
        "name": "Draft"
    },
    {
        "storyTypeId": "414",
        "name": "First Lede"
    },
    {
        "storyTypeId": "421",
        "name": "More Sports"
    },
    {
        "storyTypeId": "415",
        "name": "News"
    },
    {
        "storyTypeId": "416",
        "name": "Notebook"
    },
    {
        "storyTypeId": "422",
        "name": "Other"
    },
    {
        "storyTypeId": "417",
        "name": "Preview"
    },
    {
        "storyTypeId": "418",
        "name": "Recap"
    },
    {
        "storyTypeId": "778",
        "name": "Recruiting"
    },
    {
        "storyTypeId": "419",
        "name": "Roundup"
    },
    {
        "storyTypeId": "420",
        "name": "Write-thru"
    }
]
```

### Field Definitions
### Story Type
| Field | Definition |
| :--- |:--- |
| storyTypeId | Uniquely identifies a story type in the FLM system |
| name | The name of the story type|

### Remarks

Each story is assigned a type which identifies the group it belongs to.  The client should download these once and store them as a key index for the Story resource