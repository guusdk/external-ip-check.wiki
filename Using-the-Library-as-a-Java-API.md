The library provides an easy-to-use, blocking API, as well as a slightly-more-but-not-very-complex non-blocking API. Both of them are very similar.

# Blocking API
The blocking API is provided by the `nl.goodbytes.network.utility.eip.ResolverService` class. This implements the singleton pattern, and provides with a couple of methods that will resolve your external IP and return it as a `java.net.InetAddress` instance.

The easiest to use is the `resolve()` method. The following example is a complete, executable Java application that will print your external IP to the console:

    import nl.goodbytes.network.utility.eip.ResolverService;
    import java.net.InetAddress;
    
    public class Example
    {
        public static void main( String[] args )
        {
            // Obtain the singleton service instance.
            ResolverService service = ResolverService.getInstance();
    
            // Use the service to resolve your IP address.
            InetAddress result = service.resolve();
    
            // Done!
            System.out.println( "My external IP address is: " + result.getHostAddress() );
        }
    }

Executing this application would result in this being written to your console (obviously, the IP address would differ)

    My external IP address is: 203.0.113.5

# Non-blocking API
To resolve your external IP address, the library performs requests to public web services. Such a request can take quite some time to complete. It is often undesirable for your application to be blocked during for an extend period of time. To help you overcome this issue, the library provids an asynchronous, non-blocking API, in the form of the `nl.goodbytes.network.utility.eip.NonBlockingResolverService` class. 

The `NonBlockingResolverService` closely resembles its blocking equivalent: it also implements the singleton pattern, and provides the same methods that will resolve your external IP. The primary difference is that these methods will not return an InetAddress instance, but a Future, wrapping such an instance. This is illustrated in this example:

    import nl.goodbytes.network.utility.eip.NonBlockingResolverService;
    import java.net.InetAddress;
    import java.util.concurrent.ExecutionException;
    import java.util.concurrent.Future;
    
    public class Example
    {
        public static void main( String[] args ) throws ExecutionException, InterruptedException
        {
            // Obtain the singleton service instance.
            NonBlockingResolverService service = NonBlockingResolverService.getInstance();
    
            // Use the service to resolve your IP address.
            Future<InetAddress> futureResult = service.resolve();
    
            // Wait for the result te become available.
            InetAddress result = futureResult.get();
    
            // Done!
            System.out.println( "My external IP address is: " + result.getHostAddress() );
        }
    }

In these small examples, using a `Future` does not make much sense: even though the application is now not longer blocked in the `resolve()` invocation, it is in the `get()` invocation of the Future instance. In more elaborate code (yours!), that `Future` instance can be utilized better. Instead of simply waiting for the `Future` to produce the result, your application could do all kind of other things. 