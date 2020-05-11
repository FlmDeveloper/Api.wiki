Returns a collection of stories along with associated key data for League, Team, Game, and StoryType resources

### Resource URL
`https://api.fieldlevelmedia.com/v1/story/{id}`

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
var client = new RestClient("https://api.fieldlevelmedia.com/v1/story/1");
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
        "storyId": 65906,
        "league": {
            "leagueId": "1",
            "name": "Major League Baseball",
            "shortName": "MLB"
        },
        "storyTypeId": 418,
        "storyType": "Recap",
        "importance": "News",
        "contextKeywords": "MLB The Show, Players Tournament, Soto",
        "byline": "Field Level Media",
        "storyText": "Washington Nationals outfielder Juan Soto won all three of his MLB The Show Players Tournament games Wednesday to climb back into contention for a playoff berth.\r\n\r\nSoto (9-9) defeated Cincinnati Reds left-hander Amir Garrett 6-4, blanked Miami Marlins right-hander Ryne Stanek 2-0 and edged Pittsburgh Pirates shortstop Cole Tucker 2-1. The results moved Soto from 21st place to a tie for 14th, with the top eight qualifying for the playoffs.\r\n\r\nNew York Mets utility man Jeff McNeil went 3-1 on Wednesday to improve to 14-4, tied for second place with Tampa Bay Rays left-hander Blake Snell (13-3). McNeil and Snell are both two games behind Texas Rangers slugger Joey Gallo (17-3).\r\n\r\nMilwaukee Brewers left-hander Josh Hader, Baltimore Orioles outfielder Dwight Smith Jr. and San Diego Padres shortstop Fernando Tatis Jr. each went 2-1 on Wednesday. Garrett and Kansas City Royals outfielder Brett Phillips both went 2-2, and Los Angeles Angels right-hander Ty Buttrey split his two games.\r\n\r\nTucker and Cleveland Indians first baseman Carlos Santana produced 1-2 records. Stanek, Houston Astros right-hander Lance McCullers Jr. and Philadelphia Phillies first baseman Rhys Hoskins each went 1-3.\r\n\r\nThe online tournament utilizing the \"MLB The Show 20\" game features one player from each of the 30 major league teams. The charity event is helping fill some time for players and fans with the baseball season shut down indefinitely due to the coronavirus pandemic.\r\n\r\nAll players will square off once in a 29-game round robin over three weeks. Each regular-season game lasts three innings, and there are extra innings when needed.\r\n\r\nThe eight-player postseason will culminate in a May 2 World Series. The playoffs will utilize a best-of-three format until the World Series, which will be best-of-five.\r\n\r\nSony Interactive Entertainment and Major League Baseball, in cooperation with the players association, will donate $5,000 on behalf of each player to a Boys and Girls Club in his community. A total of $175,000 will be donated, including the World Series prize of $25,000.\r\n\r\nMLB The Show Players League standings, through Wednesday:\r\n1. Texas Rangers' Joey Gallo, 17-3\r\nT2. Tampa Bay Rays' Blake Snell, 13-3\r\nT2. New York Mets' Jeff McNeil, 14-4\r\n4. Los Angeles Dodgers' Gavin Lux, 14-5\r\n5. Chicago White Sox's Lucas Giolito, 13-5\r\n6. San Diego Padres' Fernando Tatis Jr., 13-6\r\nT7. Toronto Blue Jays' Bo Bichette, 9-3\r\nT7. Baltimore Orioles' Dwight Smith Jr., 14-8\r\n9. Minnesota Twins' Trevor May, 11-6\r\nT10. Cincinnati Reds' Amir Garrett, 12-8\r\nT10. New York Yankees' Tommy Kahnle, 11-7\r\n12. Oakland Athletics' Jesus Luzardo, 9-6\r\n13. Milwaukee Brewers' Josh Hader, 10-9\r\nT14. Atlanta Braves' Luke Jackson, 10-10\r\nT14. Washington Nationals' Juan Soto, 9-9\r\nT14. Arizona Diamondbacks' Jon Duplantier, 8-8\r\nT14. St. Louis Cardinals' Matt Carpenter, 8-8\r\nT14. Chicago Cubs' Ian Happ, 8-8\r\n19. Kansas City Royals' Brett Phillips, 9-11\r\nT20. Philadelphia Phillies' Rhys Hoskins, 10-13\r\nT20. San Francisco Giants' Hunter Pence, 8-11\r\nT20. Houston Astros' Lance McCullers Jr., 8-11\r\n23. Detroit Tigers' Niko Goodrum, 6-13\r\nT24. Seattle Mariners' Carl Edwards Jr., 3-11\r\nT24. Miami Marlins' Ryne Stanek, 6-14\r\nT24. Colorado Rockies' David Dahl, 5-13\r\n27. Los Angeles Angels' Ty Buttrey, 4-14\r\nT28. Pittsburgh Pirates' Cole Tucker, 4-15\r\nT28. Cleveland Indians' Carlos Santana, 3-14\r\n30. Boston Red Sox's Eduardo Rodriguez, 2-15\r\n\r\n--Field Level Media",
        "lastExportedDate": "2020-04-23T04:49:43.543",
        "dateline": "",
        "slug": "BASEBALL-MLB-MLB-THE-SHOW",
        "headline": "Soto sweeps three games in MLB The Show",
        "editorNote": "",
        "isTopStory": false,
        "hashTags": ""
    },
    {
        "storyId": 65920,
        "league": {
            "leagueId": "1",
            "name": "Major League Baseball",
            "shortName": "MLB"
        },
        "storyTypeId": 415,
        "storyType": "News",
        "importance": "News",
        "contextKeywords": "Vin Scully, Dodgers, hospital",
        "byline": "Field Level Media",
        "storyText": "Legendary baseball broadcaster Vin Scully was hospitalized after falling at his home and is \"resting comfortably,\" the Los Angeles Dodgers said Thursday.\r\n\r\n\"I won't be doing anymore headfirst sliding, I never liked it,\" Scully said in a team statement posted on Twitter.\r\n\r\nScully, 92, began announcing Dodgers games in Brooklyn 70 years ago this week -- April 18, 1950 -- with Red Barber as his partner. Scully retired in 2016.\r\n\r\nHe was honored by the National Baseball Hall of Fame and Museum in 1982 with the Ford C. Frick Award and received the Presidential Medal of Freedom in 2016. \r\n\r\n--Field Level Media",
        "lastExportedDate": "2020-04-23T17:46:41.653",
        "dateline": "",
        "slug": "BASEBALL-MLB-LAD-SCULLY",
        "headline": "Broadcaster Scully 'resting comfortably' after fall",
        "homeTeam": {
            "teamId": "80",
            "name": "Los Angeles",
            "nickName": "Dodgers",
            "shortName": "LAD"
        },
        "editorNote": "adds team tag",
        "isTopStory": false,
        "hashTags": ""
    
]
```
### Field Definitions
| Field | Definition |
| :--- |:--- |
| storyId | Uniquely identifies a story in the FLM system |
| league | The league associated with this story |
| storyType | Indicates the broad type of the story |
| importance | Indicate the importance of the news story | 
| contextKeywords | Brief list of teams, people and subject matter key to the story |
| byline | Name and affiliation of the story's writer |
| storyText| Content of the story | 
| lastExportedDate | The last time this story was published by FLM |
| dateline | Location where the story was written |
| slug | Identifying words added to Sport, League and Team(s) to give clients a quick glance at the story's subject |
| headline | Brief synopsis of the story |
| homeTeam | When story is about a sports event (Previews, Recaps), home team will contain the associated home team |
| awayTeam | When story is about a sports event (Previews, Recaps), hway team will contain the associated awayteam |
| editorNote | Non-publishable explanation to clients about story content (usually detailing updates) |
| isTopStory | The use of this indicator means the story ranks among the day's major news items | 
| hashTags | Hashtags associated with the story |                                       

### Remarks

The client should download this once every couple of minutes as stories are continually being produced.