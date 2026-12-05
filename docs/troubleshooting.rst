.. _troubleshooting:

#####################################
Tips and Troubleshooting
#####################################

.. note::
    If you're having any trouble and it isn't answered here, don't hesitate to :ref:`get in touch<contact>`.

======================================================
I can't see the O.Plotter tab
======================================================

Press *N* in the 3D View to open the sidebar. If **Hide Panel when not in Camera View** is on in the
:ref:`preferences<preferences>`, the tab only appears while you are looking through a camera
(*View ‣ Cameras ‣ Active Camera*, or numpad 0).

.. _guides_invalid:

============================================================================
"These guides can't come from an orthographic view"
============================================================================

.. image:: _static/images/panel_error.png
   :alt: The error shown when the guides are impossible
   :width: 320px

In any orthographic view of three axes at right angles, the three axis lines fan out: once each
points its positive way, every pair is more than 90° apart. If two guides are bunched together, or
one points the wrong way, no camera could have drawn them, and the camera stays where it was.

* Check each arrowhead points along the *positive* direction of its axis. Use **Flip Axis** if
  not.
* Check each guide is on an edge running in *its* direction: X on an X edge, and so on.
* The drawing may not be orthographic. If parallel edges in it meet, even slightly, it is a
  perspective drawing: use Perspective Plotter instead.
* Oblique projections (cavalier, cabinet and military) draw one face flat to the page with the
  third axis at an angle. A camera can't make these, so they can't be matched.

============================================================================
"X points straight at the camera in this view"
============================================================================

The reference is measured along an axis that the view looks straight down, so its length can't be
seen. Choose a reference along another axis, or use the :ref:`scale bar<scale_bar>`.

======================================================
The camera looks from the wrong side, or from below
======================================================

Two of the guides point the wrong way. The lines still fan out, so the camera solves, but it looks
at the scene from the opposite side. Use **Flip Axis** on the guides whose arrows point along the
negative direction of their axes. The :ref:`reference cube<reference_cube>` and the world grid make
it easy to see which way the camera is facing.

======================================================
Getting an accurate match
======================================================

* Lay the guides along the longest edges you can find, and zoom in to place their ends precisely.
  Hold *Shift* for finer movement.
* For game art and pixel art drawn at standard angles, turn on
  :ref:`Snap Angles<snap_angles>`, or start from a :ref:`guide preset<guide_presets>`.
* Use **Match Background** first, so the camera frame has the drawing's proportions. If it doesn't,
  angles in the frame are stretched and the match will be off.
* Turn on the :ref:`reference cube<reference_cube>` to check the result.

======================================================
The camera moves when I edit the settings
======================================================

That's **Update Camera** at work: any change re-solves the camera. Turn it off to adjust the guides
or settings without moving the camera.

======================================================
Parts of the scene are cut off
======================================================

Leave **Advanced ‣ Automatic Distance** on: it moves the camera clear of the scene and extends
its *Clip End*. If you set the distance by hand, make it larger than the scene's depth.

======================================================
I can't see the guides
======================================================

Check you are looking through the camera, and that plotting is on (the button reads
**Plotting…**). If the guides are hard to see on your drawing, change their colors or thickness, or
turn on **Outline**, in the :ref:`preferences<preferences>`. If they still don't appear, try updating
your graphics drivers, and :ref:`get in touch<contact>` if that doesn't help.

======================================================
How does it work?
======================================================

An orthographic camera shortens each axis by a different amount, depending on its angle. Gauss's
theorem of orthogonal axonometry links the angles of the three axis lines in a drawing to those
amounts, so three guides are enough to work out the camera's angle exactly. Two aren't: they leave the
camera free to turn about one axis. The origin point and the scale then set where the camera sits and
its Orthographic Scale.
