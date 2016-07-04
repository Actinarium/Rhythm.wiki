## Overview

This page documents the syntax of configuration sheets (“Rhythm <abbr title="Domain-specific language">DSL</abbr>”) used for declaring overlays in Rhythm and Material Cue.

> **TL'DR:** [Sample configuration](https://github.com/Actinarium/Rhythm/blob/master/sample/src/main/res/raw/overlay_config)

The doc is up to date with Rhythm 0.9.6 and Material Cue 0.9-early

## Table of contents

* [Configuration syntax](#configuration-syntax)
  * [General rules](#general-rules)
  * [Configuration sheet (Rhythm only)](#configuration-sheet)
  * [Layers](#layers)
    * [Rules](#rules)
    * [Argument types](#argument-types)
  * [Variables](#variables)
    * [Rules](#rules-1)
    * [Magic variables](#magic-variables)
  * [Metadata](#metadata)
* [Spec layers](#spec-layers)
  * [grid-lines](#grid-lines)
  * [keyline](#keyline)
  * [ratio-keyline](#ratio-keyline)
  * [inset](#inset)
  * [fill](#fill)
  * [columns](#columns)
  * [dimensions-label](#dimensions-label)

# Configuration syntax

Rhythm DSL was designed to be human-readable and easy to process by mobile devices. It has familiar syntax that follows simple rules. Although some error reporting is present, not conforming to these rules may silently result in unexpected behavior.

## General rules

1. The configuration is processed line by line, top to bottom.

2. Each declaration (variable, layer etc) must be on a separate line.  
   Declarations cannot be split into multiple lines. Multiple declarations per line are not allowed.

3. Lines starting with `//` are comments; they are ignored.  
   End-of-line comments are not supported.

4. Empty lines are used to separate overlay blocks in a [configuration sheet](#configuration-sheet).  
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

## Configuration sheet

> This section is for Rhythm only

The configuration sheet is a piece of text data (usually a text file in `/src/res/raw` folder) that contains configuration for one or more overlays and [can be inflated](https://github.com/Actinarium/Rhythm#rhythm-core) into `RhythmOverlay` objects.

It has a following structure:

1. Common configuration.  
   Here you can declare global [variables](#variables) that will be shared by all overlays.  
   Comments and empty lines are permitted within this block and will be ignored.
   
   Common configuration block is terminated when an [overlay title](#metadata) or a [layer declaration](#layers) is encountered.

2. Overlay blocks: one or many overlays separated by one or more empty lines.  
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
// This variable will be considered global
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

## Layers

In Rhythm, overlays are composed of one or many layers. A layer (fully called _spec layer_) is a granular piece of overlay that is independently configured and knows how to draw itself into provided bounds. There are also layers that can contain other layers (called _layer groups_) — they control how those contained _(nested)_ layers will be drawn (e.g. [`inset`](#inset) layer group modifies the bounds for nested layers, whereas [`columns`](#columns) layer group draws all its children into each of equally distributed columns).

The granularity of layers is chosen in such way that it allows to combine and reuse them for different purposes, e.g. [`grid-lines`](#grid-lines) only draw horizontal _or_ vertical repeating lines but not the square grid at once. This allows to separately control grid step, as well as keep only horizontal or vertical lines (e.g. for typography grid).

There are a few [spec layers](#spec-layers) available out of the box, but Rhythm also allows creating [custom layers](Extending Rhythm). New layers are added with each update.

The syntax of layer declaration is following:
```
{layer-type} {arg1}={value1} {arg2}={value2} {arg3}={value3}...
```
where `{layer-type}` is one of supported layer types (bundled or custom), and arguments are [specific for each layer](#spec-layers).

### Rules:

1. Layer type and argument-value pairs are separated with one or more spaces.  
   Neither layer type, nor argument name, nor argument value may have spaces.

2. A value can be a literal (e.g. `16dp`, `#FFFFFF`) or a variable reference (e.g. `@distance`) provided that such variable exists and its value can be processed as an expected type.
   > It is also planned to add calculable expressions support in upcoming updates.

3. A value can be omitted — in that case it will be treated as boolean `true` (e.g. `inset no-clip` is identical to `inset no-clip=true`. This is syntactic sugar similar to URL query parameters.  
   Note that this will work only for arguments that accept boolean values.

4. The order of parameters doesn’t matter. Unknown parameters are ignored.  
   If the same parameter is specified multiple times, the value from the last inclusion will be used.

5. However, the order of layers in an overlay matters. Since the configuration is processed top to bottom, layers are also drawn first to last, the next one possibly overdrawing or occluding previous ones.

6. Nested layers must be indented with extra spaces relative to their layer group. The first layer to not have any extra spaces relative to a group terminates it:

    ```
    inset left=16dp right=16dp
     fill
     grid-lines step=8dp from=top
    grid-lines step=8dp from=left
    ```
    — here only fill and horizontal lines will be inset.
   
    ```
    inset left=16dp right=16dp
     grid-lines step=8dp from=top
     inset top=16dp bottom=16dp
      grid-lines step=8dp from=left
    fill
    ```
    — an example of deeper hierarchy, and the `fill` layer terminating both the inner and the outer `inset` group.
    
    Indenting layers relative to non-group layers has no effect:

    ```
    fill
     grid-lines step=8dp from=top
    ```
    — the space before `grid-lines` is ignored.

### Argument types

Different layer arguments accept values of different types (see docs on individual [layers](#spec-layers)). In the docs these types are indicated as follows:

Type | Explanation | Examples
--- | --- | ---
`{dimen}` | Dimension value with units. <br> Supported units are `px`, `dp`, `sp`, `in`, `mm`, `pt`. <br> A number without units will be treated as pixels. | `8dp`, `24sp`, `-1px`, `0`
`{%}` | Percent of parent. <br> **Note:** only integers are supported at the moment. | `50%`, `-25%`
`{edge}` | One of the four screen edges. <br> RTL properties coming later. | `top`, `bottom`, `left`, `right`
`{color}` | Color hex string in either `#AARRGGBB` or `#RRGGBB` format, or one of [the few supported names](http://grepcode.com/file/repository.grepcode.com/java/ext/com.google.android/android/5.1.1_r1/android/graphics/Color.java#Color.0sColorNameMap). Case-insensitive. | `#80FF8800`, `#0088FF`, `white`
`{int}` | Integer number | `1`, `-4`
`{boolean}` | Logical value, used as a flag. Case-insensitive. | `true`, `false`
`{gravity}` | One or more gravity flags identical to `android:gravity` | `top`, `end`, `left|center_vertical`
`{string}` | A sequence of characters, usually used in labels.<br>When in layer declaration, string literal cannot have spaces, however a string with spaces can be assigned to a variable. | `1.618:1`, `Any string`


## Variables

A recent addition to Rhythm and Material Cue is support for variables. Variables are simple key-value pairs with no strict typing that allow to extract some common values used in layer arguments into one place, making the overlays more verbose and easier to adjust.

<table>
<thead>
<tr><th width="50%">Before</th><th width="50%">After</th></tr>
</thead>
<tbody>
<tr><td valign="top">
<pre>
inset left=0 width=16dp
 fill
inset width=72dp
 inset right=0 width=16dp
  fill
  keyline distance=0 from=left outside
inset right=0 width=16dp
 fill
keyline distance=16dp from=left
keyline distance=16dp from=right
keyline distance=72dp from=left
</pre>
</td>
<td valign="top">
<pre>
@edge_margin=16dp
@content_margin=72dp
inset left=0 width=@edge_margin
 fill
inset width=@content_margin
 inset right=0 width=16dp
  fill
  keyline distance=0 from=left outside
inset right=0 width=@edge_margin
 fill
keyline distance=@edge_margin from=left
keyline distance=@edge_margin from=right
keyline distance=@content_margin from=left
</pre>
</td>
</tr>
<tr>
<td>To adjust this overlay for tablets (24/80 instead of 16/72) one would have to update the values all over the configuration</td>
<td>With variables changes are centralized and everything is obvious.</td>
</tr>
</tbody>
</table>

The syntax of variable declaration is:

* `{@name}={value}` — for assigning a literal value
* `{@name}={@other_variable}` — for assigning the value from other variable.  
  In this case the value is copied, and the value of `@other_variable` can be changed with `@name` unaffected.

#### Rules

1. Variable names are always prefixed with `@` and can contain only letters, digits, and underscore `_` symbol.  
   As a general style rule, variables should be named in lowercase with words separated with underscores `_` (e.g. `@secondary`, `@alternative_color`).

2. Everything after the variable name and equals sign till the end of the line will be stored as a value. Spaces are permitted.

3. (Rhythm only) As described in [configuration sheet section](#configuration-sheet), all variables declared before the first layer or title are considered global variables and will be visible from all overlays. Variables declared within individual overlay blocks are local and will be visible in current overlay only.

4. **All local variables must be declared before any layers.**  
   Declaring new variables or changing variable values after at least one layer was declared is unsupported.

5. Local variables can override global variables with the same name.  
   Additionally, local variables can be redefined as long as it all takes place before any layers:
   ```
   @a=10
   @b=@a
   @a=20
   ```
   — at this point `@a=20, @b=10`.

Once the variable is defined, you can use it instead of a layer argument’s value:
```
keyline distance=@name from=left
```

When Rhythm processes a layer, it will resolve the values of all used variables and assign them to respective arguments. **Only at this point type check occurs:** if a value cannot be evaluated as an expected type for given argument, an error is thrown.

### Magic variables

Both Material Cue and Rhythm provide «magic variables» — variables with special names that are treated as implicitly defined layer arguments. Using magic variables you can override default values for any layer arguments (see individual specs).

To be a magic variable, its name must follow the template `@{layer_name}_{argument_name}` where all dashes `-` are replaced with underscores `_`, e.g. `@keyline_color`, `@grid_lines_thickness`, `@ratio_keyline_text_color`. Magic variables can be declared both on global (will set the defaults for all overlays) and local level (will set the default value for current overlay only).

```
@grid_lines_color=#80FFFFFF
grid-lines step=8dp from=top
grid-lines step=8dp from=left
```
— will draw a semi-transparent white grid.

Explicitly defined arguments take precedence over implicit ones:
```
@grid_lines_color=#80FFFFFF
grid-lines step=8dp from=top
grid-lines step=8dp from=left color=red
```
— will draw semi-transparent white vertical lines and red horizontal lines.

If defined, magic variables can be used like any other variables, i.e. in other layers as well:
```
keyline ratio=16:9 text-color=@grid_lines_color
```

As of Rhythm 0.9.6, magic variables are not optimized and therefore experimental. Because of possible performance impact, magic variables are disabled by default and behave like ordinary variables. To enable special treatment of magic variables, call this on your freshly created an inflater instance:

```java
inflater.setMagicVariablesEnabled(true);
```

In Material Cue, as of 0.9, magic variables are fully supported on overlay level and partially on global level (only four colors for now: `@grid_lines_color`, `@keyline_color`, `@ratio_keyline_color`, and `@fill_color`).

## Metadata

Metadata is additional layer data that doesn’t affect its appearance. Metadata lines must start with `#` optionally followed by spaces and then a value. At the moment the only supported metadata is overlay title, and it is declared simply like this:
```
# Overlay title
```

Overlay title is totally optional (except the case described in a do/don’t table [here](#configuration-sheet)), but if it’s defined, **overlay title must be placed before anything else** (variables and layers). If a metadata line is found in the middle of an overlay block, an error will be thrown. Comment lines are permitted before the title because they are simply skipped.

# Spec layers

Below are the layers Rhythm and Material Cue support out of the box. Mandatory parameters are written in **`bold`**. Documentation on creating custom layers will be added [here](Extending Rhythm). All examples have been moved to a separate [examples page](Overlay examples). Additional info can be found in [Javadocs](http://actinarium.github.io/Rhythm/javadoc/rhythm/index.html?com/actinarium/rhythm/layer/package-frame.html) for individual layer classes.

## grid-lines

A layer of horizontal **or** vertical repeating lines, which repeat at a fixed step starting from the specified edge of provided bounds.

#### Usage
**`grid-lines step={dimen} from={edge}`**` color={color} thickness={dimen} limit={int} offset={dimen}`

Parameter | Description | Default
--- | --- | ---
`step` | Step of the grid, must be ≥ 0 | —
`from` | Defines the edge from which grid is drawn and step is calculated.<br>Values `top` and `bottom` will result in horizontal lines, whereas `left` and `right` will result in vertical lines. | —
`color` | Grid lines color | ![](http://actinarium.github.io/Rhythm/assets/grid-color-2.png) #800091EA
`thickness` | Grid lines thickness, must be > 0 | `1px`
`limit` | The maximum number of steps from the `edge` to outline. <br> E.g. for `from=bottom limit=4`, this layer will draw four lines enclosing 4 cells in the bottom of the screen. | No limit (`Integer.MAX_VALUE`)
`offset` | Additional grid offset, positive or negative | `0`

**Important!** By default, grids are drawn _below_ (horizontal) or _to the right_ (vertical) of the `(step * i)`-th pixel, regardless of `thickness`, or whether they are left- or right-, top- or bottom-aligned:

![Top left](http://actinarium.github.io/Rhythm/assets/grid_top_left.png) ![Bottom right](http://actinarium.github.io/Rhythm/assets/grid_bottom_right.png)

Keep this in mind when aligning views. If you want it other way around, you can apply negative `offset` with value equal to grid thickness.

## keyline

A single accentuated line at the specified distance from the specified edge of provided bounds.

#### Usage
**`keyline distance={dimen} from={edge}`**` color={color} thickness={dimen} outside={boolean}`

Parameter | Description | Default
--- | --- | ---
`distance` | Distance from the specified edge, can be negative | —
`from` | Defines the edge that this keyline is anchored to. <br> Values `top` and `bottom` will result in horizontal keyline, whereas `left` and `right` will result in vertical keyline. | —
`color` | Keyline color | ![](http://actinarium.github.io/Rhythm/assets/grid-color.png) #60F50057
`thickness` | Keyline thickness, must be > 0 | `2px`
`outside` | Specify this flag for the keyline to face away from the edge. <br> Simply writing `outside` is identical to `outside=true`. | `false`

**Important!** By default, keylines are drawn towards its `edge` regardless of thickness (e.g. a `distance=8dp from=left thickness=4dp` keyline will occupy the 4..8 dip rectangle), so that they touch the elements that need to be aligned. 
If you need an outside-facing keyline, use `outside` flag.

## ratio-keyline

A single horizontal keyline whose distance from the top depends on the width of current bounds and given aspect ratio (see [design spec on ratio keylines](http://www.google.com/design/spec/layout/metrics-keylines.html#metrics-keylines-ratio-keylines)). Displays the label in the bottom right corner of the enclosed rectangle.

**Note:** at the moment it's an experimental feature, meaning its behavior, appearance, and parameters may change. As of now, the keyline label has is always 12dp high, 24dp wide, and has 10dp font that shrinks if not fitting.

#### Usage
**`ratio-keyline ratio={int}:{int}`**` text={string} color={color} text-color={color} thickness={dimen}`

Parameter | Description | Default
--- | --- | ---
`ratio` | Aspect ratio in form of two integer terms `{x}:{y}`, e.g. `16:9` | —
`text` | Custom text to display, e.g. `1.618:1` for a `1618:1000` keyline.<br>If not specified, the label will display `ratio` value. | Ratio value
`thickness` | Keyline thickness | `2px`
`color` | Keyline and label fill color | ![](http://actinarium.github.io/Rhythm/assets/ratio-color.png) #B03F51B5
`text-color` | Label text color | ![](http://actinarium.github.io/Rhythm/assets/ratio-text-color.png) #C0FFFFFF

**Heads up!** Some apps also include status bar height when calculating aspect ratio for image headers. To account for that, you may either nest your keylines within an `inset top=-24dp` layer, or enable "Extend over status bar" option in Settings.

## inset

A layer group that insets the bounds for nested layers. Used to set margins for other layers, often combined with `fill` to draw solid rectangles. Clips and translates nested layers unless specified otherwise.

#### Usage
**`inset`**` no-clip|clip-only left={dimen|%} right={dimen|%} top={dimen|%} bottom={dimen|%} width={dimen|%} height={dimen|%}`

Parameter | Description | Default
--- | --- | ---
`left` | Inset distance from the left, absolute or as percent of parent | `0` <br> (unspecified)
`right` | Inset distance from the right | `0` <br> (unspecified)
`top` | From the top | `0` <br> (unspecified)
`bottom` | The bottom | `0` <br> (unspecified)
`width` | Desired width, absolute or as percent of parent | unspecified
`height` | Desired height, absolute or as percent of parent | unspecified 
`no-clip` | Specify this flag to prevent clipping of child views. May be convenient for nesting several `inset`s with negative dimensions within one another. | `false` 
`clip-only` | Specify this flag to prevent translating the `(0, 0)` coordinate and propagate the original bounds to child layers while clipping the result. <br> **Note:** use either `no-clip` or `clip-only`. | `false`

**Important!** If `width` or `height` are specified, they take priority over inset dimensions.  
If `width` and `right` are explicitly specified (even if `right` is `0`) and `left` is not, inset "floats" to the right, otherwise if `left` and `width` are present, `right` is ignored.  
Same for height: if `height` and `bottom` are explicitly specified, `top` is determined from those, otherwise if `height` and `top` are present, `bottom` is ignored.

## fill

Fills current bounds with solid color. Usually nested within inset.

#### Usage
**`fill`**` color={color}`

Parameter | Description | Default
--- | --- | ---
`color` | Solid fill color, usually translucent | ![](http://actinarium.github.io/Rhythm/assets/fill-color.png) #400091EA

## columns

A layer group that divides provided bounds into equally wide areas (columns) and then draws nested layers in each column.

#### Usage
**`columns count={int}`**

Parameter | Description | Default
--- | --- | ---
`count` | Number of columns to divide provided bounds into. Must be > 0 | —

**Important!** The `columns` layer was introduced with simplicity and versatility in mind. It **does not** have a notion of margins and gutters itself — all it does is dividing provided bounds equally into a number of areas and repeating the drawing in each. For example:

<table>
<tbody>
<tr><td>
<pre>
columns count=3
 inset left=0 width=8dp
  fill color=magenta
 inset right=0 width=8dp
  fill color=cyan
</pre>
</td>
<td>
<img src="http://actinarium.github.io/Rhythm/assets/thumb-11.png" width="264" alt="Columns example" />
</td>
</tr>
</tbody>
</table>

However, with this in mind it is easy to configure a [Responsive UI grid](https://material.google.com/layout/responsive-ui.html#responsive-ui-grid) overlay with required margins and gutters:

<table>
<tbody>
<tr><td>
<pre>
@count=4
@margin=8dp
@gutter=8dp
@minus_gutter=-8dp
// Position the columns
inset left=@margin right=@margin
 inset left=@minus_gutter
  // Draw each gutter
  columns count=@count
   inset left=0 width=@gutter
    fill
// And draw margins on the sides
inset left=0 width=@margin
 fill
inset right=0 width=@margin
 fill
</pre>
</td>
<td>
<img src="http://actinarium.github.io/Rhythm/assets/thumb-12.png" width="264" alt="Responsive UI grid example" />
</td>
</tr>
</tbody>
</table>

## dimensions-label

> Disabled in Material Cue
>
> Experimental and discouraged to use as of 0.9.6

Draws a text label that displays dimensions of the current bounds, either in raw pixels or divided by a provided factor to convert pixels to something else (usually dp). Useful for inspecting view dimensions at a glance.

**Note:** at the moment it's an experimental feature, meaning its behavior, appearance, and parameters may (and will) change. There is still decision-making ongoing about this layer; it was originally introduced in the first release of Rhythm and was not hidden until finalized simply because of its insignificant impact.

#### Usage
**`dimensions-label`**` gravity={gravity} color={color} text-color={color} text-size={dimen}`

[mcue-store]: https://play.google.com/store/apps/details?id=com.actinarium.materialcue&referrer=utm_source%3Dgh-rhythm%26utm_content%3Dwiki