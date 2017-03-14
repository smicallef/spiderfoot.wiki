This page is no longer maintained, for future release notes see: http://www.spiderfoot.net/blog/

## 2.7.1 - Big bug fix and improvement release
   - sfp_xforce was not collecting passive DNS information, now it is.
   - sfp_xforce was still running even if you didn’t set an API key.
   - sfp_xforce was dismissing data as being too old, even if it wasn’t.
   - sfp_xforce can now take 0 (unlimited) for an age range.
   - sfp_whois collects Whois information about netblocks now.
   - Modules requiring an API key that wasn’t set would continually complain, resulting in high errors. Now they only complain once (at the beginning of a scan) and that’s all.
   - Search engine modules won’t report pages anymore if they don’t contain links associated with your target.
   - sfp_tldsearch would previously run against a domain for each hostname identified, pointlessly slowing down a scan. It doesn’t do that anymore.
   - Historic interesting files identified by sfp_historic are now reported.
   - Removed stale debug messages from sfp_sharedip.
   - sfp_email was reporting duplicate events from the same data source.
   - sfp_spider and sfp_intfiles fixed to identify interesting files from URLs.
   - sfp_sharedip fixed to parse robtex.com properly.
   - sfp_sharedip improved to be able to search both Bing and Robtex.
   - sfp_sharedip to now look up netblocks rather than just individual hosts.
   - sfp_pwned now respects HaveIBeenPwned?’s rate limiting.
   - sfp_pastes no longer returns search engine web content - too many false positives.
   - Made sfp_s3bucket more respectful of scan abort requests.
   - Removed the ‘fetchlinks’ option from search engine modules, as this was pointless seeing as the module didn’t do any fetching of pages anyway yet the option was still needed to be set in order for this module to be useful.
   - Fixed a bug in sfp_filemeta causing it to crash when it encountered empty PDFs files.

## 2.7.0 - Major release
- Basic authentication and HTTPS support for accessing SpiderFoot itself
- Incorporate additional threat intel feeds
   - IBM X-Force Exchange
   - BotScout
   - MalwarePatrol
   - SpamCop
   - bitcash.cz
   - maxmind.com
   - VXVault
   - VOIPBL
