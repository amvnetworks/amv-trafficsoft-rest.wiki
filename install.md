# install
## gradle
### repo
```groovy
repositories {
    jcenter()
    // ... or add bintray repo
    maven {
        url 'https://dl.bintray.com/amvnetworks/amv-trafficsoft-rest' 
    }
}

// ...

dependencies {
    compile "org.amv.trafficsoft:amv-trafficsoft-rest-client:${version}"
}
```

## maven 
### repo
```xml
<repositories>
    <repository>
        <id>jcenter</id>
        <url>https://jcenter.bintray.com/</url>
    </repository>
    <!-- ... or add bintray repo -->
    <repository>
        <id>bintray-amvnetworks-amv-trafficsoft-rest</id>
        <name>bintray</name>
        <url>https://dl.bintray.com/amvnetworks/amv-trafficsoft-rest</url>
    </repository>
</repositories>

<!-- ... -->

<dependency>
  <groupId>org.amv.trafficsoft</groupId>
  <artifactId>amv-trafficsoft-rest-client</artifactId>
  <version>${version}</version>
</dependency>
```