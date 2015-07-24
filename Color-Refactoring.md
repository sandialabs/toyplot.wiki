# Overview

We need to refine the way users specify colors, to simplify the public API and eliminate inconsistencies.  The challenge is to handle all of the ways in which a user might want to specify global / per-series / per-datum colors, while avoiding potential ambiguities.

## API Changes Part 1

To begin we will allow users to specify values/colormaps/palettes using tuples.  This slightly simplifies user code, makes conceptual sense, and greatly simplifies the public API. So instead of

````
toyplot.plot(x, y, color=pressure, palette=toyplot.color.brewer("BlueRed"))
toyplot.plot(x, y, color=pressure, palette=toyplot.color.LinearMap(min=0, max=10)))
````

we will use

````
toyplot.plot(x, y, color=(pressure, toyplot.color.brewer("BlueRed")))
toyplot.plot(x, y, color=(pressure, toyplot.color.LinearMap(min=0, max=10)))
````

The set of allowed tuples will include:

* (values) - map values with the default colormap (implemented in master).
* (values, colormap) - map values with the given colormap (implemented in master).
* (values, palette) - map values with a linear colormap and the given palette (implemented in master).

Separate parameters for palettes and colormaps will be removed from master following the upcoming 0.7.0 release.

We may wish to explore some additional options:

* (colormap) - Use the colormap to map an implicit range [0, N).
    * What should the range be?  Series?  Datums?  What if there's only one series?
* (palette) - Use the palette with a linear colormap to map an implicit range [0, N).
    * What should the range be?  Series?  Datums?  What if there's only one series?

## API Changes Part 2

The second round of changes will be to cleanup / consolidate / simplify the set of colors that can be specified for each mark.  In the following list, each mark has an "intrinsic" set of colors that *could* be controlled by the user.  Then there is the "current" set of parameters that are actually available, including color values and styles that can control color.  The goal of this refactoring is to determine a "revised" set of parameters that is expressive, consistent, and flexible:

* bars
    * Intrinsic: bar fill, bar stroke.
    * Current: fill, colormap, palette, style.
    * Revised:
* fill
    * Intrinsic: region fill, region stroke.
    * Current: fill, colormap, palette, style.
    * Revised:
* graph
    * Intrinsic: vertex marker fill, vertex marker stroke, vertex marker label fill, vertex marker label stroke, edge stroke.
    * Current: vertex_color, vertex_colormap, vertex_palette, fill, fill_colormap, fill_palette, edge_color, edge_colormap, edge_palette, edge_style, mstyle, mlstyle.
    * Revised:
* hlines
    * Intrinsic: line stroke.
    * Current: stroke, colormap, palette, style.
    * Revised:
* matrix
    * Intrinsic: cell fill.
    * Current: matrix, colormap, palette.
    * Revised:
* plot
    * Intrinsic: marker fill, marker stroke, marker label fill, marker label stroke, line stroke.
    * Current: color, colormap, palette, fill, fill_colormap, fill_palette, style, mstyle, mlstyle.
    * Revised:
* rect
    * Intrinsic: rectangle fill, rectangle stroke.
    * Current: fill, colormap, palette, style.
    * Revised:
* scatterplot
    * Intrinsic: marker fill, marker stroke, marker label fill, marker label stroke.
    * Current: color, colormap, palette, fill, fill_colormap, fill_palette, style, mstyle, mlstyle.
    * Revised:
* text
    * Intrinsic: text fill, text stroke.
    * Current: fill, colormap, palette, style.
    * Revised:
* vlines 
    * Intrinsic: line stroke.
    * Current: stroke, colormap, palette, style.
    * Revised: