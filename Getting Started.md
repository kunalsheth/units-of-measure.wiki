# units-of-measure getting started

### Terms
1) [_annotations_](https://docs.oracle.com/javase/tutorial/java/annotations/index.html) —
A way of providing metadata within source code.

2) [_compile-time annotation processor_](https://docs.oracle.com/javase/tutorial/java/annotations/index.html) —
A tool, run by the compiler, that can read users' source code to generate new files.

3) [_kapt_](https://kotlinlang.org/docs/reference/kapt.html) —
A Kotlin compiler plugin to support annotation processors.

4) [_dimension_](https://en.wikipedia.org/wiki/Dimensional_analysis) —
"Physical quantities that are of the same kind (also called commensurable), have the same dimension (length, time, mass) and can be directly compared to each other, even if they are originally expressed in differing units of measure (such as inches and meters, or pounds and newtons). If physical quantities have different dimensions (such as length vs. mass), they cannot be expressed in terms of similar units and cannot be compared in quantity (also called incommensurable)."

5) [_quantity_](https://en.wikipedia.org/wiki/Physical_quantity) —
"a physical property of a phenomenon, body, or substance, that can be quantified by measurement. A physical quantity can be expressed as the combination of a magnitude expressed by a number ... and a unit"

6) [_unit of measure_](https://en.wikipedia.org/wiki/Units_of_measurement) —
"a definite magnitude of a quantity, defined and adopted by convention or by law, that is used as a standard for measurement of the same kind of quantity. Any other quantity of that kind can be expressed as a multiple of the unit of measurement."

7) [_basic dimensions_](https://en.wikipedia.org/wiki/Dimensional_analysis#Definition) —
length (L), mass (M), time (T), electric current (I), absolute temperature (Θ), amount of substance (N), luminous intensity (J)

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

