# Release Notes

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
