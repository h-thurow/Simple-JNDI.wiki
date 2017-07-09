**0.15.0**

+ Choose between two DataSources to load: SimpleJndi's own implementation of a DataSource with legacy commons-dbcp for pooling, current commons-dbcp2 BasicDataSource or HikariCP.
+ Support for javax.naming.spi.ObjectFactory, so you can define own types like beans in your property files, not only the types provided by SimpleJNDI.
+ Property extraction is standard compatible now (e.g. this issue: <a href=https://github.com/h-thurow/Simple-JNDI/issues/4>'#' as a value of a property</a>).
+ Extended logging to ease debugging.
+ Like e.g. Tomcat's JNDI implementation Simple-JNDI will now throw an exception instead returning null when a not existing context or object is lookuped.