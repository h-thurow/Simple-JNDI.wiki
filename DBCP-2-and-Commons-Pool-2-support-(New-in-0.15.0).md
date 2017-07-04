From 0.15.0 on you can choose to use the superior DBCP 2 component for creation of a connection pool. It "provides increased performance, JMX support as well as numerous other new features compared to DBCP 1.x" (see http://commons.apache.org/proper/commons-dbcp and http://commons.apache.org/proper/commons-dbcp/changes-report.html). To make Simple-JNDI using this component instead of its own DataSource implementation and Commons DBCP 1 you have to set a new configuration parameter in jndi.properties:

    java.naming.factory.object = "org.apache.commons.dbcp2.BasicDataSourceFactory"

The essential properties to configure the DataSource are:

    type=javax.sql.DataSource
    driverClassName=org.gjt.mm.mysql.Driver <-- Not "driver" as with legacy commons-dbcp!
    url=jdbc:mysql://localhost/testdb
    username=user_name <-- Not "user" as with legacy commons-dbcp!
    password=password

All possible parameters can be looked up at http://grepcode.com/file/repo1.maven.org/maven2/org.apache.commons/commons-dbcp2/2.1/org/apache/commons/dbcp2/BasicDataSourceFactory.java#BasicDataSourceFactory. 

Brief explanations of these can be found at http://commons.apache.org/proper/commons-dbcp/apidocs/org/apache/commons/dbcp2/BasicDataSource.html .

Note that you can not mix up commons-dbcp and commons-dbcp2 DataSources.




