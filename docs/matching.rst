.. _matching:

###################
Matching a Drawing
###################

In the default **Axonometric** view, the camera's angle comes entirely from the three axis guides.

.. image:: _static/images/overlay_axonometric.png
   :alt: Axis guides, origin point, reference slide, scale bar and reference cube over an isometric drawing
   :width: 600px

.. _axis_guides:

---------------------------------
Axis Guides
---------------------------------

There is one guide for each axis: **red** for X, **green** for Y and **blue** for Z. Lay each one
along an edge of the drawing that runs in that direction, by dragging its two round handles. The
arrowhead marks the *positive* end of the axis, so a guide pointing the wrong way gives a mirrored
or upside-down camera.

* A guide can sit on *any* edge running in its direction: only its angle matters, not where it is.
  Pick long edges and lay the guides carefully along them, since a small error in angle on a short
  edge has a large effect on the result.
* Faint lines extend each guide across the frame, to help you line it up with distant edges.
* All three guides are needed. Two directions alone leave the camera free to turn about one axis.
* Hold *Shift* while dragging for finer movement.

The panel shows the result as you drag:

**Projection**
    *Isometric* when all three axes are foreshortened equally, *Dimetric* when two are, and
    *Trimetric* when none are.

**Elevation** and **Azimuth**
    How far the camera looks down on the scene, and its direction around the vertical axis.
    A true isometric view is 35.264° and -45°.

**Foreshortening**
    How much a length along X, Y and Z is shortened in the drawing. 1 means not at all.

**Ortho Scale**
    The camera's Orthographic Scale. See :ref:`Scale<scale>`.

If the guides can't belong to any orthographic view, the panel says so. See
:ref:`the troubleshooting section<guides_invalid>`.

.. _origin_point:

---------------------------------
Origin Point
---------------------------------

Drag the **white point** to the place in the drawing where the origin should be, usually a
corner of the main object. The camera slides sideways so that point lands on the target (by
default the world origin). It doesn't change the camera's angle or scale.

.. _flip_axis:

---------------------------------
Flip Axis
---------------------------------

**Parameters ‣ Flip Axis** turns a guide round, swapping its tail and arrow, when it points the
wrong way.

.. _guide_presets:

---------------------------------
Guide Presets
---------------------------------

**Parameters ‣ Guide Presets** lays the three guides out around the origin point as a standard
projection, ready to be nudged onto the drawing:

**Isometric**
    The axes 120° apart, with X and Y at 30° to the horizontal and Z upright.

**2:1 Dimetric**
    The usual pixel-art "isometric": the ground axes rise 1 pixel for every 2 across (26.57°).

**4:3 Dimetric**
    A steeper pixel-art dimetric: 3 up for every 4 across (36.87°).

.. _snap_angles:

---------------------------------
Snap Angles
---------------------------------

With **Snap Angles** on, a guide snaps to the nearest standard drawing angle while you drag it:
horizontal and vertical, 30° (isometric), 26.57° (2:1 pixel art), 36.87° (4:3 pixel art), and
the ISO dimetric angles of 7.18° and 41.41°. How close a guide has to be is set by
**Snap Tolerance** in the :ref:`preferences<preferences>`.

.. _reference_cube:

---------------------------------
Reference Cube
---------------------------------

**Show Reference Cube** draws a dashed magenta cube at the origin with the solved camera, its
sides the length of the **Reference Length**. If the camera matches the drawing, the cube's
edges run parallel to the drawing's edges, and with the scale set it is the size of a real
object of that length.

.. _freeze_guides:

---------------------------------
Freeze Guides
---------------------------------

**Freeze Guides** stops the guides, origin and scale handles from being dragged, so you can work
in the viewport without moving them by accident.
