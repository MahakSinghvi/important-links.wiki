Hello developer,

Kindly refer these link to get the location using Google Place API 

Reference document :

https://developers.google.com/maps/documentation/places/web-service/autocomplete#maps_http_places_autocomplete_pt_br-java

==================================

To get the place :

https://maps.googleapis.com/maps/api/place/autocomplete/json?input=Brooklyn&types=(regions)&key="Use your key"

Parameters :

input: Brooklyn
types: (regions)
key: "Use your key"

Attached screenshot of response

===================================

To get the short name of place :

https://maps.googleapis.com/maps/api/place/details/json?place_id=ChIJCSF8lBZEwokRhngABHRcdoI&key="Use your key"

Parameters :

place_id:   ChIJCSF8lBZEwokRhngABHRcdoI
key:   "Use your key"

Attached screenshot of response

===================================

implementation 'com.google.android.libraries.places:places:2.5.0'

classpath 'com.google.gms:google-services:4.3.10'

![Screenshot_from_2022-01-03_12-48-27](uploads/18413e9e7c0d50b02f38ea854a8ac730/Screenshot_from_2022-01-03_12-48-27.png)

![Screenshot_from_2022-01-03_12-47-36](uploads/67c267fc9073257a9dc79a4ae07d4a9b/Screenshot_from_2022-01-03_12-47-36.png)

Thanks 