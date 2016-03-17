> At the moment this documentation applies to [Material Cue][mcue-store] only.  
> Rhythm docs will be added later — for now use the sample as a reference.

## Configuration syntax

In Material Cue, overlays are composed of **[spec layers](#spec-layers)** and can be configured using a simple [domain-specific language](https://en.wikipedia.org/wiki/Domain-specific_language) (DSL) that follows these rules:

1. Each spec layer is configured on a separate line.  
There must be no empty lines within one overlay config.

2. The syntax of each line is as follows:  
`{layer-type} {param1}={value1} {param2}={value2} {param3}={value3} ...`  
where `{layer-type}` is one of supported spec layers, and `{param}`s are specific for each layer type.  
Unknown parameters are ignored.

3. There must be no spaces within `{param}={value}` pair.  
Pairs must be separated with at least one space.

4. Sometimes param value can be omitted — in this case, `{param}` is identical to `{param}=true`.  
This can be used as a shorthand for boolean parameters that are `false` by default.

5. Nested layers must be indented with spaces relative to their _layer groups_.  
At the moment the only layer group is `inset`.  
Example:  
```
inset left=16dp right=16dp           // inset is a layer group
 grid-lines every=8dp from=top       // nested under inset
  grid-lines every=8dp from=left     // also nested under inset, because grid-lines is not a layer group
keyline distance=16dp from=top       // not nested
```

Failing to conform with this syntax may silently result in undefined behavior.

## Spec layers

### `grid-lines`

### `keyline`

### `inset`

### `fill`


[mcue-store]: https://play.google.com/store/apps/details?id=com.actinarium.materialcue&referrer=utm_source%3Dgh-rhythm%26utm_content%3Dwiki