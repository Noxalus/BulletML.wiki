Defines the action of bullet
 
Attribute - label = [STRING](https://github.com/dmanning23/BulletMLLib/wiki/STRING)

Contents - ([repeat](https://github.com/dmanning23/BulletMLLib/wiki/repeat) | [fire](https://github.com/dmanning23/BulletMLLib/wiki/fire) | [fireRef](https://github.com/dmanning23/BulletMLLib/wiki/fireRef) | [changeSpeed ](https://github.com/dmanning23/BulletMLLib/wiki/changeSpeed)| [changeDirection ](https://github.com/dmanning23/BulletMLLib/wiki/changeDirection)| [accel ](https://github.com/dmanning23/BulletMLLib/wiki/accel)| [wait ](https://github.com/dmanning23/BulletMLLib/wiki/wait)| [vanish ](https://github.com/dmanning23/BulletMLLib/wiki/vanish)| [action ](https://github.com/dmanning23/BulletMLLib/wiki/action)| [actionRef](https://github.com/dmanning23/BulletMLLib/wiki/actionRef))*

Example
`
<action>
  <changeSpeed>
    <speed>0</speed>
    <term>60</term>
  </changeSpeed>
  <wait>60</wait>
  <fire>
    <bullet/>
  </fire>
  <fire>
    <direction type="absolute">330+$rand*25</direction>
    <bulletRef label="downAccel"/>
  </fire>
  <vanish/>
</action>
`

Defines the action of bullet. The labeled action element is referred by actionRef elements.

Your script has to have actions with the "top" label to work.  These are like the starting point of the script.

If there is only one top level bullet, it's label is "top".

If there are more than one top level bullet, they are top1 - top10.
