# 3. Internal model

The checker and resolver turn the syntax tree into the **Astra model**: a complete, checked description of the space, the observer, the timeline and the products, in which every reference names one object and every value has a unit, a time scale and a source. Output stages read only the model.

## 1. Names and scope

- There is one scope for the whole script. Names may be used before they are declared, because blocks may come in any order (spec section 1).
- Each name is declared or defined once and is not a keyword or a reserved constant (C6).
- The resolver first collects every declaration and definition, then resolves every reference.

## 2. Resolving references

Following spec section 2.3:

1. Take the longest run of words at the start that is a declared name, a constant, a set, a system, or `<A>-<B> system`.
2. Walk the remaining words through the components of the object found so far, matching a component's proper name, a component type, or a property shown as an object (`orbit`, `rotational axis`, `label`), longest match first.
3. If a component type matches more than one component, report the reference as ambiguous and list the candidates (C7).
4. In an observer action, a reference that does not start with an object is resolved against the **current target**. The resolver keeps the observer's target as it walks the observer block in order, so `show North pole label` after `zoom to Earth North pole` resolves to Earth's.
5. A reference to a set is resolved to the set; an action on a set applies to each element, and a component after a set name (`Galilean orbit`) applies to each element's component.

## 3. Catalogs

A catalog says what exists and what it has, without holding astronomical values itself.

| Catalog | Holds |
| --- | --- |
| Object types | for each of the spec's types, the component types it can have and its properties, each with a dimension (length, mass, time, angle, or a combination) |
| Reserved constants | for each constant of spec section 10 (and any the compiler adds, listed as extensions), its type, its parent, its named components (`North pole`, `rotational axis`) and the **data queries** that give its values |
| Systems | named systems such as `Earth-Moon system` |

The catalog is data, versioned with the compiler. Adding a constant is adding an entry with its queries, not code.

## 4. Quantities, time and frames

- **Units.** Every quantity is stored in SI base units with a dimension vector. Each unit's value comes from its SI or IAU definition, cited in the catalog. A quantity with the wrong dimension for its use is an error (C10).
- **Dates.** Dates are parsed to instants with their time scale (UTC by default, TDB, TT; spec 11.8) and must be real calendar dates (C11). The space's epoch is its `set date` or J2000.0. Conversions between scales use the time library chosen in [Architecture, section 4](01-architecture.md#4-implementation-language).
- **Frames.** The observer's frame (heliocentric, heliocentric baryonic, geocentric, user-defined with an origin) and axes (ecliptic or equatorial) are kept as named frames. Positions are stored in one internal frame and converted when a stage asks.

## 5. The Astra model

```
AstraModel
├─ version           the Astra version the script was read as
├─ space             geometry, static or dynamic, epoch
│  ├─ objects        id, name, type, parent, components, properties (value, unit, source)
│  ├─ sets           resolved elements
│  └─ systems        resolved members
├─ observer          frame, axes, settings, initial position
├─ timeline          steps of the sequence and of the processes, each with its label,
│                    duration (given or left to the stage) and resolved actions
├─ products          one per output block: type, settings, and the stage chosen for it
└─ provenance        every data query used, with source, query, retrieval date
```

- **Timeline.** Actions before the first step run at time zero. Steps run in order; a step without a duration gets the stage's default. Observer sequences and space processes share one clock, so a video can show both.
- **Evaluation.** Named values and functions (spec section 9) are evaluated when the model is built, with units, and a function that calls itself is an error (C12). Set conditions range over the space's objects (spec section 7).
- **Motion.** In a `static` space every object is placed at the epoch. In a `dynamic` space positions over the timeline come from ephemerides where the data source has them, from `orbit` and `move` actions, and from a gravity integrator for `gravitate`. The integrator and its accuracy are designed separately before that action is implemented; until then `gravitate` is reported as unsupported (spec section 14, partial implementation).

## 6. Scientific data

**No astronomical value is written into the compiler from memory.** Positions, radii, masses, rotation and every other value come from a cited source:

1. The catalog gives, for each constant and property, a **query** to a source, for example a JPL Horizons request for an ephemeris or for physical parameters.
2. `astra data update` (or the first `compile` with network access) runs the queries the script needs and writes a **data lock file** next to the script, holding the values, the source URL, the exact query and the retrieval date.
3. Later runs read the lock file, so products are reproducible offline. A run that needs data that is not in the lock file and cannot reach the source stops with an error naming the source.
4. Every product can show where its values came from: stages receive the provenance with the model.

User-declared objects (`planet x`) take only the values the script gives them.

## Open questions

1. Which sources besides JPL Horizons should the first catalog use (for example for rotation models and shapes)?
2. Should the lock file be committed with scripts by default?
