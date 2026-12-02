To reduce the risk of cross-site scripting (XSS) attacks, TheHive filters unsafe content, including some inline CSS, out of HTML reports when it displays them. As a result, a report preview can look different from the downloaded file.

Saved and downloaded files contain the full report and aren't filtered.

!!! danger "Downloaded HTML reports"
    Any JavaScript in a downloaded HTML report runs when the file is opened in a browser. Open downloaded HTML reports in a hardened environment.
