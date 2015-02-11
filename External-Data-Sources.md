Different SpiderFoot modules query the below sources to aid in the footprinting process.

| Source       | Location                   | Notes |
|:------------ |:---------------------------|:------|
| abuse.ch | http://www.abuse.ch | Various malware trackers.|
| AdBlock | https://easylist-downloads.adblockplus.org/easylist.txt | AdBlock pattern matches |
| AlienVault | https://reputation.alienvault.com| AlienVault's IP reputation database.|
| Autoshun.org | http://www.autoshun.org| Blacklists.|
| AVG Site Safety Report | http://www.avgthreatlabas.com | Site safety checker. |
| Bing         | http://www.bing.com|Scraping but future version to also use API.|
| Blocklist.de | http://lists.blocklist.de| Blacklists.|
| DNS          | Your configured DNS server. | Defaults to your local DNS but can be configured to whatever IP address you supply SpiderFoot.|
| DomainTools| http://www.domaintools.com|
| DroneBL | http://www.dronebl.org |
| Facebook | http://www.facebook.com|Scraping but future version to also use API.|
| FreeGeoIP | http://freegeoip.net|
| Google       | http://www.google.com|Scraping but future version to also use API.|
| Google+ | http://plus.google.com|Scraping but future version to also use API.|
| Google Safe Browsing | http://www.google.com/safebrowsing | Site safety checker. |
| LinkedIn| http://www.linkedin.com|Scraping but future version to also use API.|
| malc0de.com | http://malc0de.com | Blacklists. |
| malwaredomainlist.com | http://www.malwaredomainlist.com | Blacklists. |
| malwaredomains.com | http://www.malwaredomains.com | Blacklists. |
| McAfee SiteAdvisor | http://www.siteadvisor.com | Site safety checker. |
| NameDroppers| http://www.namedroppers.org|
| Nothink.org | http://www.nothink.org| Blacklists.|
| OpenBL | http://www.openbl.org| Blacklists.|
| PasteBin     | http://www.pastebin.com|Achieved through Google scraping.|
| PhishTank | http://www.phishtank.org | Identified phishing sites.|
| Project Honeypot | http://www.projecthoneypot.org | Blacklists. API key needed. |
| RIPE/ARIN    | http://stat.ripe.net/|
| Robtex | http://www.robtex.com|
| SANS ISC| http://isc.sans.edu| Internet Storm Center IP reputation database.|
| SHODAN | http://www.shodanhq.com| API key needed.|
| SORBS | http://www.sorbs.net | Blacklists.|
| SpamHaus | http://www.spamhaus.org | Blacklists.|
| ThreatExpert | http://www.threatexpert.com| Blacklists. |
| TOR Node List | http://torstatus.blutmagie.de |
| TotalHash.com | http://www.totalhash.com | Domains/IPs used by malware.|
| UCEPROTECT | http://www.uceprotect.net | Blacklists.|
| VirusTotal | http://www.virustotal.com| Domains/IPs used by malware. API key needed.|
| Yahoo        | http://www.yahoo.com|Scraping but future version to also use API.|
| Zone-H | http://www.zone-h.org|Easy to get black-listed. Log onto the site in a browser from the IP you're scanning from first and enter the CAPTCHA, then it should be fine.|