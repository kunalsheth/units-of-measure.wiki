`@Schema` takes four parameters. `generateCommonUnits` and `relationships` were covered in [Basic Usage](./Basic%20Usage). Now we will look at `quantities` and `unitsOfMeasure`.
- `quantities` — Here we can name quantities.
- `unitsOfMeasure` — Here we can define units of measure.

<a name="quan"/>`@Quantity` names a `Quantity<...>`. For example:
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

<a name="uom"/>`@UnitOfMeasure` describes a unit of measure using a name, a conversion factor (to base SI), and a dimension. We can also flag to generate metric prefixes of a unit. For example:

+ `UnitOfMeasure(name = "feet per second", factorToSI = 0.3048, dimension = Dimension(L = 1, T = -1))`
    - generates `feet per second` extension property on `Number`
    - generates `feet per second` extension property on `L⋅T⁻¹`
+ `UnitOfMeasure(name = "metres per hour squared", prefixed = true, factorToSI = 3600.0 * 3600.0, dimension = Dimension(L = 1, T = -2))`
    - generates `Petametres per hour squared` extension property on `Number`
    - generates `Petametres per hour squared` extension property on `L⋅T⁻¹`
    - ...
    - generates `metres per hour squared` extension property on `Number`
    - generates `metres per hour squared` extension property on `L⋅T⁻¹`
    - ...
    - generates `Femtometres per hour squared` extension property on `Number`
    - generates `Femtometres per hour squared` extension property on `L⋅T⁻¹`

Custom * `factorToSI` = SI Base Unit(s). For example:
- feet * 0.3048 = metres
- atmospheres * 101325 = metres⁻¹ ⋅ kilograms ⋅ seconds⁻² (pascals)

Like `@Relation` and `@Dimension`, `@Quantity` and `@UnitOfMeasure` must be passed into `@Schema`.