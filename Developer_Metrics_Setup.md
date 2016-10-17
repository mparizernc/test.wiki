# Setup for Metrics on Local Machine
--------
## Prerequisites

  * [Apache2 server](https://help.ubuntu.com/lts/serverguide/httpd.html)
  * [Local Piwik Build](https://github.com/ozoneplatform/piwik)
  * [OZP Ansible Build](https://github.com/ozoneplatform/ozp-ansible)
  * [LAMPStack](https://help.ubuntu.com/community/ApacheMySQLPHP)
  * All instances below have only been tested on Ubuntu 15.04 only.


## Configuration of OzoneConfig.js Files

In order to gain analytic data from the AppsMall website, the config files must first know where to report the metrics data. 

* Through terminal, `cd` into the `ozp-ansible` directory on your system. 

* `vagrant ssh` inside the directory to get inside of the VM.

* From there, type in `cd /usr/local/ozp/frontend/`

* `cd` into either `center`, `hud`, or `webtop`.

  * All `OzoneConfig.js` files in each of the above directories will need to be altered.

* Run `sudo vi OzoneConfig.js` to edit the file.
	
* The changes that will need to be made are the following:

	```
"METRICS_URL": "<piwik-URL>",
"METRICS_HUD_SITE_ID": <site-ID-mentioned-in-piwik>,
"METRICS_WEBTOP_SITE_ID": <site-ID-mentioned-in-piwik>,
	```
	
* After altering all `OzoneConfig.js` files in each of the ansible directories, `exit` out of vagrant and close terminal.

## Apache Configuration for Metrics

For information regarding the necessary configuration in Apache server to run metrics, see the [ApacheREADME.md](https://github.com/ozoneplatform/piwik/blob/apache_config/ApacheREADME.md).

  * Note: The README also tells applications with Apache and Metrics where to find the used certificates.

## Installing necessary Piwik plugins

Install all of the following Piwik plugins into the locally hosted piwik on the Apache server. Follow all instructions within each repo:

 * [AppsMallTheme](https://github.com/ozoneplatform/piwik-theme-AppsMallTheme)
 * [UserCreatedWebstie](https://github.com/ozoneplatform/piwik-plugin-UserCreatedWebsite)
 * [ClientCertificates](https://github.com/ozoneplatform/piwik-plugin-ClientCertificates)
 * [LoginPKI](https://github.com/ozoneplatform/piwik-plugin-LoginPKI)

## Downloading certificates

Accepted certificates are found in two locations: [ozp-ansible](https://github.com/ozoneplatform/ozp-ansible/tree/master/roles/ssl_certs/files) and [piwik-export](https://github.com/ozoneplatform/piwik-export/tree/cert_updates/certs).

All certs must be loaded into browser in their appropriate places. 

  * Note: Chrome will not accept the `server.crt` in the `ozp-ansible` folder. This is okay as long as localhost is declared globally. See [ApacheREADME.md](https://github.com/ozoneplatform/piwik/blob/apache_config/ApacheREADME.md) for instructions.

## Demo-auth-service 

Download and run the python backend server, [demo-auth-service](https://github.com/ozoneplatform/demo-auth-service). This server is necessary is matching identity of certificates to metrics database.

## Piwik-export

Piwik-export is a stand alone application that displays the accumulated analytic data from metrics on a separate site. The repo also contains the Metrics certificates used to enter the Piwik site. Download the application [here](https://github.com/ozoneplatform/piwik-export/tree/cert_updates).

## Troubleshooting 


####  Apache won't restart/start up

Many of times, Apache will not start due to syntax errors. Run `apachectl configtest` in terminal to see if syntax in configuration files is correct. Make changes where necessary.


####  PHP Fatal error:  Call to undefined function Piwik\\Plugins\\ClientCertificates\\curl_init()

This error appears when the localhost cannot understand the curl commands in the php code. Make sure curl is installed on you machine and then make sure the curl extension in enabled in you `php.ini` file. 

 * See [ApacheREADME.md](https://github.com/ozoneplatform/piwik/blob/apache_config/ApacheREADME.md) for more information.


####  "Cannot verify localhost"

This problem normally occurs when localhost is not declared as a global server. See [ApacheREADME.md](https://github.com/ozoneplatform/piwik/blob/apache_config/ApacheREADME.md) for information regarding how to globally declare localhost.


####  "'login' cannot be null"

This error normally occurs when the browser cannot identify the certificate being given. Follow through the steps below:

 * Verify that demo-auth-service is running. This server must be running in order for metrics to match the identity of the certificates to the database.

 * Check that the correct certificates are being used. Any of the certificates in [ozp-ansible's](https://github.com/ozoneplatform/ozp-ansible/tree/master/roles/ssl_certs/files) or [piwik-export's](https://github.com/ozoneplatform/piwik-export/tree/cert_updates/certs) repo may be used.

 * If certificates are correct, try reloading the certificates and correct authorities in browser. 

 * If issue still persists, check configuration files to verify paths to the correct certificates are set.

#### "node app.js" won't start in piwik-export

 * Check to see if nodejs is installed. If it isn't, install nodejs.

 * See if node version is up-to-date. If node version is an older version, you can upgrade node by installing [nvm]( https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-an-ubuntu-14-04-server).

 * Install `npm-install-missing` and run the code to see if any missing dependencies need to be downloaded. Download missing dependencies.

 * If all else fails, blow away the `piwik-export` directory and reclone it.   
