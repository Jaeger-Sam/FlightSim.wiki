Welcome to the FlightSim wiki!

This simulator was built for control and estimation research for fixed-winged aircraft at the University of Minnesota. The general architecture of the simulator is developed from the following books:
1. Phillips, _Mechanics of Flight_, Wiley, 2009.
2. Stevens, Lewis, Johnson, _Aircraft Control and Simulation: Dynamics, Controls Design, and Autonomous Systems: Dynamics, Controls Design, and Autonomous Systems_, Wiley, 2015.
3. Stengel, _Flight Dynamics_, Princeton University Press, 2022.

The features of this simulator include the following:
* Open source and implemented in MATLAB. MATLAB was chosen as most control and estimation synthesis tools are written in MATLAB.
* Standalone toolbox to run simulations. Should be able to download and immediately hit run to start simulating. Two optional external toolboxes that can improve the capabilities include,
* > A separate toolbox is needed to generate 3d attitude animations.
* > For high altitude simulations, a separate atmospheric model is needed.
* Full control of the numerical integration algorithms.
* Access to the vehicle aerodynamics throughout the simulation. This is helpful for developing aircraft system identification models.
* Simulation can be run on the command line or within a separate script. Which is desirable for running Monte Carlo simulations.
* Configurable environmental properties including steady wind, atmospheric boundary layer, continuous turbulence, WGS-84 gravity model.
* Vehicle and simulation is parameterized. Thus making it easy to run many simulations varying different parameters.
* Sensor models that reflect real world sensor statistics.
* Control laws that can be completely customizable. 
* Trim and linearization functions.





