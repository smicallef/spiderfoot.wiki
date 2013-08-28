## 2.0.4 Release: Late-August
- New Module: SSL certs - expiring, issuer info, etc.
- Improve sfp_similar module to search all Internet TLDs for existence of the target
- Improve sfp_dns to identify and handle cases where wildcard DNS is enabled

## 2.0.5 Release: Late-September
- Improve sfp_ripe to be smarter at finding owned netblocks
- Fix Issue #14
- Fix Issue #13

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
- New Module: ISPs (derived from traceroute or BGP)
- New Module: Identify whether the IP or domain appears on any malicious domain lists, RBLs, etc.

## Medium term releases (2.4 - 2.7)
- Overall: Use the UI to obtain latest modules, potentially distinguish between trusted and external
- UI: Compare scan results to identify differences
- UI: Scan profiles, for using pre-defined scan configurations
- UI: Be able to define a scan by outputs rather than just modules
- New Modules: Integration with other scanners

## Long term releases (3.x)
- Online / hosted version
- Interactive visualizations...