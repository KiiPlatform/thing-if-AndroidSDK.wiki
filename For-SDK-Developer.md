## Release SDK
### Create a release branch
The release branch should contain the commits to be released. 
### Change SDK version

1. Change SDK version in gradle.properties.

  gradle.properties exists in top of this repository. You need to change `thingIfVersion` property in the gradle properties.

2. Execute version replacing task

  ```sh
  sh ./gradlew replaceVersion
  ```

3. commit these above changes.