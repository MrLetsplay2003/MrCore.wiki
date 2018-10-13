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
For more information see the [https://jitpack.io/docs/#building-with-jitpack](JitPack Docs Page)

# In a Spigot plugin
Firstly, you should include the maven dependency stated above. Alternatively, you can just import the plugin into your classpath as well.<br>
The next step is to add MrCore as a soft dependency (not a normal one!) to your plugin.yml like this:
```yml
main: <main>
name: <plugin name>
version: <version>
author: <author>
softdepend: [MrCore_BukkitImpl]
...
```
The reason for using a soft dependency is to make it easier on users, as the MrCore jar file will be downloaded automatically if it's not present<br>
<br>
Now you need to add the MrCoreBukkitImpl class to your project. You can get it [here](https://github.com/MrLetsplay2003/MrCore/blob/master/src/me/mrletsplay/mrcore/bukkitimpl/MrCoreBukkitImpl.java).<br>
(Just click on "Raw" and then Right click > Save as...)<br>
Then copy it into whatever package you desire<br>
The only piece of code you need in your plugin is this:
```java
MrCoreBukkitImpl.loadMrCore(yourPluginInstance);
```
It's recommended to put it in the onEnable() function, so that it gets loaded as soon as your plugin starts up
```java
@Override
public void onEnable() {
    MrCoreBukkitImpl.loadMrCore(this);
    ...
}
```
And now you're done. You can now access all the functions of MrCore in your plugin!