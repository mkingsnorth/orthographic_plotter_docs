.. _quick_start:

#################
Quick Start
#################

.. image:: _static/images/quick_start.gif
   :alt: Clicking Plot Orthographic, then dragging the ends of the guides and the origin point onto an isometric drawing

Click **Plot Orthographic**, drag the guides onto the drawing, and the camera matches it. Step by step:

#. :ref:`Install<installation>` the add-on if you haven't already.
#. Select a camera, or add one with *Add ‣ Camera*. It doesn't need to be orthographic yet.
#. In the camera's *Object Data* properties, tick *Background Images*, click *Add Image* and open
   your drawing.
#. In the 3D View, press *N* to open the sidebar and click the **O.Plotter** tab.
#. Under *Tools*, click **Match Background**, so the camera frame has the same proportions as the
   drawing. See :ref:`Match Background<match_background>`.
#. Click **Plot Orthographic**. If you aren't looking through the camera yet, the view switches to it.
   The camera becomes orthographic, and the guides appear over the drawing:

   .. image:: _static/images/overlay_axonometric.png
      :alt: The guides laid along the edges of an isometric drawing
      :width: 600px

#. Drag the ends of the **red**, **green** and **blue** guides along long edges of the drawing
   that run in the X, Y and Z directions. Each arrowhead marks the *positive* end of its axis.
   The camera turns as you drag. See :ref:`Matching a Drawing<matching>`.
#. Drag the **white origin point** to the corner of the drawing that should sit at the origin.
#. For real-world scale, drag the **yellow reference slide** along an edge whose length you know,
   and type that length into **Reference Length**. See :ref:`Scale<scale>`.
#. Turn on **Show Reference Cube** to check the match: the magenta cube is drawn by the solved
   camera, so its edges should run along the drawing's.
#. When you're happy, click **Plotting…** to stop. The settings are kept with the camera, so you
   can carry on later.

.. tip::
    Hold *Shift* while dragging for finer movement.
