bullet - Defines attributes of a bullet
 
* Attribute - label = [STRING](https://github.com/dmanning23/BulletMLLib/wiki/STRING)

* Contents - [direction](https://github.com/dmanning23/BulletMLLib/wiki/direction)?, [speed](https://github.com/dmanning23/BulletMLLib/wiki/speed)?, ([action ](https://github.com/dmanning23/BulletMLLib/wiki/action)| [actionRef](https://github.com/dmanning23/BulletMLLib/wiki/actionRef))*

* Example
`
<bullet label="downAccel">
<direction>270</direction>
<speed>2</speed>
<action>
<accel>
 <vertical>3</vertical>
 <term>120</term>
</accel>
</action>
</bullet>
`


Defines the initial direction, the initial speed, and the actions of a bullet.
A label attribute labels the bullet. The labeled bullet element is referred by bulletRef elements.
