# In a normal Java application (Runnable JAR)
To use MrCore in a normal application just include the maven dependency
```xml
<dependency>
  <groupId>com.github.mrletsplay2003</groupId>
  <artifactId>MrCore</artifactId>
  <version>LATEST</version>
</dependency>
```
You also need to add the jitpack.io repository
```xml
<repository>
  <id>jitpack.io</id>
  <url>https://jitpack.io</url>
</repository>
```

# In a Spigot plugin
Firstly, you should include the maven dependency stated above. Alternatively, you can just import the plugin into your classpath as well.<br>
The next