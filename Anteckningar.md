För att jag inte ska glömma:

För att under utvecklingsskedet kunna komma åt Google Maps API:et behöver jag godkänna folks debug-certifikat.

    keytool -list -v -keystore debug.keystore -storepass android -keypass anrdoid > signed.txt

Kopiera SHA1 delen & lägg in i Developer Console hos Google.