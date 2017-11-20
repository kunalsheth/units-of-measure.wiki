### Gradle Installation
We need to use kapt because units-of-measure is an annotation processor:
```groovy
apply plugin: 'kotlin-kapt'
```
We need to tell Gradle where units-of-measure is published:
```groovy
repositories {
    maven { url 'http://repo.kunalsheth.info' }
}
```
We need to access units-of-measure's annotations from our source code. We also need to tell kapt to run the annotation processor:
```groovy
dependencies {
    compileOnly group: 'info.kunalsheth', name: 'units-of-measure', version: '2.0.0'
    kapt group: 'info.kunalsheth', name: 'units-of-measure', version: '2.0.0'
}
```
We should tell the IDE about units-of-measure's generated source code:
```groovy
sourceSets.main.kotlin.srcDir "${buildDir.absolutePath}/generated/source/kaptKotlin/main"
```