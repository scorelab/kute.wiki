### Guide For Developers

Follow the below steps and you are all set to contribute..!!

-------

* ## **Guide For Kute Android App**

* **Starting with API Dependencies Used,We have used the following external API's on the android device** 

1. Firebase Cloud Messaging for notification workflow

2. We have used Google Places API in order to generate places suggestion along with their co-ordinates when users registers for trips and rides

3. Google Maps API for the selection of places 

4. Facebook SDK to get user friends and profile pictures after they login with Facebook

5. Kute Backend Server APIs to send out custom notifications and match trips(**All server endpoints will be described in the Kute Server Guide Below**)



* **Coming to the API keys and server IP,We have programmed the app such that all such keys and IPs can be found in the Strings.xml file** 

1. Google Maps Key(You should generate your own and replace with the text over there for testing purpose you can use-_AIzaSyAFqueco6tdgdYBGKTIZTzKbSSwDyPQQh4_  (THERE IS NO GUARANTEE THAT THIS KEY WOULD BE WORKING ) )

2. Facebook App ID- Generate Your own app id after registering the app on facebook (You should generate your own and replace with the text over there for testing purpose you can use- _427052427666913_  (THERE IS NO GUARANTEE THAT THIS KEY WOULD BE WORKING ) )

3. Server IP- This should have the ip of the server the backend is hosted on (Current IP is the test server of one of our developers)

4. Firebase google-services.json - Currently you will find the org's file in the repo it should be replaced with your own and for testing the current settings you can have ([Testgoogleservicesfile](https://api.myjson.com/bins/13qzsd))

* **Connecting Firebase App with your facebook app for login** 

1. <p align="center"><img align="center" src="http://imgur.com/Z64mKuA.png"></p>

***

* ## **Guide For Kute Server Backend**
