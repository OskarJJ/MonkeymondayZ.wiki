För att jag inte ska glömma:

För att under utvecklingsskedet kunna komma åt Google Maps API:et behöver jag godkänna folks debug-certifikat.

    keytool -list -v -keystore debug.keystore -storepass android -keypass anrdoid > signed.txt

Kopiera SHA1 delen & lägg in i Developer Console hos Google.


För att få ut färgkodning ur Google Maps:

    http://maps.googleapis.com/maps/api/staticmap?center=55.7039512,13.1807435&zoom=20&size=1x1&maptype=terrain&sensor=false