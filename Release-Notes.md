# Release Notes

## 2.0.0
SpiderFoot has been completely re-written from the ground up - the only similarities between the old version (0.1b) and 2.0.0 are the overall objectives of the tool and the name!

SpiderFoot is now entirely written in Python, with packages provided for running on Linux/BSD/Solaris systems as well as a py2exe package that can be run on Windows. Once started, SpiderFoot starts up an internal web server that you must then visit using a web browser (IE, FireFox and Chrome should be fine.)

All data is stored locally in a SQLite database. This enables a lot of flexibility in data analysis, querying and reporting that I expect to become more fully available in future releases.

SpiderFoot scanning functionality is broken up into _modules_ that communicate using _events_. The modules are as follows:
* **sfp_dns**: Performs a number of DNS checks to obtain IP Addresses and Affiliates.
* **sfp_geoip**: Identifies the physical location of IP addresses identified.
* **sfp_googlesearch**: Some light Google scraping to identify links for spidering.
* **sfp_mail**: Identify e-mail addresses in any obtained web content.
* **sfp_pageinfo**: Obtain information about web pages (do they take passwords, do they contain forms, etc.)
* **sfp_portscan_basic**: Scans for commonly open TCP ports on Internet-facing systems.
* **sfp_ripe**: Queries RIPE to identify netblocks and other info.
* **sfp_similar**: Search various sources to identify similar looking domain names.
* **sfp_spider**: Spidering of web-pages to extract content for searching. Probably the most important module.
* **sfp_stor_db**: Stores scan results into the back-end SpiderFoot database. You will need this unless you are debugging.
* **sfp_subdomain**: Identify hostnames / sub-domain names in URLs and obtained content.
* **sfp_websvr**: Obtain web server banners to identify versions of web servers being used.
* **sfp_xref**: Identify whether other domains are associated ('Affiliates') of the target.

Different modules provide different data elements, an element being an IP Address, URL, Netblock and so on. A module can listen for certain elements, received as events, and then act upon them to generate events that other modules consume. The different elements produced are:
* **AFFILIATE**: The data element is highly related to the target, either a dependency or similar.
* **EMAILADDR**: An e-mail address associated with the target.
* **GEOINFO**: A physical location (country) a target IP address was found in.
* **HTTP_CODE**: The HTTP return code (404, 200, etc.) resulting from a request to the target.
* **INITIAL_TARGET**: The target supplied by the user via the SpiderFoot UI.
* **IP_ADDRESS**: An IP address a target sub-domain/host was found on.
* **NETBLOCK**: A netblock owned by the target.
* **LINKED_URL_INTERNAL**: An internal URL linked within the target.
* **LINKED_URL_EXTERNAL**: An external URL linked to from the target.
* **RAW_DATA**: Raw data from a page fetched from the target and from other queries.
* **SUBDOMAIN**: Subdomain/hostname found on the target.
* **SIMILARDOMAIN**: A domain similar to the target domain.
* **TCP_PORT_OPEN**: An IP:Port combination found to be open on the target.
* **URL_FORM**: A URL on the target that contains a form for submitting data.
* **URL_FLASH**: A URL on the target that contains Flash components.
* **URL_JAVASCRIPT**: A URL on the target that contains Javascript.
* **URL_JAVA_APPLET**: A URL on the target that contains a Java applet.
* **URL_STATIC**: A URL on the target that is purely static (no dynamic content.)
* **URL_PASSWORD**: A URL on the target that accepts passwords.
* **URL_UPLOAD**: A URL on the target that accepts file uploads.
* **WEBSERVER_BANNER**: The web server reported to be hosting content on the target.
* **WEBSERVER_HTTPHEADERS**: The full set of HTTP headers from the target.
* **WEBSERVER_TECHNOLOGY**: Web technology (e.g. PHP, ASP.NET, etc.) likely running on the target.
