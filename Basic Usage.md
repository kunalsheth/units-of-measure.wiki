`@Schema` takes four parameters. However, for basic usage, we are only interested in `generateCommonUnits` and `relationships`.

- `generateCommonUnits` — By setting this flag to true, we can quickly acquire almost all the units and quantities contained within [Squants](http://www.squants.com). This saves us from having to manually type dozens of definitions, conversion factors, etc.

- `relationships` — We must list the dimensional relationships we want to use with `@Relation` and `@Dimension`.

`@Dimension` describes a dimension in terms of base dimensions. For example:
- `@Dimension(L = 1, T = -1)` ⇒ velocity
- `@Dimension(L = 1, T = -2)` ⇒ acceleration
- `@Dimension(M = 1, L = 1, T = -2)` ⇒ force
- `@Dimension(M = 1, L = 2, T = -3, I = -2)` ⇒ electrical resistance
- `@Dimension(M = 1, L = 1, T = -3, Theta = -1)` ⇒ thermal conductivity

`@Relation` takes two `@Dimension`. Specifying `Relation(x, y)` will generate functionality for analyses with the dimensions `x`, `y`, `x * y`, `y / x`, and `x / y`. For example, `@Relate(Dimension(L = 1), Dimension(T = 1))` allows for:
- `L ÷ T = L⋅T⁻¹`
- `L * T = L⋅T`
- `T ÷ L = L⁻¹⋅T`
- `T * L = L⋅T`
- `L⋅T⁻¹ * T = L`
- `L⋅T ÷ T = L`
- `L⋅T ÷ L = T`
- `L⁻¹⋅T * L = T`
