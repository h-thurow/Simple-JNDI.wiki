0.14.0 can cooperate with org.apache.commons.configuration.JNDIConfiguration as contained in Apache Commons Configuration 1.10. JNDIConfiguration takes a java.naming.Context and offers some convenience methods that return typed properties, e.g.:
<pre>
public String getString(String key)
public String getString(String key, String defaultValue)
public short getShort(String key)
public short getShort(String key, short defaultValue)
public Short getShort(String key, Short defaultValue)
public Long getLong(String key, Long defaultValue)
public long getLong(String key, long defaultValue)
public long getLong(String key)
public BigInteger getBigInteger(String key)
public BigInteger getBigInteger(String key, BigInteger defaultValue)
public BigDecimal getBigDecimal(String key)
public BigDecimal getBigDecimal(String key, BigDecimal defaultValue)
</pre>
and so on. The code to leverage JNDIConfiguration looks like this
<pre>
Context ctx = new InitialContext();
final JNDIConfiguration jndiConf = new JNDIConfiguration(ctx);
int myInt = jndiConf.getInt("...")
</pre>
So you can avoid to clutter your property files with Simple-JNDI specific type declarations.

### There are some things to note to make Simple-JNDI and JNDIConfiguration cooperate with each other

With org.osjava.sj.delimiter set to "." (default) you have to set jndi.syntax.separator to "/".

