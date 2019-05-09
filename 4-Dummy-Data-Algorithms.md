# Dummy Data Algorithms
The device is a simulation of hardware with sensor. Each sensor (humidity, pH and temperature) is described as a mathematical function over time. The functions provide a logic where the values from the three sensors are affected by each other. In case of NULL as parameter, the respective variable is set to NULL which is then taken care of at the SmartPlant application.

### Mathematical Functions
The functions representing the device sensors are a mix of three types of functions. Linear-, square- and trigonometric functions. Each type has been modified to represent realistic curves and outputs for a 24-hour period.

**These functions are free to be changed and modified as it fits**

### Humidity
Humidity function `HumCurve` short for Humidity Curve, consists of three different graphs, which one is used is dependent on the value of the parameter. The parameter represents hours as integers. The functions can only generate values between a minimum of 22 and a maximum of 86.

![Humidity code](https://i.imgur.com/pChJr4z.png)

For “hours” between and including 0 and 7 (out of 24 hours in a day) the following function is used.

![h1](https://i.imgur.com/gsBDub2.png)


For hours between 7 and including 8.

![h2](https://i.imgur.com/qNXoZzz.png)


For hours between 8 and including 24.

![h3](https://i.imgur.com/qKywYOq.png)

If the parameter, for any reason, exceeds the value of 24 or is under the value 0, the following function is used to avoid errors and still provide realistic data.

![h0](https://i.imgur.com/D9s11PK.png)

A visual representation of the four graphs that represents humidity. The dotted line is the function h0.

![Humidity curves](https://i.imgur.com/HFALrls.png)

### pH
The pH-function is straight forward and consists of one function with low output variety as pH-value in soil varies very slowly under normal circumstances, especially for a house plant.

![pH-function](https://i.imgur.com/PoVgbRT.png)

The maximum and minimum value for the pH-function are 7.8 and 5.6 respectively.

![ph1](https://i.imgur.com/Xa6ZK60.png)

![ph-curve](https://i.imgur.com/BtEyM8q.png)

### Temperature
The temperature function consists of one main trigonometric function with a maximum and minimum value of 26°C and 6°C respectively.

![tempfunction](https://i.imgur.com/joniYSb.png)

![t1](https://i.imgur.com/tXbItl6.png)

A secondary function, just like humidity, exists for the sole purpose of parameter values higher than 24 or lower than 0.

![t0](https://i.imgur.com/OLyaGRj.png)

Visual representation of the graphs, t1 as primary and t0 as secondary (dotted).

![tempcurves](https://i.imgur.com/s4JQa5o.png)

### Interplay
The interplay between the three sensors are affected by each others values.

![allcurves](https://i.imgur.com/IwnpR5H.png)

Hours between 0 and 7 (value of x-axis), the humidity lowers at a linear rate h1 until the temperature is just below 25°C. At this point the humidity drastically rises to a value of 86, simulating watering, and pH rises as the soil neutralize by the watering As temperature rises and reaches peak value, the humidity lowers as the soil supposedly dries out which affects the pH as the value lowers and indicates a more sour soil. Similar interplay exists for both of the sensors secondary functions, dotted graphs.