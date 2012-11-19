### What's the difference between boundingBox and contentBox?

`boundingBox`: The widget's outermost node, used for sizing and positioning; this element can also serve as a containing node for any decorator elements used for skinning.

`contentBox`: A node that is a direct descendant of a widget's bounding box and houses its content. This will generally be the node that establishes the look and feel for the widget.