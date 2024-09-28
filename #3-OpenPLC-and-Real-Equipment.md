## Variables

For the OpenPLC implementation, we set the input variables (B1, B2, B3) and the output variables (H1, H2, H3, H4), each of them is a Boolean, local class and for each of them we had to setup the location, if it was an input type, it was from a range of %IX0.0 to %IX0.3, and the output from %QX0.0 to %QX0.3, as show below:

![image](https://github.com/marialami/Workshop3-ACP/blob/1df906cec535fbf4ab66ef607f48c2054e38ac1b/OPENPLC%20VARIABLES.png)


## Ladder Diagram

With these variables, we can now design the Ladder Diagram as follows:

![image](https://github.com/marialami/Workshop3-ACP/blob/1df906cec535fbf4ab66ef607f48c2054e38ac1b/OPENPLC%20DIAGRAM.png)

There where some changes in the Ladder Diagram compare to the CODESYS implementation, mostly the fact that to be able to implement this on real equipment, in this case an Arduino Uno, which has 4 inputs and 4 outs, we had to make a change to the way we would show the error alert as the one in CODESYS, since we could only have 4 outputs, and not have the previous H5, we decided that if an error was to be shown, then no lights on any of the H1 to H4 should be lit, referencing that we have a problem thus, an error.

Now, as explained in the CODESYS Ladder Diagram, the first power line turns on the output H1 when the following condition is met: The first two sensors must be activated (B1 and B2), while the third one must be deactivated (B3). This is the scenario where the tank is filled to the correct level.

![image](https://github.com/marialami/Workshop3-ACP/blob/f29b6aecbe7a62b84e9476cadf1718b9342af180/H1.png)

The second power line turns on the output H2 when the following condition is met: The first sensor is activated (B1), while the second and third are deactivated (B2 and B3). This is the scenario where the tank's fill level is too low.

![image](https://github.com/marialami/Workshop3-ACP/blob/f29b6aecbe7a62b84e9476cadf1718b9342af180/H2.png)

The third power line turns on the output H3 when the following condition is met: All three sensors must be activated (B1, B2 and B3). This is the scenario where the tank is overflowing.

![image](https://github.com/marialami/Workshop3-ACP/blob/f29b6aecbe7a62b84e9476cadf1718b9342af180/H3.png)

The fourth power line turns on the output H4 when the following condition is met: All three sensors must be deactivated (B1, B2 and B3). This is the scenario where the tank is empty.

![image](https://github.com/marialami/Workshop3-ACP/blob/f29b6aecbe7a62b84e9476cadf1718b9342af180/H4.png)

The fifth power line turns on the output H5 when there is an error due to a faulty sensor. In this case none of the H1 to H4 should lit up, meaning we have an error. This conditions are as follow: The first sensor is deactivated (B1) while the second one is activated (B2), or the second sensor is deactivated (B2) while the third one is activated (B3). Any of these two scenarios will activate the error signal, thus showing no light.

![image](https://github.com/marialami/Workshop3-ACP/blob/f29b6aecbe7a62b84e9476cadf1718b9342af180/H5.png)

![image](https://github.com/marialami/Workshop3-ACP/blob/f29b6aecbe7a62b84e9476cadf1718b9342af180/H5_2.png)


## Real Life Equipment

Now we will show all the setup on Real Equipment, using a Arduino Uno, resistors, LED lights, jumpers and a deep switch. The code was uploaded from OPENPLC, and the inputs and outputs from the locations where given to us by the program, as follow:

![image](https://github.com/marialami/Workshop3-ACP/blob/f29b6aecbe7a62b84e9476cadf1718b9342af180/ARDUINO%20SETUP.png)

Now we will show a tinkercad model of the setup to get a better idea:

![image](https://github.com/marialami/Workshop3-ACP/blob/a5155bae8bfb5b1f29827e2973b462271f153aae/TINKERCAD.png)


We will show the same results as show before for each power line, this time in Real Equipment:

Power Line H1, the first two sensors must be activated (B1 and B2), while the third one must be deactivated (B3):

![image](https://github.com/marialami/Workshop3-ACP/blob/f29b6aecbe7a62b84e9476cadf1718b9342af180/RL_H1.jpeg)



Power Line H2, the first sensor is activated (B1), while the second and third are deactivated (B2 and B3):

![image](https://github.com/marialami/Workshop3-ACP/blob/f29b6aecbe7a62b84e9476cadf1718b9342af180/RL_H2.jpeg)



Power Line H3, All three sensors must be activated (B1, B2 and B3):

![image](https://github.com/marialami/Workshop3-ACP/blob/166ba9123d2536cda056cf93b9606187c963be5c/RL_H3.jpeg)




Power Line H4, All three sensors must be deactivated (B1, B2 and B3):

![image](https://github.com/marialami/Workshop3-ACP/blob/f29b6aecbe7a62b84e9476cadf1718b9342af180/RL_H4.jpeg)




Power Line Error, The first sensor is deactivated (B1) while the second one is activated (B2), or the second sensor is deactivated (B2) while the third one is activated (B3):

![image](https://github.com/marialami/Workshop3-ACP/blob/f29b6aecbe7a62b84e9476cadf1718b9342af180/RL_H5.jpeg)

![image](https://github.com/marialami/Workshop3-ACP/blob/f29b6aecbe7a62b84e9476cadf1718b9342af180/RL_H5_2.jpeg)
