## Parameters stored in patterns

The hinges store the parameters used to generate them within the object properties. Right click
the pattern and select `Object Properties`, and the parameters used are shown in the description. You can use these
values to create further identical patterns.

## Non-rectangular hinges

Patterns can be created with non-rectangular outlines. You use an existing object/path to select the desired
shape.

1. Create the path to generate (eg a Circle). Ensure it's converted to a path (`Path->Object to Path`)
2. With the path selected, run the `Living hinge` tool. The pattern will be generated to fill the bounding box of the selected object.
3. Select both shapes and run `Path->Intersection`
4. The hinge will now be constrained to the shape.
