## 2.1.1 Release: Late January / Early February 2014
- New Module: SORBS lookup (mail relay / spammer check for domains and IPs)
- New Module (or in sfp_malcheck): Query VirusTotal
- Update sfp_malcheck to look up identified IPs as being potential TOR exit nodes.
- Update sfp_ir to query ARIN and not just RIPE for identifying netblocks.
- Update sfp_ir to obtain AS and netblock information for affiliates.
- Fix sfp_malcheck to supply the malicious site name in the element consistently.
- Fix site keyword identification when dealing with targets that are sub-domains.

## Immediate upcoming releases (2.2 - 2.3)
- Overall: Python 3 support
- Overall: MacOS X support
- Overall: SOCKS proxy support
- Overall: Run multiple scans simultaneously
- Overall: Fix Issue #14 (performance with large result sets)
- UI: More  advanced visualizations
- UI: Real-time view of scan progress
- UI: Clone scans
- UI / Modules: Make use of risk, confidence and visibility scoring

## Medium term releases (2.4 - 2.7)
- Overall: Use the UI to obtain latest modules, potentially distinguish between trusted and external
- UI: Compare scan results to identify differences
- UI: Scan profiles, for using pre-defined scan configurations
- UI: Be able to define a scan by outputs rather than just modules
- New Modules: Integration with other scanners

## Long term releases (3.x)
- Online / hosted version
- Interactive visualizations...