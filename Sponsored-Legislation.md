> [Wiki](Home) ▸ [[Legislative Actions]] ▸ **Sponsored Legislation**

### Info
Sponsored legislation data is taken from the [Govtrack API](http://www.govtrack.us/developers/api), which pulls data from [THOMAS](http://thomas.loc.gov/home/thomas.php).  

### Data
* Source api: [Govtrack API](http://www.govtrack.us/developers/api)
* Endpoint documentation: http://www.govtrack.us/developers/api#endpoint_bill
* requires api key?: No
* endpoint used in BFF scripts: http://www.govtrackus/api/v2/bill?sponsor=%GOVTRACK_ID&limit=1000

### Schema
``` json
{
"crp_description":"",
"noun":"resolution",
"sliplawpubpriv":null,
"number":34,
"docs_house_gov_postdate":null,
"id":3513,
"thomas_link":"http://thomas.loc.gov/cgi-bin/bdquery/z?d111:hres34:",
"fit":"2",
"title":"H.Res. 34 (111th): Recognizing Israel’s right to defend itself against attacks from Gaza, reaffirming the United States’ strong support for Israel, and supporting the Israeli-Palestinian peace process.",
"pap_subtopic_4":"710",
"pap_subtopic_2":"704",
"pap_subtopic_3":"705",
"senate_floor_schedule_postdate":null,
"pa_subtopic_code":"707",
"note":"",
"current_status_description":"This simple resolution was agreed to on January 9, 2009. That is the end of the legislative process for a simple resolution.",
"current_status_label":"Agreed To (Simple Resolution)",
"is_alive":false,
"title_without_number":"Recognizing Israel’s right to defend itself against attacks from Gaza, reaffirming the United States’ strong support for Israel, and supporting the Israeli-Palestinian peace process.",
"notes_chad":"",
"congress":111,
"major_topic":"7",
"bill_type":"house_resolution",
"crp_catname":"Recycling of metal, paper, plastics, etc.",
"is_current":false,
"display_number":"H.Res. 34",
"crp_catcode":"M2400",
"bill_type_label":"H.Res.",
"pap_major_topic":"7",
"minor_topic":"700",
"pap_subtopic_code":"700",
"bill_resolution_type":"resolution",
"current_status_date":"2009-01-09",
"current_status":"passed_simpleres",
"introduced_date":"2009-01-08",
"sliplawnum":null,
"link":"http://www.govtrack.us/congress/bills/111/hres34"
}
```