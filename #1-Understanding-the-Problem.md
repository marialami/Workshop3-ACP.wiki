## How can industrial automation be utilized to automate the monitoring of chemical liquid tank levels, thereby reducing both energy consumption and liquid waste?

For this workshop, we are given a water tank that has three fill levels: when the tank is empty (B1), when it is filled to the right level (B2) and when it overflows (B3). There are three sensors in the tank, which detect each of the three fill levels. 

With the fill levels, there are five possible signals that can be turned on depending on which sensors were activated.

The first signal (H1) is activated when the fill level is correct. For this, both the first and second sensors must be activated. 

The second signal (H2) is activated when the fill level is too low. The first sensor must be activated, while the other two have to be off.

The third signal (H3) is activated when the fill level is too high. All three sensors must be activated for the signal to be on.

The fourth signal (H4) is activated when the tank is empty. None of the sensors can be activated for the signal to be on.

The fifth signal (H5) is an error signal. It indicates any faults with the sensors. There are four cases for which an error should be detected:
* When sensor B1 is off but sensors B2 and B3 are on.
* When sensors B1 and B2 are off but sensor B3 is on.
* When sensors B1 and B3 are off but sensor B2 is on.
* When sensor B2 is off but sensors B1 and B3 are on.