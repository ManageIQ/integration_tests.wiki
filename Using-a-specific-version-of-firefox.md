* Download Firefox binaries from here:

https://ftp.mozilla.org/pub/mozilla.org/firefox/releases/

* Extract to a location ($HOME/firefox-binaries or /opt/firefox)
* Rename the resulting directory to include the version (cd /opt/firefox; mv firefox{,-<replace with firefox version>})
* You can add --firefoxpath=/opt/firefox/firefox-20.0.1/firefox (changing the path to match the particular FF version) to your py.test command line
* This does not work with the Selenium Standalone Server. 