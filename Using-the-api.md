To query our database for listings you need to make a get request to https://findyourhome.se:2933/api (currently http://findyourhome.se:2932/api). The following get variables can be passed:
+ `apikey`: A valid api key must be passed for the server to return any listings.
+ `seqfilter`: A string filtering listings by `sequence number` in format `<relationship>:<sequence number>`. Example: "seqfilter=gt:12".
+ `datefilter`: A string filtering listings by `published date` number in format `<relationship>:<published date>`. Example: "datefilter=lte:2017-05-10".
+ `count`: Must be used with either `datefiler` or `seqfilter`. Limits the numbers of listings returned. Example: `count=5`


| Relationships |                                   |
| ------------- |-----------------------------------|
| `gt`          | Greater (/newer) than             |
| `gte`         | Greater (/newer) than or equal to |
| `lt`          | Less (/older) than                |
| `lte`         | Less (/older) than or equal to    |
