This fork of the home-automation software Z-Way was created to develop a module to import devices and sensors from Telldus Live!

Due to the OAuth 1a autentication of Telldus Live! a proxy script is needed to handle communication between Z-Way and Telldus Live!

These steps needs to be done on the server that you run your Z-Way Service on:

1. Copy the ImportTelldusLive module folder into the "modules" folder of the Z-Way Service
(/opt/z-way-server/automation/modules/ on Raspberry)

2. Install a Web-Server with Apache2, PHP, PEAR and the PEAR package [HTTP_OAUTH](https://pear.php.net/package/HTTP_OAuth/download) with its requirements

3. Copy the "telldus" folder with the index.php-file into the Web-Server directory
(/var/www/html/ on Raspberry)
NB! Remember to get your API keys and tokens from http://api.telldus.com and add them in the PHP-script

4. Validate that the proxy-script works with this test URL (it should list all your devices):
http://localhost/telldus/index.php?URI={%22resource%22:%22devices%22,%22function%22:%22list%22}&params={%22supportedMethods%22:19,%22includeIgnored%22:1}
