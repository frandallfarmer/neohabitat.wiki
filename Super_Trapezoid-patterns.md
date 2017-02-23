[The old documentation](https://github.com/frandallfarmer/neohabitat-doc/blob/master/docs/devdocs/objman.pdf) describes super trapezoids on page 100 as "like a regular trapezoid, except that instead of using one of the standard color patterns, it carries its own color/pattern information with it. Additionally, this pattern may be larger and fancier than any of the standard ones, so we can create elaborate textile-like patterns of various sorts." This is essentially correct, but doesn't go into quite enough detail if you need to edit or create those patterns.

The important parameters for defining the pattern are `pattern_x_size`, `pattern_y_size`, `pattern`, and `orientation`. `pattern` is exactly 32 bytes, each holding four 2-bit color values. These are used in English reading order to the width and height specified by `pattern_x_size` and `pattern_y_size`, with extra bytes at the end being ignored.

<table>
<tr><td>00<td>01<td>10<td>11
<tr><td>blue<td>[WILD]<td>black<td>[SKIN]
</table>

[[WILD] is set by `orientation` and [SKIN] can be set by each client independently as documented elsewhere](https://github.com/frandallfarmer/neohabitat/wiki/Notes-on-Setting-Habitat-Patterns-and-Colors). Blue and black are always blue and black.

The pattern is `pattern_x_size` + 1 bytes in width, or four times that many pixels if you prefer to think that way. Similarly, it is `pattern_y_size` + 1 lines tall. The client will tile to cover the available space.