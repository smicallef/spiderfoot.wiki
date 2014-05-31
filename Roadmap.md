## 2.2 Major Release: mid-to-late June
- Start with a target of more than just domains (Hostnames, IPs, Netblocks, etc.) ** on github (2.2 branch) **
- Change data model to be more flexible ** on github (2.2 branch) **
- Different database architecture for faster performance and...
- ... Simultaneous scans ** on github (2.2 branch) **
- More threading for faster performance
- Authenticated usage
- Scan configuration profiles
- Search/Filtering

## Upcoming releases (2.2.x, 2.3 - 2.4)
- Module to look for common UDP services on identified IPs (SNMP, TFTP, DNS, ...)
- Module to look for backup/old/temporary files (.bak, .old, .tmp, etc.)
- Additional visualizations
- Github and Twitter modules, and other modules based on OAuth (Google+, LinkedIn, etc.)
- Module for feeding data into an alternate back-end (Cassandra, Lucene, PostgreSQL, Hadoop...)
- Interactive mode
- Make use of risk, confidence and visibility scoring in modules
- Alternative SQL database back-end for more scale and faster performance

## Medium term releases (2.5 - 2.7)
- Pull down latest modules from github via the UI
- Compare scan results to identify differences
- ...