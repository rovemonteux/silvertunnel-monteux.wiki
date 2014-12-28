To debug the library from within your own application, you will need to add a configured _log4j.properties_ file to your _classpath_.

````
log4j.rootLogger=DEBUG, stdout
log4j.appender.stdout=org.apache.log4j.ConsoleAppender
log4j.appender.stdout.Target=System.out
log4j.appender.stdout.layout=org.apache.log4j.PatternLayout
log4j.appender.stdout.layout.ConversionPattern=%d{yy/MM/dd HH:mm:ss} %p %c{2}: %m%n
````

Beware that _DEBUG_ will generate a lot of debug information, so if you are just looking for data to diagnose erratic/slow connections to the Tor network, you might be better off starting with _INFO_, and then scale up to _WARN_ or _ERROR_ in production.