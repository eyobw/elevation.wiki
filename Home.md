Welcome to the elevation wiki!
# Elevation Checking Application

This application provides a certain location Elevation where Latitude and Longitude values are provided by the user

**Remember. Latitude lies in the range (-90, 90) and Longitude (-180,180)**

![LatLng](https://github.com/eyobw/elevation/blob/master/client/images/latlng.gif)

Just click the Choose Location button and fill Latitude and Longitude values 

![Form](https://github.com/eyobw/elevation/blob/master/client/images/form.png)

# Installing the app

Remember to insert your own [https://developers.google.com/maps/documentation/javascript/get-api-key](Google API Key)  on app.js before running the application, 
`//Google map client for node
var googleMapsClient = require('@google/maps').createClient({
  key: ''
});`
You need to have npm and bower installed on your computer. Then install all dependencies using the following command on terminal.
`npm install` &
`bower install`

Finally
`node app`