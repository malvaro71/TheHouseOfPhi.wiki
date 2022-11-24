# Welcome to the MyPhysics wiki!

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

### flip svg coordinate system.

The best all around combo I've found for transforming to a cartesian coordinate system is pretty simple:

**css**
``` 
svg.cartesian {
  display:flex;
}

/* Flip the vertical axis in <g> to emulate cartesian. */
svg.cartesian > g {
  transform: scaleY(-1);
}

/* Re-flip all <text> element descendants to their original side up. */
svg.cartesian > g text {
  transform: scaleY(-1);
}
```
```
<html>
  <head></head>
  <body>

  <svg class="cartesian" viewBox="-100 -100 200 200" preserveAspectRatio="xMidYMid meet">
  <g>
    <!-- SVG Start -->

    <!-- Vertical / Horizontal Axis: Can be removed if you don't want x/y axes. -->
    <path d="M0 -100 V 200" stroke="green" stroke-width="0.5" stroke-opacity="0.5" />
    <path d="M-100 0 H 200" stroke="green" stroke-width="0.5" stroke-opacity="0.5" />
    
    <!-- Plotting: This is an example plotting two points at (20, 20) and (-50, -35), replace it with your data. -->
    <g transform="translate(20, 20)">
      <circle r="1" />
      <text>(20, 20)</text>
    </g>
    <g transform="translate(-50, -35)">
      <circle r="0.5" />
      <text>(-50, -35)</text>
    </g>

    <!-- SVG End -->
  </g>
  </svg>
    </body>
  </html>
```
