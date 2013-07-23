> [Wiki](Home) ▸ [[Legislative Actions]] ▸ **Cosponsored Legislation**

### Info
Cosponsored legislation data comes from the [Sunlight Congress API](http://sunlightlabs.github.io/congress/index.html).  The Sunlight data is collected by scrapers hosted at [UnitedStates Github repo](https://github.com/unitedstates/congress), which pulls all of the data from THOMAS.


### Data
* Source api : [Sunlight Congress API](http://sunlightlabs.github.io/congress/index.html)
* Endpoint documentation: http://sunlightlabs.github.io/congress/bills.html
* requires api key?: Yes, requires a [Sunlight API key](http://sunlightfoundation.com/api/)
* endpoint used in BFF scripts: http://congress.api.sunlightfoundation.com/bills?cosponsor_ids__all=BIOGUIDE_ID&per_page=50&apikey=API_KEY'

### Schema

```json
{
"introduced_on":"2009-01-21",
"crp_description":"",
"last_version":{
"issued_on":"2009-01-21",
"version_name":"Introduced in House",
"version_code":"ih",
"urls":{
"xml":"http://www.gpo.gov/fdsys/pkg/BILLS-111hres75ih/xml/BILLS-111hres75ih.xml",
"pdf":"http://www.gpo.gov/fdsys/pkg/BILLS-111hres75ih/pdf/BILLS-111hres75ih.pdf",
"html":"http://www.gpo.gov/fdsys/pkg/BILLS-111hres75ih/html/BILLS-111hres75ih.htm"
},
"bill_version_id":"hres75-111-ih"
},
"number":75,
"last_vote_at":null,
"enacted_as":null,
"pa_subtopic_code":"",
"cosponsors_count":53,
"crp_catcode":"",
"fit":"",
"pap_subtopic_4":"",
"pap_subtopic_2":"",
"pap_subtopic_3":"",
"note":"",
"last_version_on":"2009-01-21",
"notes_chad":"",
"committee_ids":[
"HSPW"
],
"congress":111,
"major_topic":"",
"bill_type":"hres",
"crp_catname":"",
"withdrawn_cosponsors_count":0,
"sponsor_id":"M001166",
"last_action_at":"2009-01-22",
"pap_major_topic":"",
"minor_topic":"",
"pap_subtopic_code":"",
"related_bill_ids":[
"hres84-111",
"hres84-111",
"sres17-111",
"sres17-111"
],
"popular_title":null,
"short_title":null,
"chamber":"house",
"official_title":"Honoring Chesley B. \"Sully\" Sullenberger III and the crew of US Airways Flight 1549 for their heroism, calm under pressure, and dedication to the safety of passengers on board.",
"urls":{
"opencongress":"http://www.opencongress.org/bill/111-hr75/show",
"govtrack":"http://www.govtrack.us/congress/bills/111/hres75",
"congress":"http://beta.congress.gov/bill/111th/house-resolution/75"
},
"bill_id":"hres75-111",
"history":{
"active":false,
"vetoed":false,
"enacted":false,
"awaiting_signature":false
}
}
```