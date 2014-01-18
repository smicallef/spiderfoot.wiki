## 2.1.1 Release: Late January
* Check same subnets and owned netblocks for whether malicious IPs are found within (target, co-hosts, affiliates)
* SORBS and other blacklist checks (target, co-hosts, affiliates)
* Identify whether IPs are known TOR exit nodes (target, co-hosts, affiliates)
* zone-h.org look-up for defacement checks (target, co-hosts, affiliates)
* Palevo checker added to malicious checker
* IP list of malwaredomains added to malicious checker
* Record the subnet an IP lives within
* DNS module to (optionally) iterate over subnets and netblocks
* DNS to perform look-aside queries for identified IPs
* Idenfify wordpress sites
* Create cache dir if it doesn't exist
* Real-time updating status screen for a scan to monitor progress

## 2.1.2 Release: Late February
- SOCKS proxy support
- Multiple simultaneous scans
- Easily identify issues that may have impacted scan quality

## 2.1.3 Release: March
- VirusTotal, SHODAN, Facebook and Github plug-ins

## Upcoming releases (2.2 - 2.3)
- Revised data model
- Target IPs, hostnames and more rather than just domains
- More advanced visualizations
- Scan configuration profiles
- Make use of risk, confidence and visibility scoring in modules
- Searching
- Alternative SQL database back-end for more scale and faster performance

## Medium term releases (2.4 - 2.7)
- Pull down latest modules from github via the UI
- Compare scan results to identify differences
- ...