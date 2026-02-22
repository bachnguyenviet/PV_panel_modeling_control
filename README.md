# Circuit, Controller Design and Modelling for PV panel powered mini-fridge controlled by buck and boost converters

## Contributors

The two contributors are:
1. Nguyen Viet Tung - [Github page](https://github.com/VTNguyen490)
2. Nguyen Viet Bach - [Github page](https://github.com/bachnguyenviet)

## Description

This project aim to model and control the pv panel and buck, boost converter in order to provide power to a mini-fridge. The pv panel will provide a current source with the boost converter working to regulate the output voltage of the pv panel for optimizing power. The buck converter will be used to control the input voltage to the fridge. The PV panel is equipped with a simple algorithm to find Maximum Power Point. The Maximum Power Point will be the reference voltage for the boost converter. The boost and buck converter is being control with PIDs controller and manually tuned. The fridge will be approximated to a simple resistor. The components are connected together with an op amp that is assumed to be ideal.

## Methodology

### Modelling of PV panel

The modeling the PV panel is based on [this paper](https://doi.org/10.1016/j.nrjag.2014.04.001). In the paper, they also mentioned about the simple algorithm to find the Maximum Power Point. In this project, we are applying this algorithm to find the reference voltage for the boost converter.

<div style="text-align: center;">  
  <img src="resource/MPP.jpeg" alt="Alt Text" width = 50%>  
  <figcaption>Power/Voltage curve of PV panel</figcaption>
</div>  

From the paper, the Power/Voltage curve for the PV panel is a simple concave function. Therefore, we can implement a simple Maximum Power Point finder by finding the point where the rate of change cross zero (change from positive to negative).

### Modelling of buck/boost converter

#### Buck converter

For buck converter, we have the very important steady state result of the buck converter $V_{out} = V_{in} D$ where $V_in$ is the voltage source and $D$ is the duty cycle of a PWM (Pulse Width Modulator). Base on this result, we make a prediction that

$$
V_{out} = g(t)h(t)
$$

with g(t) and h(t) satisfies

$$
\begin{aligned}
G(s) = T_{v_{in}}(s)V_{in}(s)\\
H(s) = T_D(s)D(s)
\end{aligned}
$$

Where $T_D(s)$ and $T_{v_{in}}(s)$ are transfer functions that satisfies $lim_{s \to 0} (sT_D) = lim_{s \to 0} (sT_{V_{in}}) = 1$. This means that if $V_{in}$ is a constant, when $t \to \infty$, $g(t) \to V_{in}$ and the same goes for duty cycle.

In order to find these transfer function, we set the initial value for $V_{in}$ and $D$ and wait for the system to enter steady state. Then we will change only the value of D with a step function whose response will be feed into Matlab system identification tool to obtain $T_D(s)$ 

<div style="text-align: center;">  
  <img src="resource/buck_D_response.jpeg" alt="Alt Text" width = 50%>  
  <figcaption>Change Duty cycle from 0.5 to 0.6 at 0.5 second</figcaption>
</div>  

We do similar to $V_{in}$ to obtain $T_{V_{in}}(s)$

<div style="text-align: center;">  
  <img src="resource/buck_V_response.jpeg" alt="Alt Text" width = 50%>  
  <figcaption>Change input voltage from 20 to 30 at 0.5 second</figcaption>
</div>  

Combining these two transfer function, we have the full model for the buck converter

<div style="text-align: center;">  
  <img src="resource/buck_model.png" alt="Alt Text" width = 50%>  
  <figcaption>Full model for buck converter</figcaption>
</div>  

Testing the response of the indentified system and compare to the original system

<div style="text-align: center;">  
  <img src="resource/buck_result1.jpeg" alt="Alt Text" width = 50%>  
  <figcaption>Test result</figcaption>
</div>  

<div style="text-align: center;">  
  <img src="resource/buck_result2.jpeg" alt="Alt Text" width = 50%>  
  <figcaption>Test result</figcaption>
</div>  

#### Boost converter 

For boost converter, now $V_{out}$ should be different

$$
V_{out} = \frac{g(t)}{h(t)}
$$

Follow the above step to obtain the model.

<div style="text-align: center;">  
  <img src="resource/boost_model.png" alt="Alt Text" width = 50%>  
  <figcaption>Model for Boost Converter</figcaption>
</div> 

### Circuit to connect buck, boost conveter with PV panels

<div style="text-align: center;">  
  <img src="resource/circuit2.png" alt="Alt Text" width = 50%>  
  <figcaption>Circuit design</figcaption>
</div> 

* The Op-Amp has a high enough gain (>>1000), therefore, the voltage at the positive input of the op amp is also approximately zero. 

* For an ideal op amp, the input current is zero. And because there is no current going in the boost converter, there should also be no current going out of the boost converter. Therefore, the boost converter only plays the role as the regulator for the voltage of the PV panels and buck converter.

* The buck converter will reduce the voltage to a constant reference voltage for the mini-fridge.

* The PV panels will always output maximum power. The op amp will source the output current if the power provided by the PV panel is not suffcient and will sink current if the PV panels provide an exceeded amount of power for the buck converter.

### Simulation result

<div style="text-align: center;">  
  <img src="resource/final_result.png" alt="Alt Text" width = 70%>  
  <figcaption>Result when reference voltage is set to 12V</figcaption>
</div> 

### Notice when running simulation: 

* **If simulink report errors, try to reduce the maximum step size in solver configuration**

* **Because of design, the buck converter cannot output a voltage larger than the input voltage. The refernce voltage for buck converter should be smaller than the voltage of Maximum Power Point of the PV panel (For the current input, the Maximum Power Point is around 21V)**

