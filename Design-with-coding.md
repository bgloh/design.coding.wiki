## Welcome to the design.coding wiki!

### OpenScad
OpenSCAD is software for creating solid 3D CAD objects. It is based on **CSG** ; constructive solid geometry modeliing which creates complex shapes by adding and/or subtracting primitive shapes such as cube, sphere, and cylinder. This document was edited from [how to use OpenSCAD by Jérémie FRANCOIS](http://www.tridimake.com/2014/09/how-to-use-openscad-tricks-and-tips-to.html)<br>

#### Useful links
* [how to use OpenSCAD](http://www.tridimake.com/2014/09/how-to-use-openscad-tricks-and-tips-to.html)
* [intro to OpenScad by Stephanie Shaltes ](https://docs.google.com/file/d/0B2JeabMAGYGqakE2dS0tUVc3Rnc/edit)<br>
* [OpenScad.org](http://www.openscad.org/)<br>
* [OpenScad User Manual](https://en.wikibooks.org/wiki/OpenSCAD_User_Manual)<br>
* [Know only 10 things to be dangerous in OpenSCAD](https://cubehero.com/2013/11/19/know-only-10-things-to-be-dangerous-in-openscad/)

#### editor control:
* To enable auto update of change in editor contents -> Design/Automatic Reload and Preview

#### primitive shapes

 * __cube__ <br>
 command : _cube(width,depth,height)_;<br>
```OpenScad
cube([20,30,40]);
```

* __sphere__ <br>
command : _sphere(r=radius)_;<br>
```OpenScad
sphere(r=20);
```

* __cylinder__ <br>
 * command : _cylinder(r=radius,h=height)_;<br>
```OpenScad
cylinder(r=20,h=10);
```

 * command : _cylinder(r1=radius1,r2=raduius2,h=height)_;<br>
```OpenScad
cylinder(r1=20,r2=10,h=10);
```

 * commmand : _cylinder(r=10, h=20, $fn=6)_;<br>
The special **"$fn"** variable sets the number of facets that are generated to create a shape.


#### transformation

##### translaton
```openscad
cube([20,10,5],center=true);
translate([0,0,2.5]) cube([20,10,5],center=true);
```
#### Scaling

Scaling is just shrinking or stretching a model along an axis. Taking our sphere again, say we want to make an ellipsoid.

```openscad
scale([1.5, 1, 1])
sphere(r = 20);
```

#### Mirroring

The last transformation is to reflect an object across the other side of a plane. Any plane is uniquely defined by vector perpendicular to it, called a normal vector. So to mirror across the yz-plane, the yz-plane is defined by the normal vector, [1, 0, 0].

First we’ll put a rotated cube, and then we’ll mirror a copy of across the yz-plane:

```OpenSCAD
// rotated cube
rotate([0, 30, 0])
  cube([10, 20, 15]);
// mirrored across the yz-plane
mirror([1, 0, 0])
  rotate([0, 30, 0])
    cube([10, 20, 15])
```

##### rotation
Using once again a three number vector, you can specify a rotation as well, on each X,Y,Z axis. In practice we very rarely give more than one value at a time to the "rotate( )" operator because it makes things immediately hard to follow! It is usually better to write two consecutive rotations than a combined one.

Here is an example:
```openscad
  rotate([90,0,0])
  {
    cylinder(r=2, h=10);
  }
```
### CSG Operations

Constructive solid geometry operations is just a fancy way of saying how we should combine shapes. If you remember sets from math class, that will probably help. But even if it doesn’t, the concepts are pretty simple.


#### union
Union of shapes: where "constructive solid geometry" start to make sense!
```openscad
union()
  {
    cube([20,20,20], center=true);
    sphere(14);
  }
```
#### intersection
Intersection is a little weird. It’s the overlapping part of all shapes between the brackets.

```openscad
intersection() {
  cylinder(h = 40, r = 10, center = true);
  rotate([90, 0, 0])
    cylinder(40, r = 9, center = true);
}
```

#### difference
As much as you can add one primitive to another, you can also subtract one shape from another, effectively carving the first shape by means of the second shape.

The **difference( )** operator also applies on a number of shapes, just as the union above. Now the order is important: the first shape is created as usual (positive shape), and then are the shapes of every other subsequent item subtracted from it (they ate the negative shapes), i.e. removing material each time.

Consider this example:
```openscad
  difference()
  {
    cube([20,20,20], center=true);
    sphere(14);
  }
  ```

#### minkowski
Minkowski sum of the box and cylinder
Displays the minkowski sum of child nodes.
Usage example:
Say you have a flat box, and you want a rounded edge. There are many ways to do this, but minkowski is very elegant. Take your box, and a cylinder:
```openscad
 $fn=50;
 cube([10,10,1]);
 cylinder(r=2,h=1);
 ```
Then, do a minkowski sum of them (note that the outer dimensions of the box are now 10+2+2 = 14 units by 14 units by 2 units high as the heights of the objects are summed):
```openscad
$fn=50;
minkowski()
{
  cube([10,10,1]);
  cylinder(r=2,h=1);
}
```
NB: The origin of the second object is used for the addition. If the second object is not centered, then the addition will be asymmetric. The following minkowski sums are different: the first expands the original cube by 0.5 units in all directions, both positive and negative. The second expands it by +1 in each positive direction, but doesn't expand in the negative directions.
```openscad
minkowski() {
	cube([10, 10, 1]);
	cube(1, center=true);
}
```

```openscad
minkowski() {
	cube([10, 10, 1]);
	cube(1);
}
```

#### Convex hull: creating complex shapes with basic ones.
Now, life with Openscad would not be possible without another operator: the convex hull.

Think of it as the shape that you get when you wrap a plastic film around a bunch of shapes and heat it, with no resulting concave parts. The effect would be the same with soap (only incredibly harder to achieve in real life...)

A sample will make this clear:

```openscad
  hull()
  {
    cube([10,10,10], center=true);
    translate([20,0,0]) sphere(r=3);
  }
  ```
  #### linear extrusion
  More importantly, there are also two kinds of extrusions, linear and circular, that makes 3D shapes out of 2D shapes.

  They are very useful to create 3D shapes out of "industrial" 2D designs (often based on the Autocad DXF file format that Openscad knows how to import).

  Here we will "raise" our former 2D shape vertically and make it a 3D shape, here is what we write:

  ```openscad
    linear_extrude(height=30)
    {
      minkowski()
      {
        union()
        {
          square([20,20]);
          translate([20,10]) circle(r=6);
        }
        circle(r=4);
      }
    }
```

#### rotate extrusions
Contrary to the linear extrusion, the rotate_extrude( ) operator can be used to create a "ring" out of a 2D profile. This is how we extrude a rough circle into a torus (note how the circle must be translated out of the origin to do so!).


Rotational extrusion of a basic 2D hexagon (a 6-segment circle)
 For the most curious readers, these extrusion operators have trickier optional properties (see the official documentation for more on this). If you cut the toroid by an orthogonal plane you will find the 6-segment primitive circle (hence the rough look).


One annoying thing with the "rotate_extrude( )" is that it does not allow partial rotations. It will always "close the loop".

So when you need only 1/4th of a turn (i.e. a partial 90° rotation), say, then the best way is to intersect the shape with a cube, like this:

#### offset
Offset allows moving 2D outlines outward or inward by a given amount.
This is useful for making thin walls, by differencing a positive-offset exterior and a negative-offset interior.
Fillet: offset(r=-3) offset(delta=+3) rounds all inside (concave) corners, and leaves flat walls unchanged. However, holes less than 2*r in diameter will vanish.
Round: offset(r=+3) offset(delta=-3) rounds all outside (convex) corners, and leaves flat walls unchanged. However, walls less than 2*r thick will vanish.
Parameters
r | delta
Double. Amount to offset the polygon. When negative, the polygon is offset inwards. The parameter r specifies the radius that is used to generate rounded corners, using delta gives straight edges.
chamfer
Boolean. (default false) When using the delta parameter, this flag defines if edges should be chamfered (cut off with a straight line) or not (extended to their intersection).

#### danger of undefined surface
  The danger of CSG subtraction: dreaded undefined surfaces!


There is an extremely important thing to know here. When you subtract a shape from another one, you must make sure not to leave any wall or surface with no thickness. Seriously, this happens often if you do not take care of it.

Say e.g. you want a cube with a cylindrical hole through it. The naive idea then is to create a cube, and then subtract a cylinder from it. And it can be done like this, true?
```openscad
  difference()
  {
    cube([20,20,20]); // a 20 mm cube
    translate([10,10,0]) // move origin
      cylinder(r=5,h=20);
  }
  ```
  The only real solution is to make sure the subtracted cylinder protrudes from both sides:

```OpenSCAD
  difference()
  {
    cube([20,20,20]); // a 20 mm cube
    translate([10,10,-1]) // start 1 mm below the surface
      cylinder(r=5,h=20+1+1); // and go 1 mm above
  }
  ```

In this last fix, the cylinder really starts one millimeter below the (X,Y) plane, and stops one millimeter above the top of the cube.

#### Debugging
Debugging a designs, looking for non-manifold issues

Openscad offers nice ways to double check design problems. Especially, subtracted objects are hard to see (obviously!), so they cause a lot of headaches at first.

But you may prefix any command or block with __a hash character(#)__, and Openscad displays it as semi-transparent:

```openscad
  difference()
  {
    cube([20,20,20]);
    translate([10,10,-1])
      #cylinder(r=5,h=20+2); // made half transparent to check!
  }
  ```
  __an exclamation mark "!"__ prefix will show only the given part (it hides all the others parts of the design). I use it all the time when I want to work on a sub-part of a complex design, without any disturbance from the remaining.<br>

  __the percent sign "%"__ is also very useful. It shows the shape as half transparent like with the hash sign, but, in addition, the part will not be included in the final shape (F6, STL). This is very useful to draw bearings or other hardware components, or spaces that shall not be crossed in a design, and without impacting the final object. I call these "ghosts". And they also often embellish the rendering!

  ### parametic modelling
  Parametric rewrite of the mug source (i.e. depends on variables)
Back to our mug to make it parametric. First, extract and name appropriately the main characteristics of your design:



Then rewrite the former anonymous numbers, by using these variables and mathematical expressions:

```openscad
width=40;
height=60;
bottom_thickness=2;
wall_thickness=5;

  difference()
  {
    intersection()
    {
      cube([width,width,height], center=true);
      scale([1,1,height/width]) // so that Z=1 is now...
        sphere(width/2 * sqrt(2)); // close to the cuboid edges
    }
    translate([0,0,-height/2+bottom_thickness])
      cylinder(r=width/2-wall_thickness,h=height+0.1);
  }
  ```


#### Recycling the modules from other Openscad source files
Our mug module can be saved to a scad file, as usual. Actually a scad file may contain more than one module.

A nice feature is that you can import scad files, just as we imported STL objects previously. Then, the modules are available in the new file just as if they were default shapes.

To do so you can create a new scad file and tell it to import your former mug scad file. I have to admit that the syntax is stupid given that `include` works as a regular function, why does it need to be otherwise for this one (my guess is: a clumsy heritage from the C language)?


  `include <mug.scad >`

Now there is a special comment to do. The behavior here is just as if you had copied/pasted the scad source from `mug.scad` in place of the `include` statement. In this case, you will see the mug-with-a-cup that we defined, even without creating any shape in your new file.

So there is another, probably more useful way to recycle your old designs, thanks to another function:

```openscad
  use <mug.scad >
  mug(width=40, height=60);
```

This time, the `use` statement only imports the definition of the modules that were defined in "mug.scad". It will not execute or create anything else though as it bypasses all immediate shapes from within mug.scad.

Again: `use` statements will never generate shapes, even though we may have left some in "mug.scad". This is very convenient because "mug.scad" can do something on its own without polluting the new code here (e.g. just to show a standalone working example, as we did).

Note: there are a lot of almost-official modules, in a library named **MCAD**. It brings a huge quantity of additional shapes and standard nuts, bolts and other industrial equipment. It is free as much as Openscad, and the source code is here.  

#### Repeating shapes
As we saw in the previous article, repeating a shape by copy/pasting its Openscad definition is a bad practice. It increases the risk of mistakes just because of the slight changes that have to be made on each of the copies. And any "regularity" should be factorized: let the computer do our work!
The "for( x = range ) block;" repeats the block once with x set to each of the given values in the range, just like if Openscad was automatically copy/pasting the command block.

Ranges may be a list of values, separated by a comma, like this (one loop within another loop):

```openscad
  union()
  {
    for(x=[-10,+10]) // repeat the following with two variants for x
    {
      for(y=[-10,+10]) // repeat again but this time for y
      {
        translate([x,y,0])
          cylinder(r=8,h=50, center=true);
      }
    }
    // two more shapes
    cube([20,20+2*8,50], center=true);
    cube([20+2*8,20,50], center=true);
  }
  ```

  #### A note on the scope of the variable:
If you recall, we use curly brackets to group items together, so that a modifier like translate shifts more than only the objects that follows immediately.

You must also keep this in mind with for loops. The loop variable (like r,x,y above) are usable only within the so-called "scope" of the loop, which is "below" in the hierarchy. No problem when only one operation follows, as in the former cascade of loops.
But as soon as you need more than one command, you need to use braces:

```openscad
// The following is OK:
for(t=[0:10:100])
  cylinder(r=t,h=t); // concentric cylinders depends on "t"

// But let us say you need to see "t" successive values
for(t=[0:10:100])
  echo(t); // print the value in the console
  cylinder(r=t,h=t); // wrong!

// It failed because openscad ignores blanks and indentation.
// So it read it as if you had written it like this:
for(t=[0:10:100])
  echo(t); // print the variable in the console
cylinder(r=t,h=t); // fails! "t" is unknown at this stage.

// Use curly brackets to specify the loop content:
for(t=[0:10:100])
{
  echo(t); // print the value in the console
  cylinder(r=t,h=t); // now OK !
  // "t" is usable only in the *scope* of the for loop!
}
```

Some seasoned programmers use braces all the time, even when they are unneeded. It makes the source code a little longer, but it makes it more consistent. More importantly in my opinion, it lets you add statements later on, without the need to alter existing code -- like the echo above.

#### Recursive designs, and conditionals
Only the latest version of Openscad made recursion possible. Previously, variables had the amazing property that they were ... constant! Advanced operators like "assign( )" helped circumvent some of the issues, but they made the source code even worse in my opinion.

What is recursion? Well, it happens when a module calls itself in order to build more versions of its own shape, smaller or in another place. To avoid looping indefinitely (and killing the computer memory and CPU), we must also introduce conditionals. A test will be made to stop calling ourselves after some condition is met, e.g. like when the part becomes too small.

Remember the mug-with-a-cup that we made in part two? Here is how we can write a recursive mug, that will add smaller-mugs-in-mugs till it get smaller than the constant wall width. It would not make any sense to go "deeper" in the recursion anyhow.

By the way, you see also the use of the "color" operator, that highlights each of the sub-mugs. The color components were chosen according to the size of the mug, so we get an automatic color gradient whatever the depth of the recursion.

```openscad

  module mug(width, height, bottom_thickness=2, wall_thickness=5)
  {
    r_of_inside=width/2-wall_thickness;
    echo(width); // print the value in the console

    color([abs(cos(width)),abs(sin(width)),1]) // color with size
    {
      difference()
      {
        translate([0,0,height/2])
          intersection()
          {
            cube([width,width,height], center=true);
            scale([1,1,height/width])
              sphere(width/2 * sqrt(2));
          }
        translate([0,0,bottom_thickness])
          cylinder(r=r_of_inside,h=height+0.1);
      }
    }
    // At this stage we are back to the default union() behavior
    if(width > wall_thickness*2) // only if there is room!
      mug(width/2, height+width/5); // add a smaller mug here
  }

  mug(width=100,height=60); // calling the top object

  ```
