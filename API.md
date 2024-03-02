The official Glimmer Java API is available [on the Maven Central repository](https://central.sonatype.com/artifact/com.ingravestudios/GlimmerAPI/1.0.1/overview)

```
<dependency>
    <groupId>com.ingravestudios</groupId>
    <artifactId>GlimmerAPI</artifactId>
    <version>1.0.1</version>
</dependency>
```

# Usage
The API exposes an instance of `GlimmerAPI` using the `ServicesManager` in Spigot: 

```
GlimmerAPI api = (GlimmerAPI)getServer().getServicesManager().getRegistration(GlimmerAPI.class);
```
Make sure you have the plugin installed on your server!