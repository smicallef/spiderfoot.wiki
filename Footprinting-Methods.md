** STILL DRAFT **

Note that some of the below methods will differ or not apply depending on the type of your target. For instance, if you're targeting an IP address, no look-ups against Internet TLDs will be performed.

**DNS**
* Brute-forcing of common sub-domain names to find Hostnames
* Reverse look-ups of identified IP addresses to find Hostnames
* Resolving anything that looks like a hostname in web pages and other content to find IP Addresses
* Looking at IP addresses "next to" your target's IP address to find hostnames and IP Addresses
* Looks up all known Internet TLDs for the existence of your target's domain name
* Obtains typical DNS records such as NS, MX and TXT

**Search Engines**
* Google searches for links and hostnames
* Yahoo searches for links and hostnames
* Bing searches for links and hostnames and sites sharing IP addresses with your target
* PasteBin searches for pastes mentioning your target

**RIPE**
* Looks up your target's netblock to identify the associated BGP AS (Autonomous System)
* For any identified BGP AS, identify neighboring BGP ASs
* Obtain information about who owns those ASs/netblocks
* Identify all the other netblocks owned by your target's AS, if identified