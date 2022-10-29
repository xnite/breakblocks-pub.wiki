# Request Server List & Filter Results
## Request Parameters
**Example Request:** `https://api.breakblocks.com/api/v0.1/servers/find?limit=3&sort=users&version=1.7.10&country_code=us`


| Parameter     | Description |
| ------------- | ------------- |
| country | Filter results based on full country name. |
| country_code | Filter results based on country ISO code (ie- US, CA, MX) |
| limit | Limit the number of results returned by the API |
| maxPlayers | Filter results for servers with the maximum number of players online. |
| minPlayers | Filter results for servers with the minimum number of players online. |
| region | Filter results based on continent ISO code (ie- NA, EU, AS) |
| version | Version filter (* = wildcard) |


## Example Results
```json
{
   "displayed":3,
   "total":77,
   "results":[
      {
         "sid":26648,
         "address":"51.81.8.1",
         "port":25566,
         "version":"1.7.10",
         "city":null,
         "country":"United States",
         "country_code":"US",
         "region":"NA",
         "players_online":2,
         "players_limit":100,
         "motd":null,
         "public":1
      },
      {
         "sid":44344,
         "address":"173.237.76.228",
         "port":25565,
         "version":"1.7.10",
         "city":null,
         "country":"United States",
         "country_code":"US",
         "region":"NA",
         "players_online":1,
         "players_limit":20,
         "motd":null,
         "public":1
      },
      {
         "sid":30464,
         "address":"135.148.70.209",
         "port":25565,
         "version":"1.7.10",
         "city":null,
         "country":"United States",
         "country_code":"US",
         "region":"NA",
         "players_online":0,
         "players_limit":1337,
         "motd":null,
         "public":1
      }
   ]
}
```