## Overview

This page documents the syntax of configuration sheets (“Rhythm <abbr title="Domain-specific language">DSL</abbr>”) used for declaring overlays in Rhythm and Material Cue.

> **TL'DR:** [Sample configuration](https://github.com/Actinarium/Rhythm/blob/master/sample/src/main/res/raw/overlay_config)

The doc is up to date with Rhythm 0.9.6 and Material Cue 0.9-early

## Table of contents

* [Configuration syntax](#configuration-syntax)
  * [General rules](#general-rules)
  * [Configuration sheet (Rhythm only)](#configuration-sheet)
  * [Layers](#layers)
  * [Variables](#variables)
    * [Magic variables](#magic-variables)
  * [Metadata](#metadata)
* [Parameter types](#parameter-types)
* [Spec layers](#spec-layers)
  * [grid-lines](#grid-lines)
  * [keyline](#keyline)
  * [ratio-keyline](#ratio-keyline)
  * [inset](#inset)
  * [fill](#fill)
  * [columns](#columns)

## Configuration syntax

Rhythm DSL was designed to be human-readable and easy to process by mobile devices. It has familiar syntax that follows simple rules. Although some error reporting is present, not conforming to these rules may silently result in unexpected behavior.

### General rules

1. The configuration is processed line by line, top to bottom.
   
2. Each declaration (variable, layer etc) must be on a separate line.  
   Multiple declarations per line are not allowed.
   
3. Lines starting with `//` are comments; they are ignored.  
   End-of-line comments are not supported.

4. Empty lines are used to separate overlay  blocks in a [configuration sheet](#configuration-sheet).
   Within individually inflated overlays (e.g. in Material Cue) empty lines have no special meaning and will be ignored.  
   
5. Lines starting with `@` are evaluated as [variable declarations](#variables).

6. Lines starting with `#` are evaluated as [metadata](#metadata) (specifically, overlay title).

7. Otherwise the line will be evaluated as a [layer declaration](#layers).

Example:
```
// This is a comment
# Sample layer
@margin=16dp
keyline distance=@margin from=left
keyline distance=@margin from=right
```

### Configuration sheet

> This section is for Rhythm only

The configuration sheet is a piece of text data (usually a text file in `/src/res/raw` folder) that contains configuration for one or more overlays and [can be inflated](https://github.com/Actinarium/Rhythm#rhythm-core) into `RhythmOverlay` objects.

It has a following structure:

1. Common configuration.  
   Here you can declare global [variables](#variables), which will be shared by all overlays.  
   Comments and empty lines are permitted within this block and will be ignored.
   
   Common configuration block is terminated when an [overlay title](#metadata) or a [layer declaration](#layers) is encountered.

2. Overlay blocks: one or many overlays separated by at least one empty line.  
   Each overlay block must have at least one [layer declaration](#layers). There can also be a [title](#metadata) and [local variables](#variables) that take effect only for this overlay. Obviously, you cannot put an empty line within an overlay block, as it will split the block in two.

**Don't start the first overlay block with variable declaration.** As said before, everything before the first title or layer declaration is attributed to common configuration, therefore this variable will be treated as global. If you want to use local variables in the first overlay block, you should first specify a title (possibly an empty one):



<table>
<thead>
<tr><th>Don’t</th><th>Do</th></tr>
</thead>
<tbody>
<tr><td>
<pre>
// First overlay in the sheet
// This variable will be evaluated as global
@step=8dp
grid-lines step=@step from=top
grid-lines step=@step from=left

// Second overlay in the sheet
@margin=16dp
keyline distance=@margin from=left
keyline distance=@margin from=right
</pre>
</td>
<td>
<pre>
// First overlay in the sheet. Note the empty title
#
@step=8dp
grid-lines step=@step from=top
grid-lines step=@step from=left

// Second overlay in the sheet
@margin=16dp
keyline distance=@margin from=left
keyline distance=@margin from=right
</pre>
</td>
</tr>
</tbody>
</table>


### Layers

// todo

### Variables

// todo

#### Magic variables

// todo

### Metadata

// todo

---
> Updating doc in progress
---

## Configuration syntax

In Material Cue, overlays are composed of **[spec layers](#spec-layers)** and can be configured using a simple [domain-specific language](https://en.wikipedia.org/wiki/Domain-specific_language) (DSL) that follows these rules:

1. Each spec layer is configured on a separate line.  
There must be no empty lines within one overlay config.  
Layer order matters: they are drawn in the order from the first line to the last, overdrawing and possibly occluding previously drawn layers.

2. The syntax of each line is as follows:  
`{layer-type} {param1}={value1} {param2}={value2} {param3}={value3} ...`  
where `{layer-type}` is one of supported spec layers, and `{param}`s are specific for each layer type.  
The order of parameters doesn't matter. Unknown parameters are ignored.

3. There must be no spaces within `{param}={value}` pair.  
Pairs must be separated with at least one space.

4. Sometimes param value can be omitted — in this case, `{param}` is identical to `{param}=true`.  
This can be used as a shorthand for boolean parameters that are `false` by default.

5. Nested layers must be indented with spaces relative to their **layer groups**.  
At the moment the only layer group is `inset`.  
Example:  
```
inset left=16dp right=16dp           // inset is a layer group
 grid-lines every=8dp from=top       // nested under inset
 keyline distance=16dp from=bottom   // so is this one
  grid-lines every=8dp from=left     // and so is this one, because keyline is not a layer group
keyline distance=16dp from=top       // not nested - inset's sibling
```

Failing to conform with these rules may silently result in undefined behavior.

## Parameter types

Here are parameter value types as they're used throughout this documentation

Type | Explanation | Examples
--- | --- | ---
`{dimen}` | Dimension value with units. <br> Supported units are `px`, `dp`, `sp`, `in`, `mm`, `pt`. <br> A number without units will be treated as pixels. | `8dp`, `24sp`, `1px`, `0`
`{%}` | Percent of parent. <br> **Note:** only integers at the moment; support for floats coming soon. | `50%`, `25%`
`{edge}` | One of the four screen edges. <br> **Note:** RTL support coming soon. | `top`, `bottom`, `left`, `right`
`{color}` | Color hex string in either `#AARRGGBB` or `#RRGGBB` format, or one of [the few supported names](http://grepcode.com/file/repository.grepcode.com/java/ext/com.google.android/android/5.1.1_r1/android/graphics/Color.java#Color.0sColorNameMap). | `#80FF8800`, `#0088FF`, `white`
`{int}` | Integer number | `1`, `4`
`{float}` | Floating-point number in decimal notation | `1.618`, `2`, `.5`
`{boolean}` | Logical value, a "checkbox". | `true`, `false`

## Spec layers

Below are currently supported spec layers and their parameters. Mandatory parameters are written in **`bold`**. For most layers default colors are configured globally via settings.

### `grid-lines`
[[/blob/master/images/rhythm_yes.svg|alt=Works in Rhythm]][[/blob/master/images/mcue_yes.svg|alt=Works in Material Cue]]

A layer of horizontal **or** vertical repeating lines, which repeat at a fixed step starting from the specified edge.

Parameter | Value | Default | Explanation
--- | --- | --- | ---
**`step`** | `{dimen}` | — | Step of the grid
**`from`** | `{edge}` | — | Defines the edge from which grid is drawn and step is calculated.<br>Values `top` and `bottom` will result in horizontal lines, whereas `left` and `right` will result in vertical lines.
`color` | `{color}` | default grid color | Grid lines color
`thickness` | `{dimen}` | `1px` | Grid lines thickness
`limit` | `{number}` | No limit | The maximum number of steps from the `edge` to outline. <br> E.g. for `from=bottom limit=4`, this layer will draw four lines enclosing 4 cells in the bottom of the screen.
`offset` | `{dimen}` | `0` | Additional grid offset, positive or negative

**Heads up!** By default, grids are drawn _below_ (horizontal) or _to the right_ (vertical) of the `(step * i)`-th pixel, regardless of `thickness`, or whether they are left- or right-, top- or bottom-aligned:

![Top left](http://actinarium.github.io/Rhythm/assets/grid_top_left.png) ![Bottom right](http://actinarium.github.io/Rhythm/assets/grid_bottom_right.png)

Keep this in mind when aligning views. If you want it other way around, you can apply negative `offset` with value equal to grid thickness.

#### Examples

<table><tbody>
<tr>
<td>Typography grid</td>
<td>
<code>grid-lines step=4dp from=top</code>
</td>
<td><img src="http://actinarium.github.io/Rhythm/assets/thumb-grid-typography.png" /></td>
</tr>
<tr>
<td>Standard grid</td>
<td>
<pre>
grid-lines step=8dp from=top
grid-lines step=8dp from=left
</pre>
</td>
<td><img src="http://actinarium.github.io/Rhythm/assets/thumb-grid-simple.png" /></td>
</tr>
<tr>
<td>16dp-wide «zebra» stripes</td>
<td>
<pre>
grid-lines step=32dp from=left thickness=16dp color=black
grid-lines step=32dp from=left thickness=16dp color=lightgray offset=16dp 
</pre>
</td>
<td><img src="http://actinarium.github.io/Rhythm/assets/thumb-grid-zebra.png" /></td>
</tr>
<tr>
<td>4 lines on each side</td>
<td>
<pre>
grid-lines step=8dp from=left limit=4
grid-lines step=8dp from=right limit=4
</pre>
</td>
<td><img src="http://actinarium.github.io/Rhythm/assets/thumb-grid-limit.png" /></td>
</tr>
</tbody></table>

### `keyline`

A single accentuated line at the specified distance from the specified edge.

Parameter | Value | Default | Explanation
--- | --- | --- | ---
**`distance`** | `{dimen}` | — | Distance from the specified edge
**`from`** | `{edge}` | — | Defines the edge that this keyline is anchored to. <br> Values `top` and `bottom` will result in horizontal keyline, whereas `left` and `right` will result in vertical keyline.
`color` | `{color}` | default keyline color | Keyline color
`thickness` | `{dimen}` | `1dp` | Keyline thickness
`outside` | `{boolean}` | `false` | Specify this flag for the keyline to face away from the edge. <br> You can simply write `outside` without value

**Heads up!** By default, keylines are drawn towards its `edge` regardless of thickness (e.g. a `distance=8dp from=left thickness=4dp` keyline will occupy the 4..8 dip rectangle), so that they touch the elements that need to be aligned. 
If you need an outside-facing keyline, add `outside` param to the config

#### Examples

<table><tbody>
<tr>
<td>Standard keylines (mobile)</td>
<td>
<pre>
keyline distance=16dp from=left
keyline distance=72dp from=left
keyline distance=16dp from=right
</pre>
</td>
<td><img src="http://actinarium.github.io/Rhythm/assets/thumb-keyline-simple.png" /></td>
</tr>
<tr>
<td>Thick keyline a-la avatar margin</td>
<td>
<pre>
keyline distance=56dp from=left color=#4000FFFF thickness=16dp outside
</pre>
(identical to <code>keyline distance=72dp from=left color=#4000FFFF thickness=16dp</code> without <code>outside</code> flag)
</td>
<td><img src="http://actinarium.github.io/Rhythm/assets/thumb-keyline-thick.png" /></td>
</tr>
</tbody></table>

### `ratio-keyline`

A single horizontal keyline whose distance from the top is calculated from the width of current bounds and given aspect ratio (see [design spec on ratio keylines](http://www.google.com/design/spec/layout/metrics-keylines.html#metrics-keylines-ratio-keylines)). Displays the label in the bottom right corner of the enclosed rectangle.

**Note:** at the moment it's an experimental feature, meaning its behavior, appearance, and parameters will change. Use with caution in custom overlays.

As of now, the keyline label has is always 12dp high, 24dp wide, has 10dp font that shrinks if not fitting, and is always **within** the enclosed rectangle, i.e. overdrawing its bottom edge.

Parameter | Value | Default | Explanation
--- | --- | --- | ---
**`ratio`** | `{int}:{int}` | — | Aspect ratio in form of `{x}:{y}`, e.g. `16:9`
`thickness` | `{dimen}` | `1dp` | Keyline thickness
`color` | `{color}` | default ratio keyline color | Keyline and label fill color
`text-color` | `{color}` | `#C0FFFFFF` | Label text color
~~`text-size`~~ | ~~`{dimen}`~~ | ~~`12sp`~~ | ~~Label text size~~

**Heads up!** Some apps also include status bar height when calculating aspect ratio for image headers. To account for that, you may either nest your keylines within an `inset top=-24dp` layer, or enable "Extend over status bar" option in Settings.

#### Examples

Ratio keylines almost like [here](http://material-design.storage.googleapis.com/publish/material_v_4/material_ext_publish/0B6Okdz75tqQsS1RKNFQtdy1sYkU/layout_metrics_ratiokeylines2.png):
```
ratio-keyline ratio=3:2
ratio-keyline ratio=1:1 color=#3F51B5 text-color=white
```

### `inset`

A layer-group that insets the bounds for nested layers. Used to set margins for grid lines, often combined with `fill` to draw solid rectangles.  
Clips and translates nested layers unless specified otherwise.

Parameter | Value | Default | Explanation
--- | --- | --- | ---
`left` | `{dimen}`<br>`{%}` | `0` <br> (unspecified) | Inset distance from the left, absolute or as percent of parent
`right` | `{dimen}`<br>`{%}` | `0` <br> (unspecified) | Inset distance from the right
`top` | `{dimen}`<br>`{%}` | `0` <br> (unspecified) | From the top
`bottom` | `{dimen}`<br>`{%}` | `0` <br> (unspecified) | The bottom
`width` | `{dimen}`<br>`{%}` | unspecified | Desired width, absolute or as percent of parent
`height` | `{dimen}`<br>`{%}` | unspecified | Desired height, absolute or as percent of parent
`no-clip` | `{boolean}` | `false` | Specify this flag to prevent clipping of child views. May be convenient for nesting several `inset`s with negative dimensions within one another.
`clip-only` | `{boolean}` | `false` | Specify this flag to prevent translating the `(0, 0)` coordinate and propagate the original bounds to child layers while clipping the result. <br> **Note:** use either `no-clip` or `clip-only`.

**Heads up!** If `width` or `height` are specified, they take priority over inset dimensions.  
If `width` and `right` are explicitly specified (even if `right` is `0`) and `left` is not, inset "floats" to the right, otherwise if `left` and `width` are present, `right` is ignored.  
Same for height: if `height` and `bottom` are explicitly specified, `top` is determined from those, otherwise if `height` and `top` are present, `bottom` is ignored.

#### Examples

56-to-72 dip region (Avatar margin)
```
inset left=56dp width=16dp
 fill
```

8 dip card margins (left and right)
```
inset width=8dp
 fill
inset right=0 width=8dp
 fill
```

16 dip wide gutter in the center
```
inset left=50% no-clip
 inset left=-8dp width=16dp
  fill
```

### `fill`

Fills current bounds with solid color. Usually nested within inset.

Parameter | Value | Default | Explanation
--- | --- | --- | ---
`color` | `{color}` | default fill color | Solid fill color, usually translucent

### `columns`

[mcue-store]: https://play.google.com/store/apps/details?id=com.actinarium.materialcue&referrer=utm_source%3Dgh-rhythm%26utm_content%3Dwiki