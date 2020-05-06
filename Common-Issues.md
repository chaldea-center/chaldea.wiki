This page records those problems encountered during developing project.
  
## 1. Gradle task assembleRelease failed 
```
* What went wrong:                                                                                                 
Could not determine the dependencies of task ':app:lintVitalRelease'.                                              
> Could not resolve all artifacts for configuration ':app:debugCompileClasspath'.                                  
   > Could not resolve io.flutter:flutter_embedding_debug:1.0.0-33d2367950154e7f8daf9ce9992a450016289a5f.          
     Required by:                                                                                                  
         project :app                                                                                              
         project :app > project :file_picker                                                                       
         project :app > project :catcher
         ...
```
### Solution
A network issue in China, replace `https://storage.googleapis.com/download.flutter.io` with `http://download.flutter.io` in
- `flutter/packages/flutter_tools/gradle/resolve_dependencies.gradle`
- `flutter/packages/flutter_tools/gradle/aar_init_script.gradle`
- `flutter/packages/flutter_tools/gradle/flutter.gradle`


***

