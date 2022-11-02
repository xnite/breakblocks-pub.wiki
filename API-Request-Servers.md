# Request Server List & Filter Results
## Request Parameters
**Example Request:** `https://api.breakblocks.com/api/v0.1/servers/find?limit=3&version=paper*&org=ovh&country=United*&sort=updated&motd=creatives`


| Parameter     | Description |
| ------------- | ------------- |
| asn | Filter results based on ASN number. |
| country | Filter results based on full country name. |
| country_code | Filter results based on country ISO code (ie- US, CA, MX) |
| limit | Limit the number of results returned by the API |
| maxPlayers | Filter results for servers with the maximum number of players online. |
| minPlayers | Filter results for servers with the minimum number of players online. |
| org | Filter results based on ASN Organization Name (* = wildcard) |
| region | Filter results based on continent ISO code (ie- NA, EU, AS) |
| version | Version filter (* = wildcard) |


## Example Results
```json
{
   "displayed":2,
   "total":2,
   "results":[
      {
         "sid":83431,
         "address":"135.148.29.205",
         "port":25565,
         "version":"Paper 1.18",
         "city":null,
         "country":"United States",
         "country_code":"US",
         "region":"NA",
         "players_online":0,
         "players_limit":10,
         "motd":"Hi! Please refrain from breaking bedrock and building end portals! Creative will be taken away",
         "public":1,
         "plugins":null,
         "player_names":null,
         "most_players":0,
         "last_ping":"2022-11-02T02:41:08.000Z",
         "asn_number":"16276",
         "asn_name":"OVH SAS",
         "motd_stripped":"Hi! Please refrain from breaking bedrock and building end portals! Creative will be taken away"
      },
      {
         "sid":80777,
         "address":"51.81.13.0",
         "port":25565,
         "version":"Paper 1.17.1",
         "city":null,
         "country":"United States",
         "country_code":"US",
         "region":"NA",
         "players_online":0,
         "players_limit":10,
         "motd":"Greg's Creative",
         "public":1,
         "plugins":null,
         "player_names":null,
         "most_players":0,
         "last_ping":"2022-11-02T02:40:02.000Z",
         "asn_number":"16276",
         "asn_name":"OVH SAS",
         "motd_stripped":"Greg's Creative"
      }
   ]
}
```