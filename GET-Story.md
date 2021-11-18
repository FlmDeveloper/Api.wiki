Returns a collection of stories along with associated key data for League, Team, Game, and StoryType resources

### Resource URL
| Url| Description |
| :--- | :--- |
| `https://api.fieldlevelmedia.com/v1/story/{leageId}` | Gets all stories by league id |
| `https://api.fieldlevelmedia.com/v1/story/{leageId}?cutOffDate=2021-11-12 17:36:35.890Z` | Gets all stories by league id, filters result by the provided UTC date (stories must be newer than the date provided in order to be included) |
| `https://api.fieldlevelmedia.com/v1/story?storyTypeIds={csv of ids}` | Gets all stories, across all leagues with the specific story type ids|
| `https://api.fieldlevelmedia.com/v1/story?cutOffDate=2021-11-12 17:36:35.890Z&storyTypeIds={csv of ids}` | Gets all stories, across all leagues with the specific story type ids, filters result by the provided UTC date (stories must be newer than the date provided in order to be included)|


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
| 400 | Bad Request| One or more story type ids are invalid |
| 400 | Bad Request| Client is not configured for one or more story types |
| 401 | Unauthorized | Authorization header is missing |
| 401 | Unauthorized | Bearer Token is missing | 
| 401 | Unauthorized | Invalid Bearer Token |
| 401 | Unauthorized | Expired Bearer Token|
| 429 | Too many requests | Client is rate limited |
| 503 | Service Unavailable | Back end resources are not available.  Try your request again later. | 


