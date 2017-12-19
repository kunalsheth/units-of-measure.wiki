`@Schema` takes four parameters. `generateCommonUnits` and `relationships` were covered in [Basic Usage](./Basic%20Usage). Now we will look at `quantities` and `unitsOfMeasure`.
- `quantities` — Here we can name quantities.
- `unitsOfMeasure` — Here we can define units of measure.

### `@Quantity`
`@Quantity` names a `Quan<...>`. For example:
+ `Quantity("velocity", Dimension(L = 1, T = -1))`
    - generates typealias `velocity` to `L⋅T⁻¹`
+ `Quantity("acceleration", Dimension(L = 1, T = -2))`
    - generates typealias `acceleration` to `L⋅T⁻²`
+ `Quantity("force", Dimension(M = 1, L = 1, T = -2))`
    - generates typealias `force` to `L⋅M⋅T⁻²`
+ `Quantity("electrical resistance", Dimension(M = 1, L = 2, T = -3, I = -2))`
    - generates typealias `electrical resistance` to `L²⋅M⋅T⁻³⋅I⁻²`
+ `Quantity("thermal conductivity", Dimension(M = 1, L = 1, T = -3, Theta = -1))`
    - generates typealias `thermal conductivity` to `L⋅M⋅T⁻³⋅Θ⁻¹`

### `@UnitOfMeasure`
`@UnitOfMeasure` describes a unit of measure using a name, a conversion factor (to base SI), and a dimension. For example:

+ `UnitOfMeasure(name = "feet per second", factorToSI = 0.3048, dimension = Dimension(L = 1, T = -1))`
    - generates `feet per second` extension property on `Number`
    - generates `feet per second` extension property on `L⋅T⁻¹`
+ `UnitOfMeasure(name = "metres per hour squared", factorToSI = 3600.0 * 3600.0, dimension = Dimension(L = 1, T = -2))`
    - generates `metres per hour squared` extension property on `Number`
    - generates `metres per hour squared` extension property on `L⋅T⁻¹`

#### `factorToSI`
Custom Unit * `factorToSI` = SI Base Unit(s). For example:
- 1 foot * `0.3048` = 1 metre
- 1 atmosphere * `101325` = 1 metre⁻¹ ⋅ kilogram ⋅ second⁻²

### Prefixes
Generic higher-order extension functions are provided to allow for unit prefixing. For example:
- `1.kilo{Meters} == 1000.Meters`
- `1.milli{Liters} == 0.001.Liters`

Like `@Relation` and `@Dimension`, `@Quantity` and `@UnitOfMeasure` must be passed into `@Schema`.