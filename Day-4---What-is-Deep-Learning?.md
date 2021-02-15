**Data Set**

Infrared sensors are placed within the pavement to communicate the presence of vehicles to traffic signals. The sensors emit low infrared energy to detect vehicles in the area. When the energy is interrupted by the presence of a vehicle, it sends out a pulse to the traffic signal to change the light. 

One solution I thought of on a previous group project was a future where cars where involved in the communication stated above. A safer world where AI systems of modern cars communicated with the sensors and the traffic signals to enable an emergency brake system if the driver accidently drives forward on a red light, thus lessening the occurrence of accidents. I believe the FLIR Thermal Dataset could be useful for this. 

Link to sensor information:

https://elteccorp.com/news/other/are-there-sensors-at-traffic-lights/#:~:text=Active%20infrared%20sensors%20emit%20low,signal%20to%20change%20the%20light.

Link to dataset:

https://www.flir.com/oem/adas/adas-dataset-form/


**Solution Development**

For this problem, I would try using a feed forward neural network since I would have to train the algorithm (supervised learning) on the inputs, traffic light being red or yellow and the speed of a vehicle being above a certain threshold which predicts it is not going to stop/slow down, to get the correct output which is the AI system of the car receiving a signal to enable the emergency brake. 

