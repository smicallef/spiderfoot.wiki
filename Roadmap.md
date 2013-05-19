## Next release (2.0.2): Late May / early June
- Add additional default filters to sfp_spider
- Improve sfp_spider to optionally randomize User-Agent strings
- Improve sfp_dns for more thorough DNS searches (MX records, etc.)
- Enable specifying an alternate DNS server for lookups by all modules
- Make sfp_portscan_basic threaded for faster scanning and grab banners upon connect
- Fix issue #11
- Fix issue #12

## Immediate upcoming releases (2.1 - 2.3)
- Overall: Python 3 support
- Overall: MacOS X support
- Overall: SOCKS proxy support
- Overall: Run multiple scans simultaneously
- UI: Basic visualizations
- UI: Real-time view of scan progress
- UI: Searching
- UI: Be able to trace results to their source
- UI: Clone scans
- UI / Modules: Make use of risk, confidence and visibility scoring
- New Module: Social media accounts
- New Module: ISPs (derived from traceroute or BGP)
- New Module: SSL certs - expiring, issuer info, etc.
- New Module: Identify whether the IP or domain appears on any malicious domain lists, RBLs, etc.
- Improve sfp_ripe to be smarter at finding owned netblocks

## Medium term releases (2.4 - 2.7)
- Overall: Use the UI to obtain latest modules, potentially distinguish between trusted and external
- UI: Compare scan results to identify differences
- UI: Scan profiles, for using pre-defined scan configurations
- UI: Be able to define a scan by outputs rather than just modules
- New Modules: Integration with other scanners

## Long term releases (3.x)
- Online / hosted version
- Interactive visualizations...