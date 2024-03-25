# Welcome to TheHouseOfPhi wiki!

## References

[Github Docs](https://docs.github.com/en)

[ascimath](http://asciimath.org/)

[ascimath converter](https://www1.chapman.edu/~jipsen/mathml/asciimatheditor.xml)

[MathJax Documentation](https://docs.mathjax.org/en/latest/)

[Using SVG to Draw Scalable Graphics](https://brainbell.com/tutorials/XML/TOC_Using_SVG_To_Draw_Scalable_Graphics.htm)

[SVG Tutorial](https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial)

[Making Arrows in SVG](http://thenewcode.com/1068/Making-Arrows-in-SVG)

[flip svg coordinate system](https://stackoverflow.com/questions/3846015/flip-svg-coordinate-system)

## website structure
    *  index.html: This file will contains homepage content; the text and images that people see when they first go to the site.
    *  /images folder: This folder contains all the images used on the site.
    *  /styles folder: This folder contains the CSS code used to style the site content (for example, setting text and background colors).
    *  /scripts folder: This folder contains all the JavaScript code used to add interactive functionality to the site (e.g. buttons that load data when clicked).

## Adapt svg to cartesian coordinate system

### SVG Grid
For all elements, SVG uses a coordinate system or grid system similar to the one used by canvas (and by a whole lot of other computer drawing routines). That is, the top left corner of the document is considered to be the point (0,0), or point of origin. Positions are then measured in pixels from the top left corner, with the positive x direction being to the right, and the positive y direction being to the bottom.

![Canvas Grid](https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/Positions/canvas_default_grid.png)

In mathematics, physics, and engineering, the usual way to represent points in space is caled the Cartesian coordinate system. In two dimensions (x,y), it is very similar to the SVG grid. Being the main difference that the y axis is usually oriented upwards.

So the SVG Grid can be used to simulate the Cartesian Plane, flipping its y axis.

### Draw vectors in SVG: lines, markers and labels

Vectors can be drawn in SVG drawing a line and adding an arrowhead at the end of the line. Best way to add and arrowhead at the en of a line is using markers. Finally, text labels can be added to identify the vector.

 
```
