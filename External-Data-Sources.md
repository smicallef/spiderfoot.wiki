** STILL DRAFT **

Note that some of the below methods will differ or not apply depending on the type of your target. For instance, if you're targeting an IP address, no look-ups against Internet TLDs will be performed.

External Data Sources:

| Source       | Location                   | Notes |
|:------------ |:---------------------------|:------|
| DNS          | Your configured DNS server. | Defaults to your local DNS but can be configured to whatever IP address you supply SpiderFoot.|
| Google       | http://www.google.com|Scraping but future version to also use API.|
| Bing         | http://www.bing.com|Scraping but future version to also use API.|
| Yahoo        | http://www.yahoo.com|Scraping but future version to also use API.|
| PasteBin     | http://www.pastebin.com|Achieved through Google scraping.|
| RIPE/ARIN    | http://stat.ripe.net/|
| Mozilla's TLD list | http://mxr.mozilla.org/mozilla-central/source/netwerk/dns/effective_tld_names.dat|
| FreeGeoIP | http://freegeoip.net|
| Robtex | http://www.robtex.com|
| SHODAN | http://www.shodanhq.com| API Key needed.|
| SORBS | http://www.sorbs.net |
| DroneBL | http://www.dronebl.org |
| UCEPROTECT | http://www.uceprotect.net |
| SpamHaus | http://www.spamhaus.org |
| NameDroppers| http://www.namedroppers.org|
| DomainTools| http://www.domaintools.com|
| Facebook | http://www.facebook.com|Scraping but future version to also use API.|
| Google+ | http://plus.google.com|Scraping but future version to also use API.|
| LinkedIn| http://www.linkedin.com|Scraping but future version to also use API.|
| VirusTotal | http://www.virustotal.com|
| Zone-H | http://www.zone-h.org|Easy to get black-listed. Log onto the site in a browser from the IP you're scanning from first and enter the CAPTCHA, then it should be fine.|