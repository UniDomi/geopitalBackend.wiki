# Geocoder
We use the geocoder service from google with an API key. 
Limitaions: 2500 request ervery day and 5 requests per second
Uses SSL
# Routes
## API
We have two routes for the API
* api/hospitals - returns a json with all hospitals, their locations and all attribute of the latest year
* api/attributeTypes - returns a json with two arrays: one with all numeric attribute types and the other with all string attribute types
## API JSONs
###api/hospitals
```
[{
id: "1"
name: "Inselspital"
streetAndNumber: "Freiburgstrasse 8"
zipCodeAndCity: "3001 Bern"
latitude: "47.454653"
longitude: "8.280527"
hospital_locations: {
	name: "Tiefenauspital"
	kanton: "BE"
	streetAndNumber: "Tiefenaustrasse 112"
	zipCodeAndCity: "3004 Bern"
	latitude: "47.34527"
	longitude: "8.328167"
	la: "amb" }
hospital_attributes: {
	code: "KT"
	year: "2016"
	value: "BE"}
}]
```
### api/attributeTypes
```
[{
attribute_types_string: {
	code: "KT"
	category: "string"
	nameDE: "Kanton"
	nameFR: "Canton"
	nameIT: "Cantone"}
attribute_types_number: {
	code: "Ops"
	category: "number"
	nameDE: "Anzahl Operationssäle"
	nameFR: "Nombre de salles d’opération"
	nameIT: "Sale operatorie"}
}]
```
## Uploads
* uploads/index - 
* uploads/new -
* uploads/create -
* uploads/destroy -
## Parse
* parsers/index - 
* parsers/details?upload_id= - Shows all sheets of a excel file as links to upload it to the database
* parsers/parse?upload_id=&sheet= - Uploads the sheet into database
## AttributeTypes
* attribute_types/index -
* attribute_types/new -
* attribute_types/parse -
# Models
## Hospital
* name - string
* streetAndNumber - string
* zipCodeAndCity - string
* latitide - float
* longitude - float
* created_at - datetime
* updated_at - datetime
## HospitalLocation
* name - string
* kanton - string
* streetAndNumber - string
* zipCodeAndCity - string
* latitude - float
* longitude - float
* la - string: Leistungsangebot
* hospital_id - integer: to connect with the hospital
* created_at - datetime
* updated_at - datetime
## HospitalAttribute
* code - string
* year - integer
* value - string
* hospital_id - integer: to connect with hospital
* created_at - datetime
* updated_at - datetime
## AttributeType
* code - string
* category - string: if numeric or string, has to be "string" or "number"
* nameDE - string
* nameFR - string
* nameIT - string
* created_at - datetime
* updated_at - datetime
## Upload
* name - string
* attachment - string: 
* created_at - datetime
* updated_at - datetime