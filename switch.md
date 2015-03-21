# switch

LTspice comes with a symbol for a voltage-controlled switch, but it doesn't come with a model.

**parts/switch/switch.mod** supplies a basic model for this symbol.

# How to use switch in LTSpice

LTSpice's voltage-controlled switch component is called **sw**.

![](images/switch/Clipboard02.png)

The switch is controlled by voltage.  To simulate the switch being turned on, we will control the switch with a **PULSE** voltage source:

![](images/switch/Clipboard03.png)

Create the following circuit:

![](images/switch/Clipboard01.png)

