> [Wiki](Home) ▸ [[Legislative Actions]] ▸ **Floor Speech**

### Info
Floor speech data is taken from the [Sunlight Capitol Words API](http://sunlightlabs.github.io/Capitol-Words/), which pulls information from the Congressional Record.  

### Data
* Source api: [Sunlight Capitol Words API](http://sunlightlabs.github.io/Capitol-Words/)
* Endpoint documentation: http://sunlightlabs.github.io/Capitol-Words/#methods/text-search
* requires api key?: Yes, requires a [Sunlight API key](http://sunlightfoundation.com/api/)
* endpoint used in BFF scripts: http://capitolwords.org/api/1/text.json?bioguide_id=BIOGUIDE_ID&per_page=50&apikey=API_KEY

### Schema
``` json
{
"speaker_state":"CA",
"speaker_raw":"ms. pelosi",
"speaker_first":"Nancy",
"congress":110,
"title":"THANKS AND WELL WISHES TO ROB NABORS",
"origin_url":"http://origin.www.gpo.gov/fdsys/pkg/CREC-2008-12-10/html/CREC-2008-12-10-pt1-PgH10907-2.htm",
"number":185,
"id":"CREC-2008-12-10-pt1-PgH10907-2.chunk9",
"volume":154,
"chamber":"House",
"session":2,
"speaker_last":"Pelosi",
"pages":"H10907",
"speaker_party":"D",
"date":"2008-12-10",
"bills":null,
"bioguide_id":"P000197",
"order":9,
"speaking":[
"Thank you very much, Mr. Chairman. I want to join my colleagues and sing the praises of Rob Nabors.",
"We are blessed in the Congress with magnificent staff on both sides of the aisle who serve the American people very well, none more excellent than Rob Nabors.",
"It is with great congratulations that we send him off to the new administration to work for President-elect and then President Obama but not without some sadness in losing him here in the Congress.",
"Rob, thank you for your service to our country, for your excellence in your work, and for the friendship that you have provided to many of us and for the courage and fortitude you have exhibited in working under the great leadership of Chairman Obey. Thank you, Rob Nabors, again."
],
"capitolwords_url":"http://capitolwords.org/date/2008/12/10/H10907-2_thanks-and-well-wishes-to-rob-nabors/"
}
```