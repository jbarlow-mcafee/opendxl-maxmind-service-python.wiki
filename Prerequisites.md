To use the MaxMind DXL Python service the following prerequisites must be satisfied:

* OpenDXL Python Client library installed
  * [https://github.com/opendxl/opendxl-client-python](https://github.com/opendxl/opendxl-client-python)
* The OpenDXL Python Client prerequisites must be satisfied
  * [https://opendxl.github.io/opendxl-client-python/pydoc/installation.html](https://opendxl.github.io/opendxl-client-python/pydoc/installation.html)
* Python 2.7.9 or higher in the Python 2.x series or Python 3.4.0 or higher
  in the Python 3.x series installed within a Windows or Linux environment.
* (Optional) A MaxMind GeoIP2 database (See [GeoIP2 Downloadable Databases](http://dev.maxmind.com/geoip/geoip2/downloadable/) for more information). The path to the database must be specified in the configuration file. If a database is not present a GeoLite2 database will automatically be downloaded and updated on startup.
