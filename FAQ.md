# General FAQ

* [I am having trouble running the samples, what can I do to debug them?](#debugsamples)
* [Can I use paid GeoIP2 databases instead of the automatically downloaded GeoLite2 database?](#geoip2database)

# General

**Q:** <a name="debugsamples">I am having trouble running the samples, what can I do to debug them?</a>

>**A:** The following steps are generally useful for debugging the samples:
>  * Ensure the [prerequisites for the MaxMind DXL service](https://github.com/opendxl/opendxl-maxmind-service-python/wiki/Prerequisites) have been met.
>  * Switch from `ERROR` to `DEBUG` logging in the samples as shown below:
>
>     ```python
>     # Configure local logger
>     logging.getLogger().setLevel(logging.ERROR)
>     ```
>     
>     Change to:
>
>     ```python
>     # Configure local logger
>     logging.getLogger().setLevel(logging.DEBUG)
>     ```

**Q:** <a name="geoip2database">Can I use paid GeoLite2 IP databases instead of the automatically downloaded GeoLite2 database?</a>

>**A:** A GeoIP2 or manually downloaded GeoLite2 can be used by setting the `databasePath` in the `dxlmaxmindservice.config` file. If a database is provided automatic updates will be disabled.