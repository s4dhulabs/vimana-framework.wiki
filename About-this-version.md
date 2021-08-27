### About this Version

Most of the features have been exhaustively tested for a long time against different scenarios and observed carefully, however, the tool has acquired a considerable size and complexity and therefore, there will certainly be some bugs not known at the moment. The known ones will be documented in issues. Feel free to contact us if you have suggestions, collaborations, or anything else related.

Another point about this alpha version is that the main features (siddhis) are focused on Django framework with application running in the vast majority in homologation and/or production scenarios with DEBUG true. 

**For the next releases**

In addition to the general improvements in the entire framework structure and in the siddhis already available, there are other important points that are:

* Features for tracking and fingerprinting template engines (like Genshi, Jinja, Mako, etc.)  
* Resources for automated SSTI tests (Server Side Template Injection)
* New fuzzers rules for Django 
* Some lib exploits
* Rules support (semgrep-rules and others)
* Proxy support (SOCKS, CONNECT, etc)
* Resources to generate custom payloads on app context
* New siddhis focused on other development frameworks such as Flask, Web2py, Bottle and so on)
* App Crawler
* DB integration
* Logging
* Siddhis to test service according with leak contexts (abduct)