- New use case for fully passive intelligence gathering
- sfp_spider overhaul for better performance, reduced false positives and more data extraction
- Phone number extraction
- Amazon S3 bucket identification
- Bunch of bug fixes
- Removed/Updated unreliable data sources:
  - Removed sfp_similar module - sources don't like scraping
  - Re-factored zone-h check to only look at their 'specialdefacements' RSS feed, not the archive (they don't seem to like scraping of their archive..)

## 2.6.0 - Major release
- New module to check public vulnerability sites (xssposed.com, etc.)
- Additional threat intelligence feeds added to sfp_malcheck.py
- Update sfp_pastebin to be more generic and search multiple paste sites
- Marking results as false positive
- Scan by use case instead of just by module or data element type
- Bug fixes
  - Search bug for certain wildcard regexps
  - Too many false positives for some modules
  - Google/Bing/Yahoo/Robtex module refresh to handle new page formats

## 2.5.1 - Enhancements & Bug fix release
- sfp_coderepo and sfp_duckduckgo bug fixes causing JSON errors.
- New module: sfp_hosting to find whether IPs fall within known hosting ranges.

## 2.5.0 - Major release
- archive.org module
- Github module
- DuckDuckGo module
- Onion search (dark web) module
- Improvements to social media and account finder modules
- TOR proxy integration

## 2.4.0 - Major release
- Domain registrar / WHOIS module
- PGP Key lookup module
- HaveIBeenPwned?.com module
- Account finder module
- Extract image meta data
- Extract tags about software used based on image and doc meta  data
- GEXF export for working with the data in data viz tools like Gephi
- Built-in node graph visualizations
- Extract potential names from e-mail addresses
- Repeat and clone scan capabilities
- Filtering the scan list
- Bulk operations across scans (export, delete, stop, repeat)

## 2.3.0 - Major release
- New module to look for backup/old/temporary files (.bak, .old, .tmp, etc.)
- Updated malware checker module to search malwaredomains.com
- Updated DNS module to identify IPv6 addresses of hosts
- New module to look for adblocker matches in spidered links
- New module to look for common error messages (PHP, SQL, etc.)
- Fixed parsing of bing and robtex results when finding shared IPs
- Fixed a bug in the discovery path visualisation

## 2.2.0 - Major release
- Start with a target of more than just domains (Hostnames, IPs, Netblocks, etc.)
- Clean-up back-end data model to be more flexible
- Simultaneous scans
- More threading for faster performance
- Search/Filtering
- Bunch of bug fixes

## 2.1.5 - Bug fix release
- Fixed UTF8 error when handling some cookies
- Reduced false positives in PasteBin results and improved result identification
- Smarter by default for finding LinkedIn profiles
- Additional TCP ports added by default (Oracle, Sybase, MySQL, MSSQL, PostgreSQL, VNC, Remote Desktop)
- Fixed file meta reader bug when XML is malformed in office files
- Made name finder module tunable
- sfp_dns caches resolved names so that names aren't re-resolved

## 2.1.4 - Enhancements & Bug fix release
- New module to extract cookies
- New module to extract downloadable file names (.exe, .pdf, .doc, etc.)
- Extended malicious check module to query totalhash.com and threatexpert.com
- Updated DNS module to optionally only report subdomains/hostnames that resolve
- Updated Port Scanner module to also be able to scan identified netblocks
- Updated Malicious checker module to check nothink.org's lists
- Better detection for when Google or Bing throw up blocks/CAPTCHAs
- Identifies LinkedIn, Google+ and Facebook profiles for any identified names
- Integrates with robtex.com for finding hosts sharing the same IP
- Yahoo searching
- Module to check projecthoneypot.org
- Module for using a custom source of malicious IPs/domains

## 2.1.3 - Enhancements & Bug fix release
- AlienVault and OpenBL.org checks added to malicious checker
- VirusTotal, SHODAN and PasteBin modules
- Human name identifier module
- Some small bug fixes

## 2.1.2 - Enhancements & Bug fix release
- SOCKS proxy support
- Real-time scan progress viewer
- Looks up Autoshun (www.autoshun.org) as part of malicious checks
- Looks up SANS (isc.sans.edu) as part of malicious checks
- Updated GeoIP checker
- Fixed issue #39
- Fixed issue #37

## 2.1.1 - Enhancements & Bug fix release
* Check same subnets and owned netblocks for whether malicious IPs are found within (target, co-hosts, affiliates)
* SORBS and other blacklist checks (target, co-hosts, affiliates)
* Identify whether IPs are known TOR exit nodes (target, co-hosts, affiliates)
* zone-h.org look-up for defacement checks (target, co-hosts, affiliates)
* Palevo checker added to malicious checker
* IP list of malwaredomains added to malicious checker
* Record the subnet an IP lives within
* DNS module iterates over subnets and netblocks
* DNS to perform look-aside queries for identified IPs
* Idenfify wordpress sites
* Create cache dir if it doesn't exist
* Real-time updating status screen for a scan to monitor progress
* XSS and CSRF security fix
* Bug fix when looking up PhishTank removing false positives

## 2.1.0 - Major release
- New Module (sfp_malcheck): Identify whether an IP or domain (target, co-host or affiliate) appears on any malicious domain lists, RBLs, etc.
- New Module (sfp_bingsearch): Bing searches, as well as identifying co-hosted sites on the target's IPs
- New Module (sfp_affilinfo): Obtain information about affiliates
- New Module (sfp_strangeheaders): Identify non-standard HTTP headers
- Module overhaul (sfp_ripe, now sfp_ir): Identifies ISPs / Up-streams, BGP ASs, and much smarter at identifying owned netblocks
- Module overhaul (sfp_searchtld, now sfp_tldsearch): Uses the Mozilla public TLD list for identifying all TLDs.
- UI Enhancement: Option to configure a new scan by results desired in addition to modules
- UI Enhancement: Simple visualizations added
- UI Enhancement: Improved configuration section
- Lots of small tweaks, performance improvements, bug fixes

## 2.0.5 - Enhancements & Bug fix release
- Improved sfp_ripe to be smarter at finding owned netblocks
- Enabled the loading of user-agent strings and sub-domains from files and URLs (Enhancement request #20)
- Browse back button navigation (Enhancement request #28)
- Fixed Issue #19
- Fixed Issue #23
- Fixed Issue #24
- Fixed Issue #29

## 2.0.4 - Enhancements & Bug fix release
- New module: Search all Internet TLDs for targets with the same name (sfp_searchtld), with threading and handling wildcard DNS
- New module: Obtain SSL certificate information (issued to, issued by) and check for host-mismatch, expiry and approaching expiry
- Improve sfp_dns to identify and handle cases where wildcard DNS is enabled
- A number of bug fixes, should improve the amount of results returned

## 2.0.3 - Enhancements & Bug fix release
- New module: Social media footprint
- New module: Identify web frameworks (JQuery, etc.)
- Enhancement to sfp_pageinfo module: Identify externally hosted Javascript
- Merge sfp_subdomain and sfp_dns modules for reduced duplication
- Fix internal database linkage issue resulting in recursive mappings
- Fix bug in filtering (Issue #16)

## 2.0.2 - Enhancements & Bug fix release
- Add additional default filters to sfp_spider
- Improve sfp_spider to optionally randomize User-Agent strings from a file
- Improve sfp_dns for more thorough DNS searches (MX records, DNS servers)
- Enable specifying an alternate DNS server for lookups by all modules
- Make sfp_portscan_basic threaded for faster scanning, configurable number of threads
- sfp_portscan_basic now banner grabs
- Fixed issue #11
- Fixed issue #12
- NOTE: Databases from previous versions cannot be used with 2.0.2! I will make future versions more backwards compatible.

## 2.0.1 - Bug fix release
* Issue #2: Default bind address/port corrected to be 127.0.0.1:5001.
* Issue #3: Links that return a HTTP 301 or 302 and supply cookies will have them re-used on the redirect.
* Issue #4, #7 & #8: Documentation improvements.
* Issue #5: Better UTF handling.
* Issue #9: Handling malformed JSON from external web services like RIPE and GeoIP.

## 2.0.0 - Major release
SpiderFoot has been completely re-written from the ground up - the only similarities between the old version (0.1b) and 2.0.0 are the overall objectives of the tool and the name!

SpiderFoot is now entirely written in Python, with packages provided for running on Linux/BSD/Solaris systems as well as a py2exe package that can be run on Windows. Once started, SpiderFoot starts up an internal web server that you must then visit using a web browser (IE, FireFox and Chrome should be fine.)

All data is stored locally in a SQLite database. This enables a lot of flexibility in data analysis, querying and reporting that I expect to become more fully available in future releases.
