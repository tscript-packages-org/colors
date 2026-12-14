# colors

Named colors for the Tscript canvas: the 148 named colors of CSS, and functions to make, mix and
use colors.

```
from colors import TOMATO, NAVY, WHITE, fill, background, mix, withAlpha;

background(WHITE);
fill(TOMATO);
canvas.fillRect(20, 20, 200, 100);
fill(mix(TOMATO, NAVY, 0.5));          # halfway between both
canvas.fillRect(60, 60, 200, 100);
fill(withAlpha(NAVY, 0.3));            # see-through
canvas.fillCircle(200, 120, 60);
```

## Install

In the `tscript.toml` of your project:

```toml
[dependencies]
colors = "0.1"
```

Then run `tscript install` (see [packages](https://github.com/Leko1705/Tscript/blob/main/hotwo/packages.md)).

colors needs a Tscript newer than 0.2.0: older versions can not load a module with more than 128
globals and stop with an internal error when it is imported.

## Colors

A color is an Array `[red, green, blue]` with values from 0 to 1, as the canvas takes them, or
`[red, green, blue, alpha]` with an opacity (alpha) from 0 (invisible) to 1. So a color works
everywhere a color is taken as three numbers:

```
canvas.setFillColor(TOMATO[0], TOMATO[1], TOMATO[2]);
fill(TOMATO);                          # the same
```

The named colors are constants in upper case, grouped by family in
[`src/colors/__init__.tscript`](src/colors/__init__.tscript):

| Family | Colors |
|---|---|
| Reds | `INDIAN_RED`, `LIGHT_CORAL`, `SALMON`, `DARK_SALMON`, `LIGHT_SALMON`, `CRIMSON`, `RED`, `FIRE_BRICK`, `DARK_RED` |
| Pinks | `PINK`, `LIGHT_PINK`, `HOT_PINK`, `DEEP_PINK`, `MEDIUM_VIOLET_RED`, `PALE_VIOLET_RED` |
| Oranges | `CORAL`, `TOMATO`, `ORANGE_RED`, `DARK_ORANGE`, `ORANGE` |
| Yellows | `GOLD`, `YELLOW`, `LIGHT_YELLOW`, `LEMON_CHIFFON`, `LIGHT_GOLDENROD_YELLOW`, `PAPAYA_WHIP`, `MOCCASIN`, `PEACH_PUFF`, `PALE_GOLDENROD`, `KHAKI`, `DARK_KHAKI` |
| Purples | `LAVENDER`, `THISTLE`, `PLUM`, `VIOLET`, `ORCHID`, `FUCHSIA`, `MAGENTA`, `MEDIUM_ORCHID`, `MEDIUM_PURPLE`, `REBECCA_PURPLE`, `BLUE_VIOLET`, `DARK_VIOLET`, `DARK_ORCHID`, `DARK_MAGENTA`, `PURPLE`, `INDIGO`, `SLATE_BLUE`, `DARK_SLATE_BLUE`, `MEDIUM_SLATE_BLUE` |
| Greens | `GREEN_YELLOW`, `CHARTREUSE`, `LAWN_GREEN`, `LIME`, `LIME_GREEN`, `PALE_GREEN`, `LIGHT_GREEN`, `MEDIUM_SPRING_GREEN`, `SPRING_GREEN`, `MEDIUM_SEA_GREEN`, `SEA_GREEN`, `FOREST_GREEN`, `GREEN`, `DARK_GREEN`, `YELLOW_GREEN`, `OLIVE_DRAB`, `OLIVE`, `DARK_OLIVE_GREEN`, `MEDIUM_AQUAMARINE`, `DARK_SEA_GREEN`, `LIGHT_SEA_GREEN`, `DARK_CYAN`, `TEAL` |
| Blues | `AQUA`, `CYAN`, `LIGHT_CYAN`, `PALE_TURQUOISE`, `AQUAMARINE`, `TURQUOISE`, `MEDIUM_TURQUOISE`, `DARK_TURQUOISE`, `CADET_BLUE`, `STEEL_BLUE`, `LIGHT_STEEL_BLUE`, `POWDER_BLUE`, `LIGHT_BLUE`, `SKY_BLUE`, `LIGHT_SKY_BLUE`, `DEEP_SKY_BLUE`, `DODGER_BLUE`, `CORNFLOWER_BLUE`, `ROYAL_BLUE`, `BLUE`, `MEDIUM_BLUE`, `DARK_BLUE`, `NAVY`, `MIDNIGHT_BLUE` |
| Browns | `CORNSILK`, `BLANCHED_ALMOND`, `BISQUE`, `NAVAJO_WHITE`, `WHEAT`, `BURLY_WOOD`, `TAN`, `ROSY_BROWN`, `SANDY_BROWN`, `GOLDENROD`, `DARK_GOLDENROD`, `PERU`, `CHOCOLATE`, `SADDLE_BROWN`, `SIENNA`, `BROWN`, `MAROON` |
| Whites | `WHITE`, `SNOW`, `HONEYDEW`, `MINT_CREAM`, `AZURE`, `ALICE_BLUE`, `GHOST_WHITE`, `WHITE_SMOKE`, `SEASHELL`, `BEIGE`, `OLD_LACE`, `FLORAL_WHITE`, `IVORY`, `ANTIQUE_WHITE`, `LINEN`, `LAVENDER_BLUSH`, `MISTY_ROSE` |
| Grays | `GAINSBORO`, `LIGHT_GRAY`, `SILVER`, `DARK_GRAY`, `GRAY`, `DIM_GRAY`, `LIGHT_SLATE_GRAY`, `SLATE_GRAY`, `DARK_SLATE_GRAY`, `BLACK` |

The grays can also be spelled with `GREY` (`DARK_SLATE_GREY`), and `TRANSPARENT` is
`[0, 0, 0, 0]`. [`examples/swatches`](examples/swatches) shows them all.

The constants are Arrays, which can be changed: copy a color before changing it
(`var c = Array(RED); c[0] = 0.5;`). The functions return new colors and never change their arguments.

## Functions

| Function | Returns |
|---|---|
| `rgb(r, g, b)` | the color of values from 0 to 255: `rgb(255, 165, 0)` is `ORANGE` |
| `rgba(r, g, b, alpha)` | the same with an alpha from 0 to 1 |
| `hex(code)` | the color of a hex code: `"#ff8800"`, `"#f80"`, `"#ff880080"`, `"#f808"` |
| `hsl(hue, saturation, lightness)` | the color of a hue from 0 to 360 (0 red, 120 green, 240 blue), saturation and lightness from 0 to 1 |
| `gray(brightness)` | the gray from 0 (black) to 1 (white) |
| `named(name)` | the color of a name in any spelling (`"dark slate gray"`, `"DARK_SLATE_GRAY"`, `"darkslategray"`) or a hex code |
| `names()` | the names of all colors, as `named` takes them |
| `mix(a, b, t=0.5)` | the color between `a` (`t` = 0) and `b` (`t` = 1) |
| `lighter(color, amount=0.25)`, `darker(color, amount=0.25)` | the color mixed with white or black |
| `inverted(color)` | the opposite color |
| `grayscale(color)` | the gray of the same brightness |
| `withAlpha(color, alpha)` | the color with the alpha |
| `alphaOf(color)` | its alpha (1 if it has none) |
| `brightness(color)` | its brightness from 0 to 1, as the eye sees it |
| `isDark(color)` | whether white text is easier to read on it than black text |
| `toHex(color)` | its hex code: `toHex(TOMATO)` is `"#ff6347"` |

And for the canvas:

| Function | Does |
|---|---|
| `fill(color)` | sets the fill color: `canvas.setFillColor(...)` |
| `line(color)` | sets the line color: `canvas.setLineColor(...)` |
| `background(color)` | fills the whole canvas with the color |

### With easel

[easel](https://github.com/tscript-packages-org/easel) takes colors as three numbers:

```
from colors import TOMATO;
from easel.shapes import Circle;

var ball = Circle(100, 100, 20, TOMATO[0], TOMATO[1], TOMATO[2]);
ball.setColor(TOMATO[0], TOMATO[1], TOMATO[2]);
```

## License

[MIT](LICENSE)
