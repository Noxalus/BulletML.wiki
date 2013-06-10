Specifies a speed
 
Attribute - type = (absolute | relative | sequence)

Contents - NUMBER

Specifies the speed.

In case of the type is "relative", if this element is included in changeSpeed element, the speed is relative to the current speed of this bullet. If not, the speed is relative to the speed of this bullet.

In case of the type is "sequence":
If this element is included in changeSpeed element, the provided value is added to the speed every frame.  
If this element is included in a fire, fireref, or bullet element,  the provided value is relative to the speed of the previous fire.

The default type for "speed" nodes is absolute.