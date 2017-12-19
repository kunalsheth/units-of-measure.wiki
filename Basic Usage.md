`@Schema` takes four parameters. However, for basic usage, we are only interested in `generateCommonUnits` and `relationships`.
- `generateCommonUnits` — By setting this flag to true, we can quickly port almost all the units and quantities contained within [Squants](http://www.squants.com). This can save us from having to manually type dozens of definitions, conversion factors, etc.
- `relationships` — We must list the dimensional relationships we want to use with `@Relation` and `@Dimension`.

### `@Dimension`
`@Dimension` describes a dimension in terms of base dimensions. For example:
+ velocity is represented as `Dimension(L = 1, T = -1)`
    - generates `Quan<...>` data class
    - generates typealias `L⋅T⁻¹` to `Quan<...>`
+ acceleration is represented as  `Dimension(L = 1, T = -2)`
    - generates `Quan<...>` data class
    - generates typealias `L⋅T⁻²` to `Quan<...>`
+ force is represented as  `Dimension(M = 1, L = 1, T = -2)`
    - generates `Quan<...>` data class
    - generates typealias `L⋅M⋅T⁻²` to `Quan<...>`
+ electrical resistance is represented as  `Dimension(M = 1, L = 2, T = -3, I = -2)`
    - generates `Quan<...>` data class
    - generates typealias `L²⋅M⋅T⁻³⋅I⁻²` to `Quan<...>`
+ thermal conductivity is represented as  `Dimension(M = 1, L = 1, T = -3, Theta = -1)`
    - generates `Quan<...>` data class
    - generates typealias `L⋅M⋅T⁻³⋅Θ⁻¹` to `Quan<...>`

Keep in mind that we cannot simply place `@Dimension(...)` all over our codebase. `@Dimension` is a parameter for other annotations, like `@Relation`. 

### `@Relation`
`@Relation` tells units-of-measure to generate methods representing analyses between two `Dimension`. For example, `Relation(Dimension(L = 1), Dimension(T = 1))` generates:
+ dimensions:
    - `L` (specified by user)
    - `T` (specified by user)
    - `L⋅T⁻¹` (inferred from input)
    - `L⋅T` (inferred from input)
    - `L⁻¹⋅T` (inferred from input)
    - and a few others  (inferred from input)
+ operators representing analyses:
    - `L` / `L` = `Dimensionless`
    - `L` * `L` = `L²`
    - `L` / `T` = `L⋅T⁻¹`
    - `Dimensionless` * `L` = `L`
    - `Dimensionless` * `Dimensionless` = `Dimensionless`
    - `L²` / `L` = `L`
    - `L²` / `L²` = `Dimensionless`
    - `Dimensionless` / `L⋅T⁻¹` = `L⁻¹⋅T`
    - `Dimensionless` * `L⋅T⁻¹` = `L⋅T⁻¹`
    - `T²` / `L⋅T` = `L⁻¹⋅T`
    - `T²` / `L⁻¹⋅T` = `L⋅T`
    - and many, many more

Once again, we cannot simply place `@Relation(...)` all over our codebase. An `Array<Relation>` must be passed into `@Schema`.