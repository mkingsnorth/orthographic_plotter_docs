.. _standard_views:

###############
Standard Views
###############

.. image:: _static/images/panel_standard_view.png
   :alt: The View menu set to Front, with Tilt
   :width: 320px

For blueprints, plans, elevations and model sheets, set **View** to **Front**, **Back**, **Right**,
**Left**, **Top** or **Bottom**. The camera then looks exactly along an axis, matching Blender's own
numpad views, so it doesn't need solving: only the origin, the scale and the :ref:`tilt<tilt>` need
placing.

======== ==================================
View     Looks along
======== ==================================
Front    +Y (numpad 1)
Back     -Y (Ctrl + numpad 1)
Right    -X (numpad 3)
Left     +X (Ctrl + numpad 3)
Top      -Z (numpad 7)
Bottom   +Z (Ctrl + numpad 7)
======== ==================================

Only the two axes lying flat in the view get guides. The third points straight at the camera, so it
can't be measured: set the scale along one of the two visible axes, or with the
:ref:`scale bar<scale_bar>`.

.. _tilt:

---------------------------------
Tilt
---------------------------------

If the drawing isn't square to the page, such as a scanned plan that is slightly turned, lay one of
the two guides along a drawn edge: drag its tail onto the edge, then its arrow along it. The view
turns in the frame to match, and the other guide turns with it, since the two axes stay at right
angles. The arrow also sets the guide's length, so it can be as long as the edge.

You can also type the angle as **Tilt**. Tilting turns the camera about its own view axis, so it
still looks in the same direction.

**Snap Tilt**, shown in place of Snap Angles in the standard views, rounds the tilt to steps of
5° as you drag.
