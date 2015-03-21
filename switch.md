# switch

LTspice comes with a symbol for a voltage-controlled switch, but it doesn't come with a model.

**parts/switch/switch.mod** supplies a basic model for this symbol.

# How to use switch in LTSpice

LTSpice's voltage-controlled switch component is called **sw**.

![](images/switch/Clipboard02.png)

## Turning the switch on

The switch is controlled by voltage.  To simulate the switch being turned on, we will control the switch with a **PULSE** voltage source.

The switch.mod model has a threshold voltage of 0.5 Volts, so we can turn it on by sending it 1 Volt.

![](images/switch/Clipboard03.png)

Create the following circuit:

![](images/switch/Clipboard01.png)

Save your LTSpice circuit.  Copy **parts/switch/switch.mod** into the same directory where you saved your LTSpice circuit.  Add the following .lib directive:

![](images/switch/Clipboard04.png)

Simulate the circuit for 50 milliseconds:

![](images/switch/Clipboard05.png)

Probe the voltage between the switch and the resistor, and measure the current through the resistor.

![](images/switch/Clipboard06.png)

## Turning the switch off

