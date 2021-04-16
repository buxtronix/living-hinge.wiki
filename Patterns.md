## Patterns

This page describes the patterns that are available in the extension.

Each pattern has a number of parameters that can be used to tune the shape and dimensions.

Parameters that are common to all patterns are:

| Parameter | Description |
|-----------|-------------|
| Length of elements | The horizontal spacing of each pattern element's center. End lines are half this length. |
| Vertical element spacing | The vertical interval between each row of pattern elements. |

The parameters above are approximate - the values will be rounded up or down to ensure a
whole number of elements fills the provided width and height. 

The following patterns are available in the extension:

### Available patterns
#### Straight lattice

![Straight lattice](https://raw.githubusercontent.com/buxtronix/living-hinge/master/images/straight-lattice.png)

Horizontal rectangles across the material are a great general purpose pattern with
great flexibility and low rigidity.

The following specific parameter is available:

| Parameter | Description |
|-----------|-------------|
| Element height | Height of each element. If <0.1 then single dimension lines are rendered. |

#### Diamond lattice

![Diamond lattice](https://raw.githubusercontent.com/buxtronix/living-hinge/master/images/diamond-lattice.png)

Flattened diamond patterns are moderately flexible though quite fragile. They allow some
compression down the pattern. The holes allow them to be seen through, making them
suitable for e.g lampshades.

The following specific parameter is available:

| Parameter | Description |
|-----------|-------------|
| Element curve | Curvature of the elements and corners. Zero provides straight sides and sharp corners. Negative values render concave sides. Positive values render a convex shape. |

#### Cross lattice

![Cross lattice](https://raw.githubusercontent.com/buxtronix/living-hinge/master/images/cross-lattice.png)

This pattern is moderately flexible with good spring and also allows some torsion (twisting) movement.

No specific parameters are available.

#### Wavy lattice

![Wavy lattice](https://raw.githubusercontent.com/buxtronix/living-hinge/master/images/wavy-lattice.png)

This pattern is very flexible along the lines.

No specific parameters are available.

## Contributions

Contributions and PRs for new patterns or improvements to existing ones are welcome.
