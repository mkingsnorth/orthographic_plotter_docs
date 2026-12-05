.. _settings:

#########
Settings
#########

The settings are kept with each camera, so a scene can hold several cameras, each matched to its
own drawing. The panel always shows the settings of the camera you are looking through, or the
scene's active camera.

.. image:: _static/images/panel_axonometric.png
   :alt: The Orthographic Plotter panel while plotting
   :width: 320px

---------------------------------
Main Panel
---------------------------------

**Plot Orthographic**
    Starts plotting, which shows the guides and lets you drag them. While plotting, the button
    reads **Plotting…**: click it again to stop. If the view isn't looking through a camera, the
    button first switches to the scene camera.

**Update Camera**
    Moves the camera as the guides and settings change. Turn it off to adjust the guides
    without touching the camera.

**View**
    **Axonometric** solves the camera from the three :ref:`axis guides<axis_guides>`. The other
    choices are the :ref:`standard views<standard_views>`.

**Tilt**
    In a standard view, turns the drawing in the frame. See :ref:`Tilt<tilt>`.

---------------------------------
Parameters
---------------------------------

**Scale**
    How the camera's Orthographic Scale is set. See :ref:`Scale<scale>`.

**Show Scale Bar**
    Draws the :ref:`scale bar<scale_bar>` as a read-out.

.. _target:

**Target**
    Where the drawing's origin and axes are in the scene:

    * **World Origin**: the world origin and axes.
    * **3D Cursor**: the 3D cursor's location and rotation, followed as the cursor moves.
    * **Manual**: the **location** and **rotation** typed in below.

    **Set from 3D Cursor** copies the 3D cursor into the manual location and rotation.

**Flip Axis**, **Guide Presets**, **Snap Angles**
    See :ref:`Matching a Drawing<matching>`.

**Show Reference Cube**, **Freeze Guides**
    See :ref:`Reference Cube<reference_cube>` and :ref:`Freeze Guides<freeze_guides>`.

**Reset Defaults**
    Puts the guides and settings back to their defaults, fitted to the camera's frame.

.. image:: _static/images/panel_tools_advanced.png
   :alt: The Tools and Advanced panels
   :width: 320px

.. _match_background:

---------------------------------
Tools
---------------------------------

**Match Background**
    Sets the scene's render resolution to the size of the camera's background image, so the
    camera frame has the same proportions as the drawing. If the camera has more than one
    background image, the first one shown is used. The button turns red and reads
    **Background Unmatched** when the proportions differ.

    .. warning::
        The render resolution belongs to the scene, so this affects every camera in it.

---------------------------------
Advanced
---------------------------------

**Automatic Distance**
    Moving an orthographic camera along its view axis doesn't change the image, but it does
    change what is clipped. With this on, the camera is placed just beyond the nearest visible
    object, and its *Clip End* is extended past the furthest one, so nothing is cut off. The
    distance it chose is shown below.

**Distance**
    With Automatic Distance off, how far the camera sits back from the target along its view
    axis.
