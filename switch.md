# switch

LTspice comes with a symbol for a voltage-controlled switch, but it doesn't come with a model.

**parts/switch/switch.mod** supplies a basic model for this symbol.

# How to use switch in LTSpice

LTSpice's voltage-controlled switch component is called **sw**.

![](switch/Clipboard02.png)

## Turning the switch on

The switch is controlled by voltage.  To simulate the switch being turned on, we will control the switch with a **PULSE** voltage source.

The switch.mod model has a threshold voltage of 0.5 Volts, so we can turn it on by sending it 1 Volt.

![](switch/Clipboard03.png)

Create the following circuit:

![](switch/Clipboard09.png)

Save your LTSpice circuit.  Copy **parts/switch/switch.mod** into the same directory where you saved your LTSpice circuit.  Add the following .lib directive:

![](switch/Clipboard04.png)

Simulate the circuit for 50 milliseconds:

![](switch/Clipboard05.png)

Measure the voltage across the capacitor.

![](switch/Clipboard07.png)

## Turning the switch off

To turn the switch off, we specify a **Ton** time.  Here, we will have the switch turn on at 10ms and turn off at 20ms.

![](switch/Clipboard10.png)

![](switch/Clipboard11.png)

## LTSpice schematic

Here is the schematic used in this example: [switch.asc](switch/switch.asc).

# See also
* http://electronics.stackexchange.com/questions/103403/simulating-smps-with-ideal-switch-in-ltspice
* http://ltwiki.org/LTspiceHelp/LTspiceHelp/S_Voltage_Controlled_Switch.htm