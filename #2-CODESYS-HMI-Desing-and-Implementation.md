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

## Ladder Diagram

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

## HMI

The CODESYS HMI, which stands for Human-Machine Interface, creates a visualization where we can connect the variables in our Ladder Diagram and clearly visualize how they interact and how the logic works with physical components.

In this case, our HMI consists of three lever switches that will act as the three sensors of our tank as well as five LED lights that act as the five output signals.

![image](https://github.com/user-attachments/assets/cd975ce8-a4bb-40a0-920d-4e2e9929228a)

We assign each of the input and output variables to the components, as the labels show. The HMI works as follows:

LED H1 is turned on when lever switches B1 and B2 are activated:

![image](https://github.com/user-attachments/assets/aed96f82-c42a-4b24-9c55-1345aea3e065)

LED H2 is turned on when lever switch B1 is activated:

![image](https://github.com/user-attachments/assets/775a5bb3-6389-402a-8083-86c0b35f048a)

LED H3 is turned on when all three lever switches are activated:

![image](https://github.com/user-attachments/assets/17b85100-090d-4fa1-bd1e-1df5503abf98)

LED H4 is turned on when none of the lever switches are activated:

![image](https://github.com/user-attachments/assets/717a8caf-a7b6-48c1-b3e5-e9cef99d32ff)

LED H5 is turned on in any other case, which would signify an error. Here are the four cases for error:

![image](https://github.com/user-attachments/assets/af285c10-e69a-40e0-ae83-832346d44a40)

![image](https://github.com/user-attachments/assets/b55fed05-b2ae-4610-aa58-7cb9de00338b)

![image](https://github.com/user-attachments/assets/cb26a029-5b43-4656-963d-994ba0954dba)

![image](https://github.com/user-attachments/assets/6bb8a81f-57ea-4843-9cc0-7598ffac21b3)

