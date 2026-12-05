.. Orthographic Plotter documentation master file.

Orthographic Plotter
======================================

.. image:: _static/images/splash.jpg
   :alt: Orthographic Plotter

---------------------------------
What is Orthographic Plotter?
---------------------------------

.. image:: _static/images/orthographic_plotter_demo.gif
   :alt: Dragging the axis guides onto an isometric drawing to match the camera

Orthographic Plotter matches a Blender orthographic camera to an axonometric drawing: an
isometric, dimetric or trimetric illustration, a piece of isometric game or pixel art, or a
technical drawing.

Put the drawing behind a camera, drag the red, green and blue guides along a few edges, and the
camera turns to look at the scene exactly as the drawing does. You can then model over the drawing,
or render your own scene in the same projection.

It is a companion to |Perspective Plotter|, which does the same for perspective images, and the two
can be :ref:`installed together<alongside>`.

* :ref:`Match the camera<matching>` to any isometric, dimetric or trimetric drawing from three axis guides, with the result updating as you drag.
* Set the real-world :ref:`scale<scale>` from an edge of known length, or from a :ref:`scale bar<scale_bar>`.
* Check the match straight away with a :ref:`reference cube<reference_cube>` drawn with the solved camera.
* Use the :ref:`Front, Back, Left, Right, Top and Bottom views<standard_views>` for blueprints and model sheets, with a :ref:`Tilt<tilt>` for drawings that aren't square to the page.
* Lay the guides out with :ref:`presets<guide_presets>` for isometric and 2:1 and 4:3 pixel-art dimetric, and :ref:`snap<snap_angles>` them to standard drawing angles.
* Place the scene's origin and axes at the world origin, the 3D cursor, or anywhere you like.

.. |Perspective Plotter| raw:: html

   <a href="https://superhivemarket.com/products/perspective-plotter" target="_blank">Perspective Plotter</a>

Beware!
================

* Orthographic Plotter is an early release: please report any problems or ideas to `info@configurate.net <mailto:info@configurate.net>`_.
* It works with Blender 3.0 and later.
* It is for *orthographic* drawings only, where parallel edges stay parallel. For photos and
  perspective drawings, where parallel edges meet at vanishing points, use Perspective Plotter.
* Oblique projections (cavalier, cabinet and military) can't be matched: a Blender camera can't
  shear the image the way they do.


.. toctree::
   :maxdepth: 2
   :caption: Contents:

   installation
   quick_start
   matching
   scale
   standard_views
   settings
   preferences
   perspective_plotter
   troubleshooting
   contact
