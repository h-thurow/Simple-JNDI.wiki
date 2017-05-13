<p>
<b>In general the directory structure models the context structure.</b> A directory "a/b/c" results in context "a", therein context "b" and "b" containing "c". Calling Context.lookup("a.b.c") will retrieve subcontect "c". The deepest subcontext in this tree becomes created from the properties file name. So "a/b/c/users.properties" leads to the contexts "a.b.c.users". The last subcontext "users" contains the context objects defined as properties within users.properties.
</p>
<p>
<b>Contexts become also created from delimited property keys.</b> Imagine a file "a.properties" directly in the root directory with a property "b.c.users.admin=...". Simple-JNDI will create the same context structure as in the previous example with the context object "admin" within the last subcontext "users". So you could define the full context structure in only one properties file.
</p>
<p>
<b>Suppress subcontext creation for file names.</b> Naming a file "default.properties" will hinder Simple-JNDI on creating a subcontext for the filename. So you could rewrite the previous example for creating the context structure through a single properties file. Rename a.properties to default.properties and "b.c.users.admin=..." to "a.b.c.users.admin=...". Again Simple-JNDI will produce the contexts "a.b.c.users" with "admin" as context object in "users".
</p>
<p>
<b>Delimiter considerations.</b> All previous examples assume the default delimiter ".". When configuring "org.osjava.sj.delimiter=/" you have to replace "." by "/" in property names and lookup calls, e.g. "a/b/c/users/admin=..." and Context.lookup("a/b/c/users/admin"). New in 0.14.0 <a href=https://github.com/h-thurow/Simple-JNDI/wiki/Use-slash-separated-lookup-pathes-with-dot-separated-property-names-(New-in-0.14.0)>Use slash separated lookup pathes with dot separated property names</a>.
</p>
