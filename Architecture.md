# Patterns
The project follows the Service Provider pattern. The ["Creating Extensible Applications" tutorial](https://docs.oracle.com/javase/tutorial/ext/basics/spi.html) from Oracle's "The Java Tutorials" provides a thorough illustration of the pattern.

# Caching Results
Resolving the external IP address requires making requests to web services. Such requests are typically resource-intensive. As IP addresses rarely change during the run time of an application, aggressive caching is employed. This allows your application to frequently read the external IP address, without the associated resource usage.

The various resolvers, by default, cache a successful looked up address for a day. The API provides overloaded methods that allow you to define exactly how long a cached value is used - if at all.
