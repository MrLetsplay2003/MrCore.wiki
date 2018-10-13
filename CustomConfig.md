**This page is currently outdated and needs updating**

# For users

## Properties
### Normal properties
Normal properties like Strings, Integers, Decimals, etc. don't need any special formatting. You just write them in plain text, there's no " or ' around them needed. Every subproperty is indented using 2 spaces<br>
e.g.:<br>
```yml
something: 
  test: abc
  some-number: 123
```
### Lists
Lists need to be indented 2 spaces from their declaring key and every entry is prefixed with `- `. They also don't need any special formatting like " or ' around them.

e.g.:<br>
```yml
some-list: 
  - Some entry
  - Some other entry
an-integer-list:
  - 1
  - 2
```

## Comments
The header comment (at the very top of the config) has to be prefixed with `## `, normal comments need to be prefixed with `# `

<a name="devs"></a>
<a name="developers"></a>
# For developers
## Setting up the CustomConfig
First, you need to create a CustomConfig instance
```java
CustomConfig config = new CustomConfig(configFile, false);
```
The `false` in this case stands for the "normal" human-readable format (true would make it more compact but not readable, if that's what you want), the configFile is up to you.<br>
If you want to add some default save properties, you can just add them to the end<br>
<br>
Next, you need to load the config using
```java
config.loadConfigSafely();
```
The "safely" part is just so you don't need to add a try/catch block around it. It does *not* ignore or hide errors though, they will still be printed to the console.<br>
## Adding defaults
There are multiple ways to add defaults

### 1. Default config from file
To load a default config from a file, you do something like this:
```java
CustomConfig defaults = new CustomConfig(defaultFile, false);
config.loadDefaults(defaults, false);
```
The second parameter is set to `false`, so it doesn't override the existing properties if they are already set

### 2. Default from class path
You can also load a default config from a specific class path. Just keep in mind that it uses the class loader from its own class
```java
config.loadDefaultFromClassPathSafely("someClassPath/config.yml", false);
```
The second parameter and the "safely" part are the same as described above (no overrides, no try/catch)<br>
*(You can't load compact defaults from class path, though i'll maybe add that as well at some point)*

<a name="other"></a>
## Other features
### getKeys()
`getKeys()` returns a list of keys, either from the top layer or from some specific path<br>
<br>
Example usage:
```java
config.getKeys(false);
```
This will list all the top layer keys, so in a config like this:
```yml
abc: 
  cde: Something
  xyz: test
def: 
  ghi: Something else
```
it would return `[abc, def]`. If the false was replaced with a `true`, the output would be `[abc, abc.cde, abc.xyz, def, def.ghi]`. (If set to true, all keys from subclasses would be added as well)

Another example:
```java
config.getKeys("abc", false, true);
```
If run with our config from above, this would produce `[abc.cde, abc.xyz]`. The `false` in this case is the same as above. If you changed the `true` to another `false`, it would chop off the `abc.` bit.

### External configs
Instead of relying on a config file, you can also load configs directly from a URL. It's as simple as saying
```java
new CustomConfig(configURL, false).loadConfigSafely();
```
and there you go! The config was now loaded straight from the internet. You can't save external configs though, but you could load them into another config with `loadDefault()`
### Object Mappers (ConfigExpansions.ExpandableCustomConfig)
_Note: Bukkit classes that implement ConfigSerializable are not yet handled by the CustomConfig, though that is planned for a future update_<br>
Object mappers can be used to save and retrieve complex objects in a CustomConfig.<br>
To use them, you first need to register them to yout ExpandableCustomConfig instance<br>
In this example i'll use a simple class called "SomeClass"
```java
public class SomeClass {
  
  public String someString;
  public int someInt;

  public SomeClass(String someString, int someInt) {
    this.someString = someString;
    this.someInt = someInt;
  }
}
```
To register a mapper for this class, you need to call the ExpandableCustomConfig#registerMapper(ObjectMapper) function
```java
ObjectMapper<SomeClass> mapper = new ObjectMapper<SomeClass>() {
  
  @Override
  public Map<String, Object> mapObject(SomeClass obj) {
    Map<String, Object> map = new HashMap<>();
    map.put("some-string", obj.someString);
    map.put("some-int", obj.someInt);
    return map;
  }

  @Override
  public SomeClass constructObject(Map<String, Object> map) {
    if(!requireKeys("some-string", "some-int")) return null; // This is optional, like this the method will return null instead of throwing a InvalidTypeException if a key is missing
    String someString = (String) map.get("some-string"); // This can be safely done due to the CustomConfig type specifications
    Integer someInt = castGeneric(map.get("some-int"), Integer.class);
    return new SomeClass(someString, someInt);
  }

}
```
The ObjectMapper thus needs to define a method to convert the Object into a Map<String, Object> as well as a method to convert it back into an Object instance.<br>
To now save/load objects (or even lists of these objects) in your config you can call
```java
SomeClass obj = new SomeClass("This is some String", 10);
config.set("some-key", obj);
```
and to retrieve it
```java
SomeClass loadedObj = config.getMappable("some-key", SomeClass.class);
System.out.println(loadedObj.someString + " / " + loadedObj.someInt); // Will give "This is some String / 10"
```
Or to save/load a list of these Objects
```java
config.set("some-classes", oldSomeClassList);
List<SomeClass> someClassList = config.getMappableList("some-classes");
```
(The BukkitCustomConfig also extends ExpandableCustomConfig and defines default object mappers for ItemStack and Location)