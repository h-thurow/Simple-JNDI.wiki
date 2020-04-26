**0.23.0:** 
+ EclipseLink support.

**0.22.0:** 
+ Object creation by SPI object factories is defered until lookup. So factories can depend on other JNDI objects.

**0.21.0**
+ See [Usage of 3rd party SPI ObjectFactory implementations](https://github.com/h-thurow/Simple-JNDI/wiki/Usage-of-3rd-party-SPI-ObjectFactory-implementations-(New-in-0.21.0)).

**0.20.0**
+ Simple JNDI jar includes OSGi metadata.

**0.19.0**
+ See <a href="https://github.com/h-thurow/Simple-JNDI/issues/17">Enhancement request: system property substitution in resource files</a>.

**0.18.2**
+ Declare all configuration parameters as system properties and dispense with jndi.properties file.

**0.18.0**
+ [Load files or directories from JARs on classpath.](https://github.com/h-thurow/Simple-JNDI#setting-up-simple-jndi)

**0.17.0**

+ [Instantiate beans and set their properties](https://github.com/h-thurow/Simple-JNDI/wiki/Instantiate-beans-and-set-theirs-properties-(New-in-0.17.0))

**0.16.0**

+ Map Support
+ bind(Name, Object) supports now binding null according to Javadoc: "the object to bind; possibly null".
+ <a href=https://github.com/h-thurow/Simple-JNDI/issues/5>Issue #5 - Multiple datasources created when using Spring JNDI template.</a>

**0.15.0**

+ Choose between DataSources to load: SimpleJndi's own implementation of a DataSource with legacy commons-dbcp for pooling, current commons-dbcp2 BasicDataSource or HikariCP.
+ Support for javax.naming.spi.ObjectFactory, so you can define own types like beans in your property files, not only the types provided by SimpleJNDI.
+ Property extraction is standard compatible now (e.g. this issue: <a href=https://github.com/h-thurow/Simple-JNDI/issues/4>'#' as a value of a property</a>).
+ Extended logging to ease debugging.
+ Like e.g. Tomcat's JNDI implementation Simple-JNDI will now throw an exception instead returning null when a not existing context or object is lookuped.