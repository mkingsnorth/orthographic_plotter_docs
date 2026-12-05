.. _scale:

######
Scale
######

An orthographic camera has no perspective to show how big things are, so the scale comes from a
length you know. Choose how under **Parameters ‣ Scale**.

.. _reference_length:

-------------------------------------------
Reference along X, Y or Z
-------------------------------------------

The **yellow reference slide** runs parallel to the chosen axis. Drag its first handle to one end
of an edge whose real length you know, and its second handle to the other end, then type that
length into **Reference Length**. The slide can go on any edge running in that direction, such as
a dimension line printed on the drawing.

The length uses the scene's units (*Scene Properties ‣ Units*).

When you switch to a :ref:`standard view<standard_views>` in which the chosen axis points straight at
the camera, the reference moves to an axis you can see.

.. _scale_bar:

-------------------------------------------
Scale Bar
-------------------------------------------

.. image:: _static/images/overlay_scale_bar.png
   :alt: The scale bar laid along a known length
   :width: 600px

Choose **Scale Bar** to measure a length running straight across the image, such as a scale bar
printed on the drawing. Drag the bar's left end to move it, and its right end to stretch it over
the known length, then type that length into **Scale Bar Length**.

In the other scale modes the bar is a read-out instead: it is drawn at the **Scale Bar Length**
you choose, with its length written above it, so you can always see the scale of the drawing.
**Show Scale Bar** turns it off.

.. note::
    Lengths running straight across the image aren't foreshortened, so the scale bar works in
    any projection. Lengths along an axis are shortened by its foreshortening, which the
    reference slide allows for.

-------------------------------------------
Manual
-------------------------------------------

Choose **Manual** to type the camera's **Orthographic Scale** yourself.
