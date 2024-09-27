## Variables

For the CODESYS implementation, we set the input variables (B1, B2, B3) and the output variables (H1, H2, H3, H4, H5) as global variables:

` VAR_GLOBAL `

	B1: BOOL;

	B2: BOOL;

	B3: BOOL;

	H1: BOOL;

	H2: BOOL;

	H3: BOOL;

	H4: BOOL;

	H5: BOOL;

`END_VAR `

With these variables, we can now desing the Ladder Diagram as follows:
![image](https://github.com/user-attachments/assets/538f9567-330b-4731-adeb-040ceda48dd5)

The first rung turns on the output H1 when the following condition is met: The first two sensors must be activated, while the third one must be deactivated. This is the scenario where the tank is filled to the correct level.

The second rung turns on the output H2 when the following condition is met: The first sensor is activated, while the second and third are deactivated. This is the scenario where the tank's fill level is too low.

The third rung turns on the output H3 when the following condition is met: All three sensors must be activated. This is the scenario where the tank is overflowing.

The fourth rung turns on the output H4 when the following condition is met: All three sensors must be deactivated. This is the scenario where the tank is empty.

The fifth rung turns on the output H5 when there is an error due to a faulty sensor. The following truth table was used to simplify the process for turning on H5:

| B1 | B2 | B3 | Out |
|----|----|----|-----|
| 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 |
| 0 | 1 | 0 | 1 |
| 0 | 1 | 1 | 1 |
| 1 | 0 | 0 | 0 |
| 1 | 0 | 1 | 1 |
| 1 | 1 | 0 | 0 |
| 1 | 1 | 1 | 0 |

After using an online truth table simplifier, the output H5 can be turned on when the following conditions are met: The first sensor is deactivated while the second one is activated, or the second sensor is deactivated while the third one is activated. Any of these two scenarios will activate the error signal.
 