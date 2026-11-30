# Wapiti scanner walkthrough

## Goal
Write up an open source web application vulnerability scanner: what it is, how to get it, how it works and how to use it in a realistic scenario.

## Tool
Wapiti 3.2.0, an open source **black-box** scanner.

## How it works
* Crawls the target to discover URLs, forms and parameters.
* Injects payloads into those inputs and watches how the application responds. It never sees the source code, like an outside attacker.
* Reports findings by vulnerability type.

## Installing
* From the project website, or
* With pip: `pip install wapiti3`

## Authenticated scans
The companion tool `wapiti-getcookie` captures a session cookie after you log in through a browser. Passing that cookie to Wapiti lets it scan pages that sit behind a login. Custom scan profiles narrow the scan to specific modules or parts of the application.

## Key takeaways
* Scanners find common issues quickly, but they miss business logic flaws and give false positives, so results need manual verification.
* Scan only systems you own or have written permission to test.

## How this applies in the real world
Teams run automated scanners early in the development cycle to catch common issues, then use manual testing for logic flaws. Knowing a scanner's limits is part of reporting results honestly.

## Screenshots
![Wapiti scan running](images/wapiti-01-scan.png)
![Generated report](images/wapiti-02-report.png)
