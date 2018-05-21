### What does `dimension(...)` mean?
`dimension(...)` describes a [dimension](./Vocabulary#d) in terms of its [base dimensions](./Vocabulary#bd). For example:
+ **velocity** is represented as `dimension(L: 1, T: -1)`
    - generates `Quantity<...>` data class
    - generates typealias `L⋅T⁻¹` to `Quantity<...>`
+ **acceleration** is represented as  `dimension(L: 1, T: -2)`
    - generates `Quantity<...>` data class
    - generates typealias `L⋅T⁻²` to `Quantity<...>`
+ **force** is represented as  `dimension(M: 1, L: 1, T: -2)`
    - generates `Quantity<...>` data class
    - generates typealias `L⋅M⋅T⁻²` to `Quantity<...>`
+ **electrical resistance** is represented as  `dimension(M: 1, L: 2, T: -3, I: -2)`
    - generates `Quantity<...>` data class
    - generates typealias `L²⋅M⋅T⁻³⋅I⁻²` to `Quantity<...>`
+ **thermal conductivity** is represented as  `dimension(M: 1, L: 1, T: -3, Theta: -1)`
    - generates `Quantity<...>` data class
    - generates typealias `L⋅M⋅T⁻³⋅Θ⁻¹` to `Quantity<...>`

Keep in mind that calling `dimension(...)` alone does not do anything. Instead, the result of `dimension(...)` must be passed into other configuration functions.

### What does `relation(...)` mean?
`relation(...)` tells units-of-measure to generate methods for converting between [dimensions](./Vocabulary#d). For example, the following configuration code will generate:
```groovy
relationships += relation(dimension(L: 1), dimension(T: 1))
```
+ `Quantity<...>` data classes:
    - `L` (specified by user)
    - `T` (specified by user)
    - `L⋅T⁻¹` (inferred from input)
    - `L⋅T` (inferred from input)
    - `L⁻¹⋅T` (inferred from input)
    - and a few others  (inferred from input)
+ overloads for the `*` and `/` operators:
    - `L` / `L` returns `Dimensionless`
    - `L` * `L` returns `L²`
    - `L` / `T` returns `L⋅T⁻¹`
    - `Dimensionless` * `L` returns `L`
    - `Dimensionless` * `Dimensionless` returns `Dimensionless`
    - `L²` / `L` returns `L`
    - `L²` / `L²` returns `Dimensionless`
    - `Dimensionless` / `L⋅T⁻¹` returns `L⁻¹⋅T`
    - `Dimensionless` * `L⋅T⁻¹` returns `L⋅T⁻¹`
    - `T²` / `L⋅T` returns `L⁻¹⋅T`
    - `T²` / `L⁻¹⋅T` returns `L⋅T`
    - and many, many more

Once again, keep in mind that calling `relation(...)` alone does not do anything. Instead, the result of `relation(...)` must be appended to the `relationships` field.

### What does `quantity(...)` mean?
`quantity(...)` names a `Quantity<...>`. For example:
+ `quantity("velocity", dimension(L = 1, T = -1))`
    - generates typealias `velocity` to `L⋅T⁻¹`
+ `quantity("acceleration", dimension(L = 1, T = -2))`
    - generates typealias `acceleration` to `L⋅T⁻²`
+ `quantity("force", dimension(M = 1, L = 1, T = -2))`
    - generates typealias `force` to `L⋅M⋅T⁻²`
+ `quantity("electrical resistance", dimension(M = 1, L = 2, T = -3, I = -2))`
    - generates typealias `electrical resistance` to `L²⋅M⋅T⁻³⋅I⁻²`
+ `quantity("thermal conductivity", dimension(M = 1, L = 1, T = -3, Theta = -1))`
    - generates typealias `thermal conductivity` to `L⋅M⋅T⁻³⋅Θ⁻¹`

Once again, keep in mind that calling `quantity(...)` alone does not do anything. Instead, the result of `quantity(...)` must be appended to the `quantities` field.

### What does `unitOfMeasure(...)` mean?
`unitOfMeasure(...)` describes a [unit of measure](./Vocabulary#u) by specifying a name, a conversion factor, and a dimension. For example, the following configuration code will generate:
```groovy
unitsOfMeasure += unitOfMeasure("feet per second", 0.3048, Dimension(L = 1, T = -1))
```
+ `feet per second` extension property to convert from `Number` to `L⋅T⁻¹`
+ `feet per second` extension property to convert from `L⋅T⁻¹` to `Double`
```groovy
unitsOfMeasure += unitOfMeasure("metres per hour squared", 3600.0 * 3600.0, Dimension(L = 1, T = -2))
```
+ `metres per hour squared` extension property to convert from `Number` to `L⋅T⁻²`
+ `metres per hour squared` extension property to convert from `L⋅T⁻²` to `Double`

#### What does `factorToSI` mean?
**SI Base Unit(s) * `factorToSI` = Custom Unit**. For example:
- 1 metre * `0.3048` = 1 foot
- 1 metre⁻¹ ⋅ kilogram ⋅ second⁻² * `101325` = 1 atmosphere


### Is there an easier way?
units-of-measure comes with hundreds of predefined units and quantities. As of now, there are two main suites:
- `squants`
- `si`

Each suite has a `quantities` and `units` field:
```groovy
quantities += squants.quantities
unitsOfMeasure += squants.units
```
