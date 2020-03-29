# cute-config
Is configuration reader implementation (JDK8 and higher) with some features:
* using pure java;
* loading configuration from class-path or any path;
* **readable** - is comfortable for list and map configuration data assignments;
* **reloadable** - if you change configuration file, the changes will be applyed;
* **overridable** -you can have some external configuration file, which must override some properties in the main configuration file; 


## How can I use this
If you use maven as build-tool, you just need to add in dependencies:
```xml
<dependency>
    <groupId>ru.absoft.util</groupId>
    <artifactId>cute-config</artifactId>
    <version>1.1.3</version>
</dependency>
```  
and add repository:
```xml
<repository>
    <id>repo_absoft</id>
    <url>https://raw.githubusercontent.com/ababin/mvnrepo/repository/</url>
    <releases>
        <enabled>true</enabled>
        <updatePolicy>never</updatePolicy>
    </releases>
    <snapshots>
        <enabled>false</enabled>
        <updatePolicy>never</updatePolicy>
    </snapshots>
</repository>
```
After that you can insert this code:
```java
CuteConfiguration config = CuteConfiguration.builder()
       .filePath("my.properties")
       .refreshPeriodMS(30_000)
       .build();
...
String yourParameter = config.getString("prop.someParam");
```
where:
* _"my.properties"_  - configuration file name;
* _30_000_ - miliseconds, interval for file scan;
Actually, file is not read with that interval. Instead, is figured out the file's last modified time. If it is changed in comapre with the previous value, the file will be read.
## File path
The _CuteConfiguration_ 
* at first tries to find configuration file in order to absolute path. If path starts with ''/'', then this path is used further. Otherwise, is used follow: 
```java
Paths.get(System.getProperty("user.dir"), path).toString()
```
* at second (if file is not found in order to absolute path) tries to find configuraiton file in class-path as:
```java
ClassPathFileLoader.class.getClassLoader().getResource(filePath);
```
## Listeners 
You can add listener for listening some events such as:
* _onFileChanged_
* _onReadFileError_
It can looks something like this:
```java
CuteConfiguration config = CuteConfiguration.builder()
    .filePath(configName)
    .refreshPeriodMS(30_000)
    .confListener(new ConfigurationListener() {
	@Override
	public void onFileChanged(long mTime) {
		log.info("Configuration '{}' was changed! Last modified time: {}", configName, mTime);				
	}
	@Override
	public void onReadFileError(String mes, Throwable t) {
	        log.error(mes, t);				
	}})
    .build();
```
## Post-processing    
If you need, you can add your own post-processing handler, wich will be executed after every file reading. For that purposes you need implement your own implementation of interface _PostProcessor_, looks like this:
```java
public class YourOwnPostProcessor implements PostProcessor{
    @Override
    public Map<String, Value> process(Map<String, Value> map){
        // some post-processing operations
    }
}
```
You can pass your own postProcessor, as follow:
```java
CuteConfiguration config = CuteConfiguration.builder()
    .filePath(configName)
    .refreshPeriodMS(30_000)
    .confListener(new YourConfigurationListener())
    .postProcessor(new YourOwnPostProcessor())
    .build();

```
## Configuration file
The configuration file is simple text file with the follow rules:
* Simple properties may or may not be used;
* Simple properties are in the head of file;
* _set_, _list_, _map_ types my or may not used;
* _set_, _list_, _map_ types must be AFTER simple properties; 
Tipical configuration file can look as:
```properties
# some simple properties
prop.name1=val1
prop.name2=val2

# some list or set of values
[prop.thisIsSetOrList]
# some numbers
123,445,666
# or some string values
qwe,rty,uiop
asd,fgh

# some map value
{prop.thisIsTheMap}
val1:ru, val2:en, val3:en
val4:en, val5:us
val6:be
```
And these properties can be read as follow:
```java
CuteConfiguration config = CuteConfiguration.builder()
    .filePath("my.properties")
    .refreshPeriodMS(30_000)
    .build();
// simple values
String val1 = config.getString("prop.name1");
String val2 = config.getString("prop.name2");
// list or set
List <String> list = config.getStringList("prop.thisIsSetOrList");
Set <String> set = config.getStringSet("prop.thisIsSetOrList");
// map
Map <String,String> map = config.getStringMap("prop.thisIsTheMap");
```
If you try to read list or set type as String, will be returned concatenated String, as this:
```
123,445,666,qwe,rty,uiop,asd,fgh
```
And backwards, if we have simple property as:
```
some.property=12,13,14,15,16
```
than we can return this as list or set:
```java
List<String> list = config.getStringList("some.property");
```
## Overrided configuration file
Implementation of the **cute-config** allows you to override properties from main configuration as follow:
```java
CuteConfiguration confg = CuteConfiguration.builder()
    .filePath("main.properties")
    .overridedFilePath("overrided.properties")
    .refreshPeriodMS(30_000)
    .build();
```
In this case, if the property exists in the both confugration files, then value will be getting from *overrided.properties*

## IntervalPostProcessor
The library has own post-processor handler, known as _IntervalPostProcessor_. It allows to handle _set_, _list_ and _map_ values, as:
```properties
[some.list]
12-17,49
```
will be processing follow:
```java
List<String> list = config.getStringList("sole.list");
// and after that list = [12,13,14,15,16,17,49]
```
