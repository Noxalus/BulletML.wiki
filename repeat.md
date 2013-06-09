Repeats an action
 
Contents - times, (action | actionRef)

Example

`

<repeat>

  <times>100</times>

  <action>

    <fire>
  
      <direction type="absolute">220+$rand*100</direction>
	  
      <bulletRef label="backBurst"/>
	  
    </fire>
	
    <wait>6</wait>
	
  </action>
  
</repeat>

`

Run the action X number of times.  

NOTE: the number specified is the number of times to run the action, not the number of times to repeat the action.

So repeat-times:1 will only run the action once, not repeat it.