### Example Requests
```C#
var client = new RestClient("https://api.fieldlevelmedia.com/v1/story/1");
client.Timeout = -1;
var request = new RestRequest(Method.GET);
request.AddHeader("Content-Type", "application/x-www-form-urlencoded");
request.AddHeader("Authorization", "Bearer eyJhbGciOiJBMjU2S1ciLCJlbmMiOiJBMjU2Q0JDL.UhTNTEyIiwidHlwIjoiSldUIn0.QPoHYHhWJzI");
IRestResponse response = client.Execute(request);
Console.WriteLine(response.Content);
```
```C#
var client = new RestClient("https://api.fieldlevelmedia.com/v1/Story/?storyTypeIds=417,418");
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
    "storyId": 18536,
    "league": {
      "leagueId": "1",
      "name": "Major League Baseball",
      "shortName": "MLB"
    },
    "storyTypeId": 418,
    "storyType": "Recap",
    "importance": "News",
    "contextKeywords": "Braves, Cardinals",
    "byline": "Field Level Media",
    "storyText": "First baseman Freddie Freeman had three hits, one of them his 23rd homer, to help the Atlanta Braves snap a four-game losing streak and beat the St. Louis Cardinals 7-3 at SunTrust Park.\r\n\r\nThe win trimmed Atlanta's magic number for clinching the National League East to six. The loss ended a three-game winning streak for the Cardinals.\r\n\r\nFreeman broke open the scoreless tie with a two-run homer to left-center in the fourth inning. He added an RBI single in Atlanta's three-run fifth inning.\r\n\r\nFreeman was 3-for-3 with a walk, scored a run and drove in three. Freeman has hit safely in four straight and is 9-for-17 with two homers during that span.\r\n\r\nThe winning pitcher was rookie Touki Toussaint (2-1), who was making his fourth career start. The right-hander worked 5 2/3 innings and allowed two runs on five hits and three walks. Toussaint struck out a career-high eight.  \r\n\r\nAtlanta made it exciting when closer A.J. Minter loaded the bases with one out in the ninth. He got out of the mess by striking out Jose Martinez and retiring Paul DeJong on a foul infield popup to end the game.\r\n\r\nThe performance was quite a turnaround for Toussaint, who was tagged for three runs in one inning of relief in his last appearance on Sept. 15. In his four starts, Toussaint has a 3.27 ERA and is under consideration to be included on the postseason roster.\r\n\r\nThe losing pitcher was Jack Flaherty (8-8). The rookie pitched 4 2/3 innings and allowed five runs on five hits and two walks. He struck out six.\r\n\r\nFlaherty lost his second straight decision and hasn't won since Aug. 28 against the Pirates. The five runs was the most he'd allowed since giving up six to Miami on May 6.\r\n\r\nSt. Louis cut Atlanta's lead to 2-1 in the fifth when Harrison Bader hit a solo homer, his 12th.\r\n\r\nThe Braves (84-68) then scored three times in the fifth. One run came home on a wild pitch, Freeman drove in the second and Ender Inciarte stole home.\r\n\r\nSt. Louis (84-69) scored a run in the sixth on Yadier Molina's single, but Atlanta got it back in the seventh when Inciarte scored on throwing error by second baseman Kolten Wong.\r\n\r\nThe Cardinals made it 6-3 in the eighth inning when Jedd Gyorko drove home a run with a sacrifice fly, but the Braves answered with a solo homer from Tyler Flowers, his eighth.\r\n\r\n--Field Level Media",
    "lastExportedDate": "2020-07-22T19:45:51.483",
    "dateline": "",
    "slug": "BASEBALL-MLB-STL-ATL",
    "headline": "Freeman's 3 hits, 3 RBIs drive Braves over Cardinals, 7-3",
    "homeTeam": {
      "teamId": "68",
      "name": "Atlanta",
      "nickName": "Braves",
      "shortName": "ATL"
    },
    "awayTeam": {
      "teamId": "92",
      "name": "St. Louis",
      "nickName": "Cardinals",
      "shortName": "STL"
    },
    "game": {
      "gameId": "8467",
      "homeTeamId": "68",
      "awayTeamId": "92",
      "startDate": "2018-09-19T12:10:00-04:00",
      "competitionType": "Regular Season",
      "status": "scheduled"
    },
    "editorNote": "",
    "images": [
      {
        "id": 12004,
        "headline": "MLB: St. Louis Cardinals at Atlanta Braves",
        "caption": "Sep 19, 2018; Atlanta, GA, USA; Atlanta Braves shortstop Dansby Swanson (7) throws to first base on a double play attempt as St. Louis Cardinals center fielder Harrison Bader (48) is forced out at second base in the third inning at SunTrust Park. ",
        "credit": "Jason Getz-USA TODAY Sports",
        "previewUrl": "https://www.gannett-cdn.com/usatsimg/image/thumb/1100-733nw/11279613.jpg",
        "thumbUrl": "https://www.gannett-cdn.com/usatsimg/image/thumb/180-180/11279613.jpg",
        "fullUrl": "http://www.usatodaysportsimages.com/api/download/?imageID=11279613"
      }
    ],
    "isTopStory": false,
    "hashTags": ""
  },
  {
    "storyId": 18537,
    "league": {
      "leagueId": "1",
      "name": "Major League Baseball",
      "shortName": "MLB"
    },
    "storyTypeId": 418,
    "storyType": "Recap",
    "importance": "News",
    "contextKeywords": "Tigers, Twins",
    "byline": "Field Level Media",
    "storyText": "Willians Astudillo had three RBIs, Stephen Gonsalves pitched six strong relief innings and the visiting Minnesota Twins completed a three-game sweep with an 8-2 victory over the Detroit Tigers Wednesday afternoon.\r\n\r\nGonsalves (1-2) allowed one hit, one walk and struck out four to earn his first career major-league win.\r\n\r\nRobbie Grossman and Ehire Adrianza each had three hits and Tyler Austin added two hits and two RBIs for the Twins, who have won four in a row.\r\n\r\nThe Twins (71-81) have a 10-6 lead in the season series with the Tigers (61-91).\r\n\r\nGabriel Moya opened for the Twins, hitting a batter and allowing a single in the first inning before a double play ended the frame. He was replaced by Gonsalves in the second.\r\n\r\nDetroit's Spencer Turnbull (0-1) allowed six runs, six hits and one walk in four innings in his first career major-league start and second appearance.\r\n\r\nThe Twins scored four runs in the second.  Grossman led off with a single, Max Kepler walked, and Austin and Adrianza hit RBI singles. After a balk, groundouts by Astudillo and Gregorio Petit scored two more runs.\r\n\r\nMinnesota increased the lead to 6-0 in the fourth. Austin singled with one out and scored on a throwing error charged to right fielder Mikie Mahtook on Adrianza's double. Astudillo hit an RBI double.\r\n\r\nBuck Farmer replaced Turnbull and pitched around a fifth-inning infield single.\r\n\r\nDetroit's Matt Hall pitched a perfect sixth and overcame a two-out walk in the top of the seventh before allowing two runs in the eighth. Grossman had an infield single, took second on a groundout, moved to third on a wild pitch and scored on Austin's sacrifice fly. Adrianza doubled and scored on Astudillo's single.\r\n\r\nGonsalves, who walked JaCoby Jones with two out in the third, retired eight straight batters before Jones singled with one out in the bottom of the sixth. The inning ended with a double play.\r\n\r\nAddison Reed replaced Gonsalves and pitched a perfect eighth.\r\n\r\nDetroit's Blaine Hardy, who got the final out of the top of the eighth, pitched around a ninth-inning leadoff double.\r\n\r\nMinnesota's Alan Busenitz allowed a single, a walk, and then an RBI double to Nicholas Castellanos and a sacrifice fly to Mahtook in the bottom of the ninth inning.\r\n\r\n--Field Level Media",
    "lastExportedDate": "2020-07-22T19:45:51.483",
    "dateline": "",
    "slug": "BASEBALL-MLB-MIN-DET",
    "headline": "Twins sweep Tigers with 8-2 win",
    "homeTeam": {
      "teamId": "76",
      "name": "Detroit",
      "nickName": "Tigers",
      "shortName": "DET"
    },
    "awayTeam": {
      "teamId": "83",
      "name": "Minnesota",
      "nickName": "Twins",
      "shortName": "MIN"
    },
    "game": {
      "gameId": "6498",
      "homeTeamId": "76",
      "awayTeamId": "83",
      "startDate": "2018-09-19T13:10:00-04:00",
      "competitionType": "Regular Season",
      "status": "scheduled"
    },
    "editorNote": "",
    "images": [
      {
        "id": 12006,
        "headline": "MLB: Minnesota Twins at Detroit Tigers",
        "caption": "Sep 19, 2018; Detroit, MI, USA; Minnesota Twins right fielder Max Kepler (26) receives congratulations from second baseman Gregorio Petit (40) after scoring in the second inning against the Detroit Tigers at Comerica Park. ",
        "credit": "Rick Osentoski-USA TODAY Sports",
        "previewUrl": "https://www.gannett-cdn.com/usatsimg/image/thumb/1100-733nw/11280164.jpg",
        "thumbUrl": "https://www.gannett-cdn.com/usatsimg/image/thumb/180-180/11280164.jpg",
        "fullUrl": "http://www.usatodaysportsimages.com/api/download/?imageID=11280164"
      }
    ],
    "isTopStory": false,
    "hashTags": ""
  }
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
| awayTeam | When story is about a sports event (Previews, Recaps), Away team will contain the associated away team |
| game| Information about the game associated with the story |
| editorNote | Non-publishable explanation to clients about story content (usually detailing updates) |
| images[] | Collection of images associated with the story |
| isTopStory | The use of this indicator means the story ranks among the day's major news items | 
| hashTags | Hashtags associated with the story |                                       

### Remarks

* The client should download this once every couple of minutes as stories are continually being produced.
* The following fields are configurable for each individual client so you may or may not receive them:
    **images[]**,
    **game**

If you don't receive, and would like to please reach out to us.
 