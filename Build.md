To build the project simply execute the `build` gradle task:
```bash
./gradlew clean build
```

When a parameter `minimal` is provided, certain tasks will be skipped to make the build faster.
e.g. `findbugs`, `checkstyle`, `javadoc` - tasks which results are not essential for a working build.
```bash
./gradlew clean build -Pminimal
```

### Create A Release
```bash
./gradlew final -Prelease.scope=patch|minor|major
```


### Release To Bintray
```bash
./gradlew clean build bintrayUpload
  -Prelease.stage=final
  -Prelease.scope=patch
  -PreleaseToBintray 
  -PbintrayUser=${username} 
  -PbintrayApiKey=${apiKey} 
```
